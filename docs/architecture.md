# Architecture: Starship as Native Shell Plugins

## 问题背景

Starship 作为 prompt 工具，每次渲染都需要启动独立进程 (`starship prompt ...`)，这带来两个问题：

1. **进程启动开销**：每次 prompt 渲染 fork + exec，Linux 下约 15-30ms，Windows 下更差
2. **状态无法保留**：每次调用都是全新进程，高开销操作（特别是 git 状态检测）反复执行

## 解决方案

将 Starship 编译为 C FFI 动态链接库，由 shell 进程直接加载，实现：

- **零进程创建**：prompt 渲染在 shell 进程内完成
- **状态缓存**：Session 对象在 shell 生命周期内持久化，缓存 7 类状态（另有 external command output 缓存待实现）

## 整体架构

```
┌──────────────────────────────────────────────────────────────┐
│  rust_src/  (starship-ffi crate)                             │
│  cdylib                                                      │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  ffi.rs — extern "C" ssp_init/shutdown/render/stats     │  │
│  │  转换 C RenderInput → Properties，调用 print::get_prompt │  │
│  └───────────────────┬────────────────────────────────────┘  │
│                      │ path dependency, features = ["in-process"]
│  ┌───────────────────▼────────────────────────────────────┐  │
│  │  ../starship/                                          │  │
│  │  session.rs — Session / SessionState / 7 类缓存         │  │
│  │  context/mod.rs — 会话路由 (config, dir, git_repo)     │  │
│  │  modules/git_status.rs — REPO_STATUS 会话路由          │  │
│  │  modules/git_metrics.rs — diff 结果会话路由              │  │
│  └────────────────────────────────────────────────────────┘  │
└────────────────┬─────────────────────────┬───────────────────┘
                 │ cdylib(.so/.dylib/.dll) │
                 ▼                          ▼
┌─────────────────────────────┐  ┌──────────────────────────────┐
│  zsh_src/                   │  │  pwsh_src/                   │
│  module.c (C shim)          │  │  StarshipNative/ (.NET 8)    │
│  → starship_native zmodule  │  │  NativeMethods.cs (P/Invoke) │
│  链接libstarship_ffi cdylib │  │  Session.cs (托管封装)       │
│  内置命令:                  │  │  加载方式: Import-Module     │
│    starship_prompt           │  │  平台: Windows               │
│    starship_version          │  │                             │
|    starship_stats           |   |                            |
│  加载方式: zmodload         │  │                             │
│  平台: Linux / macOS        │  │                             │
└─────────────────────────────┘  └──────────────────────────────┘
```

## 核心设计决策

### 1. 特性门控修改 Starship

Starship 源码通过 `#[cfg(feature = "in-process")]` 特性门控进行最小化修改。
`rust_src` 通过 path dependency 引用。

**Starship 修改清单**：

| 文件                           | 修改                                                                                                                      |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `Cargo.toml`                 | 添加`in-process = ["battery", "notify"]` feature                                                                        |
| `src/session.rs`             | **新建** — Session/SessionState/7 类缓存/统计                                                                      |
| `src/context/mod.rs`         | `Properties` 字段 pub；`session: Option<Arc<SessionState>>` 字段；会话路由 (config, dir_contents, git_repo, jj_repo, exec_cmd) |
| `src/modules/git_status.rs`  | `get_static_repo_status` 会话路由；`RepoStatus` 增加 `stashed_count`                                                |
| `src/modules/git_metrics.rs` | diff 结果会话缓存                                                                                                         |
| `src/config.rs`              | `StarshipConfig` 派生 `Clone`                                                                                         |
| `src/lib.rs`                 | `#[cfg(feature = "in-process")] pub mod session;`                                                                       |

### 2. 零模块修改策略

Starship 的 100+ 个模块实现均为纯函数 `fn(&Context) -> Option<Module>`，
无需逐个修改。状态持久化通过 **Context 的访问器方法路由到 Session 缓存** 实现。

### 3. 缓存体系

| # | 缓存项                          | 键                  | TTL    | 额外失效条件                                    |
| - | ------------------------------- | ------------------- | ------ | ----------------------------------------------- |
| 1 | Config + RootConfig             | (path, mtime, size) | —     | mtime 或 size 变化                              |
| 2 | Git repo status + stashed_count | repo_root           | 5000ms | `.git/index`, `HEAD`, `packed-refs` mtime |
| 3 | Git repo discovery              | current_dir         | 5000ms | `HEAD`, `packed-refs`, `config`, `FETCH_HEAD`, `refs`/`logs/refs` mtime |
| 4 | Git metrics diff                | repo_root           | 5000ms | 同上（与 repo_status 共享失效文件）             |
| 5 | Jujutsu repo + current change   | current_dir         | 5000ms | `.jj/working_copy`, `.jj/repo/op_heads` mtime   |
| 6 | Dir contents                    | path                | 5000ms | —                                              |
| 7 | Binary path resolution          | binary_name         | 5000ms | —                                              |
| 8 | External command output         | (binary, args)      | —     | 待实现 (P2)                                     |

> **TTL 与工作区新鲜度**：缓存只能感知上面列出的元数据变化。新建未跟踪文件、
> 修改已跟踪文件、未改变 `.git/index`/`HEAD`/refs 的 worktree 变更不会立即触发
> 失效，`git_status`/`git_metrics` 最多显示 `STARSHIP_NATIVE_TTL_MS`（默认 5s）
> 之前的状态。将 TTL 调小可提高新鲜度，设置为 `STARSHIP_NATIVE_NO_CACHE=1`
> 可完全禁用缓存。

环境变量控制：

- `STARSHIP_NATIVE_TTL_MS` — 覆盖 TTL（毫秒），默认 5000
- `STARSHIP_NATIVE_NO_CACHE=1` — 禁用所有缓存

### 4. FFI API 设计

```c
// 错误协议：可失败函数返回 char*，NULL 表示成功，非 NULL 为错误字符串（需 ssp_free）
// 全局单 session：每个 shell 进程一个 session，无 handle 参数
char *ssp_init(void);
char *ssp_shutdown(void);
char *ssp_render(const ssp_render_input_t *in, char **out);
char *ssp_stats(ssp_stats_t *out);

// ssp_free 本身不会失败，保持 void；
// ssp_version 返回嵌入的上游 Starship 版本（静态字符串），不参与错误协议
void ssp_free(char *ptr);
const char *ssp_version(void);
```

`ssp_render` 的提示字符串写在 `*out`；`ssp_stats` 的快照写在 `*out`。
所有由库分配、返回给调用方的字符串（包括提示串和错误串）都必须通过 `ssp_free` 释放。

**错误获取约定**：错误不再存放在任何全局或 session 错误槽中。每次调用的返回值就是本次调用的
结果：`NULL` 成功，非 `NULL` 为错误字符串；调用方直接读取并 `ssp_free` 即可。

**生命周期**：`ssp_init()` 建立进程级唯一 session；`ssp_shutdown()` 丢弃它并
停止 scoped rayon pool。destroy 之后可以再次 create，新 session 拥有全新的 `SessionState`、
空缓存和归零的统计信息。重复 create 是幂等的成功 no-op；无 session 时 destroy 也是成功 no-op。

`ssp_shutdown()` 在销毁时会持有全局 session 锁，直到 `Session::drop` 完成（其中包含约
100ms 的 rayon worker 退出等待）。shell 宿主是单线程的，因此这是安全的；不要在持有该锁的
调用路径中依赖并发进度。

**多进程**：每个 shell 进程加载自己的 dylib 副本，因此各自拥有独立 session，互不影响。
同一进程内不支持多个 session。

**进程安全机制**：

| 机制                         | 目的                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------- |
| 全局 PID 记录                 | zsh 的`$()`、`&`、管道会 fork 不 exec 的子进程；FFI 检测 PID 变化并拒绝调用 |
| Scoped rayon pool            | 替代全局池，destroy 时终止 worker 线程，dlclose 安全                          |
| 错误即返回值                 | 可失败调用直接返回错误字符串，无全局/session 错误槽，无共享状态与 TLS 析构器 |

### 5. Shell 集成契约

**zsh**：

- 复用 stock `starship.zsh` 的 precmd/preexec 钩子
- 三个 builtin：`starship_prompt`（渲染）、`starship_stats`（统计）、`starship_version`（版本）
- `starship_prompt` 读取 zsh params → 调用 FFI 3 次 → 写入 `STARSHIP_PROMPT` / `STARSHIP_RPROMPT` / `STARSHIP_PROMPT2`
- `starship_stats` 调用 `ssp_stats` → 写入 `STARSHIP_STATS_*` 参数 + 打印摘要
- `PROMPT='$STARSHIP_PROMPT'` 使用参数展开，无 subshell
- `zmodload -u` 时 `cleanup_()` 调用 `ssp_shutdown()`

**pwsh**：

- C# 静态封装 `StarshipNative.Session` 包装全局 native session
- `prompt` 函数提取 PowerShell 状态 → `Session.Render()` → 返回字符串
- 模块卸载时 `OnRemove` 调用 `Session.Shutdown()`
- 通过 `[LibraryImport]` (source-gen) 加载 native 库

## 目录结构

```
shell-integrated-starship/
├── rust_src/                   # FFI crate (cdylib)
│   ├── Cargo.toml
│   └── src/lib.rs, ffi.rs
├── zsh_src/                    # zsh 模块
│   ├── ffi.h                   # C 头文件
│   ├── module.c                # zsh shim (starship_prompt/stats/version)
│   ├── starship-native.plugin.zsh # zsh 插件入口
├── pwsh_src/                   # PowerShell 模块
│   ├── StarshipNative/
│   │   ├── NativeMethods.cs    # P/Invoke 声明 + 原生库解析器
│   │   ├── Session.cs          # 托管封装
│   │   └── Environment.cs      # 跨平台环境变量
│   ├── starship-native.psm1    # 模块主体（prompt 逻辑）
│   ├── starship-native.psd1   # 模块清单
├── tests/
│   ├── ffi_smoke.c             # C FFI 冒烟测试
│   ├── test_zsh.sh             # zsh 集成测试
│   ├── test_fork_zsh.sh        # fork 安全回归测试
│   ├── test_unload_zsh.sh      # 卸载/重载循环测试
│   └── test_pwsh.ps1           # pwsh 集成测试
├── CMakeLists.txt              # CMake 构建
└── docs/
    ├── architecture.md         # 架构设计文档
    └── implementation-notes.md # 实现经验与踩坑记录
```

## 构建系统

项目使用 CMake 构建，支持 Ninja Multi-Config、Visual Studio 等生成器。
配置时自动处理依赖：

1. **Starship 源码**：`STARSHIP_SOURCE=AUTO`（默认）从 GitHub clone `in-process` 分支的
   **固定 commit**（`STARSHIP_GIT_TAG`），保证构建可复现；rebase 后需要 bump pin，
   并确保该 commit 已推送到 `ElemenTP/starship`。本地源码路径不参与 pin 校验，
   HEAD 与 pin 不一致时只 warning。
2. **Starship 版本**：从 `${STARSHIP_SRC_DIR}/Cargo.toml` 读取 `version = "x.y.z"`，
   通过 `-DSTARSHIP_VERSION=` 可覆盖；`rust_src/build.rs` 将其注入 `ssp_version()`，
   因此该函数返回嵌入的上游 Starship 版本，而不是 wrapper crate 的 0.1.0。
3. **zsh 源码**：`ZSH_SOURCE=AUTO`（默认）下载 zsh 5.9.3 并自动 `./configure` + 生成头文件

```bash
# 一键构建（自动下载依赖）
cmake -B build -S .
cmake --build build --config Release

# 使用本地源码
cmake -B build -S . \
  -DSTARSHIP_SOURCE=/path/to/starship-source \
  -DZSH_SOURCE=/path/to/zsh-source
cmake --build build --config Release

# 仅构建特定模块
cmake --build build --config Release --target starship_native   # zsh
cmake --build build --config Release --target starship_pwsh     # pwsh

# 安装
cmake --install build --config Release --prefix ~/.local
```

CMake 选项：

| 选项                  | 默认值    | 说明                                                |
| --------------------- | --------- | --------------------------------------------------- |
| `STARSHIP_SOURCE`   | `AUTO`  | Starship 源码：`AUTO` 从 GitHub 拉取 `STARSHIP_GIT_TAG`，或本地路径 |
| `STARSHIP_GIT_TAG`  | `db1370f6…`（当前 in-process tip） | `STARSHIP_SOURCE=AUTO` 时钉住的 Starship commit |
| `STARSHIP_GIT_TAG_OVERRIDE` | 空 | 一次性覆盖 `STARSHIP_GIT_TAG`，不修改 CMakeLists |
| `STARSHIP_VERSION`  | 空（自动） | FFI 上报的 Starship 版本；空则从源码树的 `Cargo.toml` 派生 |
| `ZSH_SOURCE`        | `AUTO`  | zsh 源码：`AUTO` 下载 zsh 5.9.3，或已配置的源码树 |
| `ZSH_VERSION`       | `5.9.3` | 下载 zsh 的版本                                     |
| `BUILD_ZSH_MODULE`  | `ON`    | 构建 zsh 可加载模块                                 |
| `BUILD_PWSH_MODULE` | `ON`    | 构建 PowerShell 二进制模块                          |
| `BUILD_TESTS`       | `ON`    | 构建测试目标                                        |

测试目标：

```bash
cmake --build build --config Release --target test-rust   # Rust 测试
cmake --build build --config Release --target test-zsh    # zsh 集成测试
cmake --build build --config Release --target test-pwsh   # pwsh 集成测试
cmake --build build --config Release --target check       # CTest (C 冒烟测试)
```
