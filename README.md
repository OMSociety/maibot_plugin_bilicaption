<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/maibot_plugin_bilicaption/main/logo.png" width="192" alt="BiliCaption Logo"><br>BiliCaption B站视频字幕解读</h1>

**B 站视频字幕读取助手** —— 扫码登录 · 多格式链接识别 · 长度保护与翻页 · 字幕缓存

[![Version](https://img.shields.io/github/v/tag/OMSociety/maibot_plugin_bilicaption?label=version&color=blue)](https://github.com/OMSociety/maibot_plugin_bilicaption/releases)
[![MaiBot](https://img.shields.io/badge/MaiBot-1.5.0%E2%80%931.5.99-green.svg)](https://github.com/Mai-with-u/MaiBot)
[![License](https://img.shields.io/badge/license-MIT--NA-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/maibot_plugin_bilicaption)](https://github.com/OMSociety/maibot_plugin_bilicaption/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/maibot_plugin_bilicaption)](https://github.com/OMSociety/maibot_plugin_bilicaption/issues)

[快速开始](#快速开始) • [配置项说明](#配置项说明) • [LLM 可调用工具](#llm-可调用工具) • [更新日志](CHANGELOG.md)

</div>

读取 B 站视频字幕原文交给当前对话的 bot，用于理解、总结、评价或回答与视频相关的问题。输入可以是 BV 号、av 号、含 `?p=` 分 P 的完整链接、b23.tv 与 bili2233.cn 短链，或整段分享文本。

---

## 快速开始

### 第一步：安装

MaiBot WebUI → 插件市场 → 搜索 `bilicaption`

### 第二步：扫码登录（必需）

1. 打开 MaiBot WebUI → 插件管理 → BiliCaption → 配置页。
2. 点击“获取登录二维码”，用 B 站 App 扫码并在手机上确认。
3. 状态显示「已登录」后，发一条视频链接让麦麦总结。登录失效时退出后重新扫码。

登录凭据保存在插件数据目录的 `credential.json`，退出登录时删除。

---

## 配置项说明

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `view.max_chars` | int | `20000` | `bili_view` 单次返回的字幕最大字符数，`0` 表示不限制 |
| `cache.ttl_seconds` | int | `3600` | 字幕缓存有效期（秒），`0` 关闭缓存 |
| `cache.max_entries` | int | `64` | 字幕缓存最大条数，超出后淘汰最久未使用的条目 |

在插件配置页调整以下选项，或修改已有配置中的对应分区：

```toml
[view]
max_chars = 20000

[cache]
ttl_seconds = 3600
max_entries = 64
```

---

## LLM 可调用工具

例如，发送「请总结这个视频的第二部分」并附上链接。`bili_view` 读取已有的人工或 AI 字幕，不转录无字幕视频。

| 参数 | 类型 | 必填 | 说明 |
|:----|:----|:----:|:-----|
| `video` | string | 是 | BV 号、av 号、视频链接、短链或分享文本 |
| `page` | integer | 否 | 分 P 号，从 1 开始；链接已带 `p` 参数或单 P 视频无需传 |
| `offset` | integer | 否 | 从全文第 offset 个字符起连续读取一段；结果提示字幕被省略时用于读取后续内容 |

长字幕可分段读取。想看被省略的部分，可以直接让麦麦继续读。

## 支持

如果这个插件对你有帮助，欢迎点亮 Star，有问题和建议请提交 [Issue](https://github.com/OMSociety/maibot_plugin_bilicaption/issues) 或 [Pull Request](https://github.com/OMSociety/maibot_plugin_bilicaption/pulls)。

## 许可证与致谢

本项目由 [OMSociety](https://github.com/OMSociety) 维护，采用 [MIT-NA](LICENSE) 许可。第三方内容按各自许可使用。详见[来源与致谢](NOTICE.md)。
