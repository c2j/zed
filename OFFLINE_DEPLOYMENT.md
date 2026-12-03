# 离线部署配置说明

本 fork 面向无互联网环境（麒麟 Linux aarch64 / UKUI Wayland）部署。为避免联网功能在离线环境产生无效请求、错误日志或隐私外发，已通过以下方式默认关闭相关功能。

## 配置注入方式

所有开关均写在 `assets/settings/initial_user_settings.json` 中。该文件只在 `~/.config/zed/settings.json` **不存在**时作为首启种子（见 `crates/settings/src/settings_store.rs` 的 `load_settings`），随后落盘为用户配置。它是 fork 内极少被上游改动的文件，合并冲突风险低；刻意**没有**修改 `assets/settings/default.json`（上游每个版本都改，必然冲突）。

注意：`auto_install_extensions` / `auto_update_extensions` 中缺失的 key 默认值为 `true`（见 `crates/extension_host/src/extension_settings.rs`），因此必须显式写 `false`，空 map 无法关闭。

## 已禁用的功能

| 功能 | 配置项 | 说明 |
|---|---|---|
| 遥测（诊断事件 + 使用指标） | `telemetry.diagnostics: false`、`telemetry.metrics: false` | 阻止向 `api.zed.dev/telemetry/events` 发送数据 |
| 自动更新 | `auto_update: false` | 双保险。当前构建 `crates/zed/RELEASE_CHANNEL` 为 `dev`，`ReleaseChannel::poll_for_updates()` 本就返回 false，更新轮询不会启动；此处显式关闭以防 channel 文件日后变更 |
| AI / Agent 全部功能 | `disable_ai: true` | 关闭 agent 面板、ACP registry 抓取（`cdn.agentclientprotocol.com`，由 `agent_registry_store.rs` 中的 `DisableAiSettings` 门控）、LLM provider 凭据读取 |
| 扩展自动安装 | `auto_install_extensions.html: false` | 阻止启动时下载 html 扩展（`api.zed.dev/extensions/...`） |
| 扩展更新检查 | 代码补丁 + `auto_update_extensions` | `crates/extension_host/src/extension_host.rs` 的 `fetch_extensions_with_update_available` 在没有任何可自动更新的已装扩展时直接返回，不再请求 `/extensions/updates`。该补丁上游语义也成立（无可更新项则无需请求），合并冲突面约 3 行 |
| 扩展建议 | `suggest_extensions: false` | 打开文件时不再按文件类型建议安装扩展 |
| 登录入口 | `title_bar.show_sign_in: false`、`show_user_picture: false`、`show_user_menu: false`、`show_onboarding_banner: false` | 隐藏标题栏登录/用户菜单/新手引导入口 |
| 协作面板 | `collaboration_panel.button: false` | 隐藏状态栏协作按钮 |
| Git 后台自动 fetch | `git.auto_fetch.enabled: false` | 上游默认即为 false，显式写出以防默认值变更 |

## 说明与残留

- **登录/协作没有后台联网**：Zed 的 collab RPC 与 zed.dev 登录均为用户主动触发，登出状态下本就没有周期性请求。上述配置隐藏的是入口 UI；若用户手动触发登录或加入 channel，仍会尝试联网并失败（离线环境预期行为）。
- **本机 provider 探活**：`language_models` 注册时会探测 `localhost:11434`（ollama）、`localhost:8080`（llama.cpp）、`localhost:1234`（lmstudio）。仅本机回环，连接即被拒，无外网影响；`disable_ai: true` 后相关凭据读取也被门控。
- **崩溃上报**：当前构建 `Minidump endpoint not set`，本就没有配置 minidump 上传端点。
- **已存在 `settings.json` 的机器不受影响**：种子文件只在首次启动时生效。如需对存量机器下发，把上述配置合入目标机器的 `~/.config/zed/settings.json` 即可。

## 合并上游时的注意事项

- `assets/settings/initial_user_settings.json`：上游极少改动；若冲突，在 JSON 对象内保留本文件的离线配置块即可。
- `crates/extension_host/src/extension_host.rs`：补丁位于 `fetch_extensions_with_update_available` 内 `extension_ids` 计算之后，若上游重构该函数，重新应用"空 ids 早退"逻辑。
- `README.md` 顶部的 `> [!IMPORTANT]` 两行是仓库 AGENTS.md 规则要求的 PR 确认标记，**不要删除**（需人工确认后才可移除）。
