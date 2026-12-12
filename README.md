# Fangnai-byte 的 AstrBot 插件仓库合集

Fangnai-byte 名下 AstrBot / DeepSeek Harness 相关插件与开发资料的索引。每个插件都独立成库，本仓只做目录，不存放源码。

## 功能插件

| 插件 | 说明 | 语言 | 版本 |
| --- | --- | --- | --- |
| [astrbot_plugin_group_log_archive](https://github.com/Fangnai-byte/astrbot_plugin_group_log_archive) | 群聊日志归档：分群按天导出聊天记录，支持图片保存、AI 命名、脱敏 | Python | 1.5.9 |
| [astrbot_plugin_stardust_diary](https://github.com/Fangnai-byte/astrbot_plugin_stardust_diary) | 智能记忆：重要记忆长期保存，日常消息保留一天，按群隔离，按需注入上下文 | Python | 1.12.4 |
| [astrbot_plugin_smart_reply](https://github.com/Fangnai-byte/astrbot_plugin_smart_reply) | 智能自动回复：指定群生效、群/用户白黑名单、频次粗筛 + 模型语境判断，被无视自动降频；v2.3 起自带**主动消息**（场景判断该不该开口 → 走正常管线生成） | Python | 2.3.3 |
| [astrbot_plugin_full_prompt](https://github.com/Fangnai-byte/astrbot_plugin_full_prompt) | 修复唤醒词 / At 被剥离导致提交给 LLM 的提示词残缺的问题 | HTML | 1.5.12 |
| [astrbot_plugin_speak_rank](https://github.com/Fangnai-byte/astrbot_plugin_speak_rank) | 群内发关键词即可查看本群发言排行：今日 / 本周（周一起）/ 累计 | Python | 1.2.3 |
| [astrbot_plugin_peak_whitelist0d00](https://github.com/Fangnai-byte/astrbot_plugin_peak_whitelist0d00) | 准入名单：只让名单里的群、名单里的人触发机器人，没有时间限制（2.0 去掉了 1.x 的时段限制） | Python | 2.0.0 |
| [astrbot_plugin_qzone_publish](https://github.com/Fangnai-byte/astrbot_plugin_qzone_publish) | 用 `/说说 内容` 直接在 QQ 空间发一条说说 | Python | 0.4.1 |
| [astrbot_plugin_ds_status](https://github.com/Fangnai-byte/astrbot_plugin_ds_status) | 订阅状态页 RSS，有新动态推送到 QQ | Python | 0.3.0 |
| [astrbot_plugin_daily_weather](https://github.com/Fangnai-byte/astrbot_plugin_daily_weather) | 每日天气：定时推送天气预报卡片，和风天气优先，没配 Key 自动用免密钥的 Open-Meteo | Python | 1.5.0 |
| [astrbot_plugin_self_msg_guard](https://github.com/Fangnai-byte/astrbot_plugin_self_msg_guard) | 自消息守卫：拦截机器人自身消息，防止自转循环 | Python | 0.2.1 |
| [astrbot_plugin_plugin_cache](https://github.com/Fangnai-byte/astrbot_plugin_plugin_cache) | 插件二级缓存：按需唤醒休眠插件，用完即关 | Python | v1.0.0 |
| [astrbot_plugin_comfyui_local](https://github.com/Fangnai-byte/astrbot_plugin_comfyui_local) | 把本地 ComfyUI 接进 AstrBot：聊天里一句话出图，支持指定 / 展示工作流，含内容兜底与出图日志 | Python | 1.0.0 |
| [astrbot_plugin_tarot](https://github.com/Fangnai-byte/astrbot_plugin_tarot) | 塔罗占卜：七个牌阵（单张到凯尔特十字十张），每个位置有含义，本地画纸质牌阵图并附一段解读 | Python | 1.1.1 |
| [astrbot_plugin_lingqian](https://github.com/Fangnai-byte/astrbot_plugin_lingqian) | 六十甲子灵签：抽一支，出签条图（竖排签诗、签号、朱印），附签诗、卦头故事和一句白话 | Python | 0.6.4 |
| [astrbot_plugin_keyword_reply](https://github.com/Fangnai-byte/astrbot_plugin_keyword_reply) | 关键词自动回复：监测到指定内容就发送指定内容，支持包含 / 精确 / 正则匹配、文本与图片回复、冷却时间防刷屏 | Python | 1.2.1 |
| [dsh-deepspace-theme](https://github.com/Fangnai-byte/dsh-deepspace-theme) | DeepSeek Harness Web GUI 的 deepspace 玻璃拟态主题 | JavaScript | 0.1.0 |
| [astrbot_plugin_refusal_guard](https://github.com/Fangnai-byte/astrbot_plugin_refusal_guard) | 违禁词在进入上下文之前就剥掉，词表没收录的词导致拒答时把那条消息掩成占位符 | Python | 0.1.1 |
| [dsh-refusal-guard](https://github.com/Fangnai-byte/dsh-refusal-guard) | DeepSeek Harness 版：挂 agent/pre-step，违禁词在进入这一轮之前换成占位符，掩码结果会落盘 | JavaScript | 0.2.0 |

## 开发资料

| 资料 | 说明 |
| --- | --- |
| [astrbot-plugin-dev](https://github.com/Fangnai-byte/astrbot-plugin-dev) | AstrBot 4.28.0 插件开发参考：命令与事件过滤、事件钩子、LLM 工具、`_conf_schema.json`、metadata 打包、Star KV 存储、会话等待、Web API 与图片渲染 |
| [dsh-plugin-dev](https://github.com/Fangnai-byte/dsh-plugin-dev) | DeepSeek Harness 插件开发参考：宿主半边与客户端半边、`cordis.patch.yml` 行插入、profile bundle 接线、安装后验证 |

## 备注

以上插件均以 MIT 许可发布，各自仓库内保留完整提交历史与 Issues。

合集仓库本身位于 NekoHome-Studio 组织下，仅提供索引，便于统一查阅与发现。源码仓库归属 Fangnai-byte。
