# FileAssocGuard (Phase 1: Rust CLI)

> 当前状态：已支持 Win11 `HashVersion=1`（`UserChoiceLatest`）的 **capture/replay** 恢复（不依赖外部 exe）。

## 为什么你的 `cargo run` 会报 “找不到 Cargo.toml”？

请确认你在仓库根目录运行，且当前分支包含 Rust workspace（`Cargo.toml` 在根目录）。

## Release 构建

```powershell
cargo build --release
# 产物：target\\release\\fag.exe
```

## 命令速查

### 1) 查看当前 `.mp4` 关联（UserChoice）

```powershell
cargo run -p fag-cli -- read --ext .mp4
```

### 2) 列出 `.mp4` 可用的 ProgId 候选（用于 VLC / PotPlayer）

```powershell
cargo run -p fag-cli -- progids --ext .mp4
```

### 3) Win11 新机制（HashVersion=1）：capture / apply（推荐）

```powershell
# 看当前 UserChoiceLatest（含 effective_progid）
cargo run -p fag-cli -- latest --ext .mp4

# 先在 Windows 设置里把 .mp4 默认应用切到 VLC 一次，然后捕获
cargo run -p fag-cli -- capture-latest --ext .mp4 --name vlc

# 再切到 PotPlayer 一次，然后捕获
cargo run -p fag-cli -- capture-latest --ext .mp4 --name potplayer

# 之后就可以在两者之间来回恢复（不需要知道 ProgId/Hash）
cargo run -p fag-cli -- apply-latest --ext .mp4 --name vlc
cargo run -p fag-cli -- apply-latest --ext .mp4 --name potplayer

# 如果输出 status=REJECTED，说明系统拒绝/回滚了本次写入：需要你去 Windows 设置里手动改回默认程序

# 查看当前已保存的标签
cargo run -p fag-cli -- captures --ext .mp4
```

### 4) 守护（只守 `.mp4`，最快能用）

```powershell
# 每 5 秒检查一次，如果被篡改就自动 apply 回去（Ctrl+C 停止）
cargo run -p fag-cli -- watch --ext .mp4 --name vlc --interval 5

# 更安全：只监控+提示，不自动改（Ctrl+C 停止）
cargo run -p fag-cli -- watch --ext .mp4 --name vlc --interval 5 --monitor-only
```

### 5) 规则文件 + 多扩展名守护（推荐）

```powershell
# 先为每个扩展名 capture 一次（示例：.mp4/.mkv 都守 VLC）
cargo run -p fag-cli -- capture-latest --ext .mp4 --name vlc
cargo run -p fag-cli -- capture-latest --ext .mkv --name vlc

# 写入规则文件（ext -> label）
cargo run -p fag-cli -- rules add --ext .mp4 --name vlc
cargo run -p fag-cli -- rules add --ext .mkv --name vlc

# 查看规则
cargo run -p fag-cli -- rules list

# 一次性检查（exit code: 0=全 OK, 2=有篡改, 1=错误）
cargo run -p fag-cli -- check

# 多扩展名守护（Ctrl+C 停止）
cargo run -p fag-cli -- watch-rules --interval 5

# 更安全：只监控+提示，不自动改（Ctrl+C 停止）
cargo run -p fag-cli -- watch-rules --interval 5 --monitor-only
```

## captures.json 在哪？

默认写入：`%APPDATA%\\FileAssocGuard\\captures.json`（建议自行备份）。

## rules.json 在哪？

默认写入：`%APPDATA%\\FileAssocGuard\\rules.json`。

## guard.log 在哪？

默认写入：`%APPDATA%\\FileAssocGuard\\guard.log`（watch/check 检测到篡改时会追加 JSON lines）。

## Godot GUI（Phase 2 早期壳子）

- 构建并复制后端到 Godot 项目：`powershell -ExecutionPolicy Bypass -File scripts\\build-gui.ps1`
- Godot 打开：`apps\\gui\\project.godot`，运行即可（当前 GUI 通过调用 `apps\\gui\\bin\\fag.exe` 工作）。

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
