# Changelog

本项目的更改记录在此文件。

All notable changes to this project are documented in this file.

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)；
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-12-26

### 变更

- 插件支持 MaiBot 1.5.0–1.5.99 和 `maibot-plugin-sdk` 2.24.0–2.24.99。仍在使用 MaiBot 1.4 的用户请先升级宿主，或继续使用插件 1.2.1。

### 修复

- 如果 AI 字幕地址中的视频或分 P 编号不符，或当前分 P 结束 5 秒后仍有字幕，插件会重新获取字幕轨，最多重试 3 次。未通过校验的字幕不会返回或缓存。

### Changed

- The plugin supports MaiBot 1.5.0–1.5.99 and `maibot-plugin-sdk` 2.24.0–2.24.99. If you use MaiBot 1.4, upgrade the host first or stay on plugin version 1.2.1.

### Fixed

- If an AI subtitle URL identifies a different video or part, or a cue ends more than 5 seconds after the part ends, the plugin requests fresh tracks up to 3 more times. It never returns or caches a rejected track.

## [1.2.1] - 2026-12-02

### 变更

- 字幕缓存的默认有效期与容量集中到 `SubtitleCache.TTL_SECONDS` 与 `SubtitleCache.MAX_ENTRIES`，实例化改为无参构造；实际取值仍由 `cache.ttl_seconds` 与 `cache.max_entries` 在启动时写入。
- README 按现行规范重组：删去核心特性表与常见问题，要点并入简介、快速开始、配置项说明与工具说明；补充登录失效的处理提示。

### Changed

- Cache defaults now live in `SubtitleCache.TTL_SECONDS` and `SubtitleCache.MAX_ENTRIES`, and the cache is constructed without arguments; the effective values are still written from `cache.ttl_seconds` and `cache.max_entries` at startup.
- README restructured to the current layout: the feature table and FAQ are gone, with their substance folded into the intro, quick start, option tables and tool notes; added a note on recovering from an expired login.

## [1.2.0] - 2026-11-24

### 新增

- 字幕择优：同一视频有多条字幕时，语言匹配的人工字幕优先于语言匹配的 AI 字幕，其次才是其它语言的字幕；默认偏好中文。
- 配置页扫码登录：WebUI 配置页提供二维码、状态行、“获取登录二维码”与“退出登录”控件；凭据保存在插件数据目录的 `credential.json`。
- 链接识别新增 av 号（`av170001` / 纯数字 / `/video/av…` 链接）、`bili2233.cn` 短链与整段分享文本。
- 链接中的 `?p=N` 自动作为分 P 号。
- 长度保护：超限时保留开头 60% 与结尾 40%，提示总长与省略比例；新增 `offset` 参数从任意位置翻页读取。
- 字幕缓存：默认有效期 1 小时、最多 64 条，过期条目顺带清理，超出容量淘汰最久未使用的条目；配置项 `cache.ttl_seconds`、`cache.max_entries`。
- 失败原因细化：视频不存在、没有字幕、该分 P 没有字幕、登录失效、风控、短链非 B 站域、网络超时分别返回具体提示。
- 新增 `AGENTS.md`。

### 变更

- 对 LLM 暴露的工具统一为 `bili_view`（参数 `video`、`page`、`offset`），默认启用，无需开关。
- 配置结构调整为 `plugin` / `view` / `cache` 三组；`view.max_chars` 默认 20000。
- manifest 声明收窄：宿主 `1.4.8~1.4.99`，SDK `2.23.0~2.23.99`；依赖新增 `qrcode`、`pillow`。
- 单元测试覆盖链接解析、SSRF 校验、缓存、长度保护、失败原因映射与扫码状态机。

### 移除

- 移除工具 `bilibili_caption` 与 `bilibili_read`。
- 移除配置项 `bilibili_cookie.sessdata`、`bilibili_cookie.bili_jct`、`read_settings.*`。
- 移除 manifest 能力声明 `component.enable`、`component.disable`。

### Added

- Subtitle selection: when a video has several subtitle tracks, a manual track in the preferred language comes before an AI track in that language, and tracks in other languages come last; the preferred language defaults to Chinese.
- QR-code login on the config page: the WebUI config page provides a QR code, a status line, and "Get login QR code" / "Log out" controls; credentials are stored in `credential.json` under the plugin data directory.
- Link recognition now covers av numbers (`av170001`, bare digits, `/video/av…` links), `bili2233.cn` short links, and whole share texts.
- `?p=N` in a link is used as the part number.
- Length protection: over-limit text keeps the first 60% and last 40% and reports the total length and omitted ratio; the new `offset` parameter pages through any position.
- Subtitle cache: default TTL of 1 hour and up to 64 entries; expired entries are purged on access and the least recently used entry is evicted when over capacity; options `cache.ttl_seconds` and `cache.max_entries`.
- Specific failure reasons: video not found, no subtitles, no subtitles for this part, login expired, risk control, short link outside Bilibili domains, and network timeout each return a distinct message.
- Added `AGENTS.md`.

### Changed

- The tool exposed to the LLM is unified as `bili_view` (parameters `video`, `page`, `offset`), enabled by default with no switch.
- Config restructured into `plugin` / `view` / `cache` groups; `view.max_chars` defaults to 20000.
- Manifest ranges narrowed: host `1.4.8~1.4.99`, SDK `2.23.0~2.23.99`; dependencies add `qrcode` and `pillow`.
- Unit tests cover link parsing, SSRF validation, cache, length protection, failure-reason mapping, and the QR login state machine.

### Removed

- Removed tools `bilibili_caption` and `bilibili_read`.
- Removed config options `bilibili_cookie.sessdata`, `bilibili_cookie.bili_jct`, and `read_settings.*`.
- Removed manifest capabilities `component.enable` and `component.disable`.

## [1.1.0] - 2026-09-14

### 新增

- **配置界面多语言（en-US / ja-JP）**：WebUI 配置页的字段标题、提示与占位文本、分区标题与分区描述按界面语言自动切换（宿主界面语言支持中文/英文/日文/韩文，无对应译文时回退中文），manifest 声明 `supported_locales`。
- 新增配置界面 i18n 回归测试：离线生成配置 Schema，校验各语言覆盖率、数值一致与技术标识符保全。

### Added

- **Multilingual config UI (en-US / ja-JP)**: field labels, hints and placeholder texts, section titles and section descriptions on the WebUI config page switch automatically with the interface language (the host interface language supports Chinese/English/Japanese/Korean, falling back to Chinese when no translation exists), and the manifest declares `supported_locales`.
- Added a config UI i18n regression test: it generates the config Schema offline and verifies per-language coverage, value consistency and preservation of technical identifiers.

## [1.0.1] - 2026-09-07

### 新增

- **多分 P 视频字幕支持**：`bilibili_caption` / `bilibili_read` 新增可选参数 `page`（分 P 号，从 1 开始计数，默认 1），可获取多分 P 视频指定分 P 的字幕；多分 P 视频的返回标题行标注分 P（如 `[字幕] 标题 (P2)`），单 P 视频保持原样。分 P 越界时返回友好提示（如「视频《…》没有第 3 个分 P（共 2 个分 P）」）。

### 修复

- 修复裸短码兜底对任意非链接文本发起网络请求的问题：输入不含 BV 号、不含短链域名时，仅对 5-13 位字母数字的疑似短码走 b23.tv 解析，其余直接判失败（与 AstrBot 版同步）。
- 字幕下载异常日志脱敏：网络异常对象经 `ClientResponseError.__str__` 输出时会把含签名的完整字幕 URL 写进日志，现改为只记录异常消息，防止签名泄露到日志。

### 变更

- b23.tv 短链解析逐跳优化：重定向链中任一跳的 URL 已含 BV 号即提前返回，不再继续请求最终视频页面；短链域名改用 urlparse 按 hostname 精确判断（原先的子串匹配会把路径中偶然含 "b23" 的链接误路由进短链解析）。
- 链接解析失败改为抛出 `BvidParseError` 异常（原先以返回值 `"error"` 作为失败信号），对用户的错误提示保持不变。
- 依赖 `bilibili-api-python` 锁定上限版本 `<17.0.0`，避免上游大版本破坏性变更导致插件静默失效。
- 移除不可达的 Cookie 异常分支（行为不变）。
- 新增短链逐跳解析、裸短码门禁、分 P 参数透传/越界与异常路径回归测试（19 → 29 用例）。
