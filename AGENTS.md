# AGENTS.md

## 本地约定

- 本机执行命令的终端是 PowerShell。
- 排查配置时不要输出 API key、token、secret、authorization 等敏感值。
- 编译或测试缺少工具时，先说明缺少什么并询问用户是否需要下载安装；用户同意后再安装。

## Git / GitHub 约定

- 每次代码或文档更新后，检查 Git 状态，提交变更，并推送到用户的 GitHub fork。
- 当前仓库已有 fork remote：`https://github.com/Roverlo/cc-switch.git`。如果未来在新仓库没有 fork，先创建 fork 再推送。
- 本机可通过 `127.0.0.1:10808` 访问 GitHub，但 Git 默认不读取用户代理配置。执行 fetch/push 等 GitHub 网络命令时优先显式加代理：

```powershell
git -c http.proxy=http://127.0.0.1:10808 -c https.proxy=http://127.0.0.1:10808 <command>
```

- 如果直连 GitHub 出现 `Recv failure: Connection was reset` 或 `Failed to connect to github.com port 443`，改用上面的代理形式重试。

## CC-Switch 安装 / 数据库排查经验

- 配置库在 `C:\Users\胡文雨\.cc-switch\cc-switch.db`。任何迁移、替换、降级、清理前都要先复制到 `C:\Users\胡文雨\.cc-switch\backups\`。
- 如果弹窗显示“数据库版本过新（11），当前应用仅支持 10”，这通常不是数据库损坏，而是旧版 CC Switch 正在读取新版数据库。
- 2026-06-20 的本机状态：`C:\ALL_in_H\CC-SWITCH\CC-Switch-v3.16.0-Windows-Portable\cc-switch.exe` 原本是 v3.16.0，只支持 schema 10；`C:\Users\胡文雨\AppData\Local\Programs\CC Switch\cc-switch.exe` 是 v3.16.3，支持当前 `PRAGMA user_version=11` 的数据库。
- 桌面、开始菜单、任务栏快捷方式指向安装版路径 `C:\Users\胡文雨\AppData\Local\Programs\CC Switch\cc-switch.exe`。如果再次出现同类弹窗，优先检查是否手动启动了旧便携目录里的 exe。
- 修复后应验证：
  - `Get-Item <cc-switch.exe>` 的 `VersionInfo.ProductVersion` 至少为 `3.16.3`。
  - `Get-NetTCPConnection -LocalAddress 127.0.0.1 -LocalPort 15721` 能看到监听进程。
  - `Invoke-RestMethod http://127.0.0.1:15721/health` 返回 healthy。

## CC-Switch / Codex 路由排查经验

- 先区分两件事：
  - **CC-Switch 写入/管理 Codex 配置**：会改写 `~/.codex/config.toml`，包括 `model_provider`、`base_url`、`model`、`experimental_bearer_token` 等。
  - **CC-Switch 本地路由代理**：只有 Codex 路由/接管开启后，Codex 请求才会走本机 `127.0.0.1:15721`。

- 看到 `~/.codex/config.toml` 里有类似：

```toml
base_url = "https://codex.260213.xyz/v1"
```

  这通常表示 CC-Switch 当前 Codex provider 已经写入生效，但它是直连该上游/中转地址，不等同于走 CC-Switch 本地代理。

- 判断 Codex 是否真正走本地 CC-Switch 路由，优先看这些信号：
  - `~/.codex/config.toml` 的 active provider `base_url` 是否为 `http://127.0.0.1:15721/v1`。
  - `~/.cc-switch/cc-switch.db` 的 `proxy_config` 中 `app_type = 'codex'` 是否 `enabled = 1`。
  - `live_takeover_active` 或接管状态是否显示 Codex 处于 takeover。
  - `cc-switch.exe` 是否监听 `127.0.0.1:15721`，并且 `http://127.0.0.1:15721/health` 返回 healthy。

- `proxy_request_logs` 中 `data_source = 'codex_session'`、`provider_id = '_codex_session'` 更像 Codex 会话用量同步记录，不能单独证明 HTTP 请求经过了本地代理。

- Claude Code 与 Codex 要分开判断：
  - Claude Code 如果 `~/.claude/settings.json` 里 `ANTHROPIC_BASE_URL = "http://127.0.0.1:15721"`，就是走本地 CC-Switch 路由。
  - Codex 如果 `base_url` 是外部地址，例如 `https://codex.260213.xyz/v1`，就是走 CC-Switch 写入的供应商配置直连上游，不是本地路由。

- 对应源码线索：
  - `src-tauri/src/codex_config.rs`：Codex provider 切换时写入 `config.toml`，并处理 provider-scoped `experimental_bearer_token`。
  - `src-tauri/src/services/proxy.rs`：本地路由接管时把 Codex `base_url` 改成 `http://127.0.0.1:15721/v1`，并让代理内部转发到真实 provider。
