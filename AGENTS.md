# AGENTS.md

## 本地约定

- 本机执行命令的终端是 PowerShell。
- 排查配置时不要输出 API key、token、secret、authorization 等敏感值。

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
