# GW2 ChatLens（GW2 通译）

《激战2》（Guild Wars 2）Nexus 插件：**全频道 AI 实时聊天翻译 + 原生 LFG 中文招募旁挂翻译**。单个 `GW2ChatTranslate.dll` 即可运行，不需要 Python、OCR 引擎或后台常驻程序。

## 下载与安装

1. 打开本仓库 [**Releases**](https://github.com/pixel952700/gw2-chatlens/releases/latest) 页面，下载最新版本的 `GW2ChatTranslate-v1.1.0.zip`（也可以直接下裸 `GW2ChatTranslate.dll`）。
2. 解压后把 **`GW2ChatTranslate.dll`** 复制到游戏的 **`Guild Wars 2\addons\`** 目录（替换前建议备份旧 DLL）。
3. 确保已安装 **Nexus** 加载器；启动游戏后按 **Ctrl+O** 打开 Nexus 菜单，确认 **GW2 ChatLens** 处于已加载状态。
4. 中文显示若出现方块/问号：在 Nexus 设置里把界面字体 `UserFont` 换成含中文字形的字体（如 `Font.ttf`），或在本插件「设置 → 外观」里直接选微软雅黑 / 黑体 / 方正粗圆。

## 快捷键与基本使用

| 快捷键 | 作用 |
|---|---|
| **F7** | 显示 / 隐藏聊天翻译主窗口（可在 Nexus → Keybinds 改键） |
| **F8** | 开启 / 关闭 LFG 中文招募翻译窗（可绑定跟随游戏窗口） |

- **聊天翻译**：自动接收地图、队伍、团队、密语、公会、PvP/WvW、本地频道。纯中文聊天与纯数字消息本地跳过，不消耗 API 额度。
- **翻译服务**：在「设置 → 服务」选 DeepSeek（推荐 `deepseek-flash`）或国内直连服务商（智谱、硅基流动、通义千问、Kimi、豆包、混元、讯飞）粘贴 API Key；未配置 Key 时默认使用免费 MyMemory 公共接口。也支持自定义 OpenAI 兼容接口和本地 Ollama。
- **LFG 过滤**：LFG 中文窗标题栏点 **滤售** 可一键隐藏带打/出售广告行；「设置 → 通用 → LFG 只看关键词」可只看指定招募。

## v1.1.0 更新摘要

- 注册表 API Key 全部 **Windows DPAPI 加密**存储，旧明文 Key 自动迁移为密文（换电脑后需重填一次 Key）。
- 批量 LFG 翻译改为 **id 编号严格回填**并拦截异常拒答/注入输出，失败行单独「重试」，杜绝错行贴错译文。
- 补齐「发送前先在输入框预览译文（自己回车确认）」开关并对新装默认开启；支持配置网络代理；发送防连点与西里尔显示提醒。

## 分发与使用说明

- 本仓库提供说明与编译好的 Release 下载（闭源二进制分发，源码私有维护）。
- 插件读取玩家已经可见的聊天与 LFG 文本用于翻译展示，不修改原生 LFG 列表、不自动发言或自动化战斗；若 Nexus 中已安装官方库独立版 **Events: Chat**，插件会自动优先使用独立版。
- 根据 ArenaNet [第三方程序政策](https://help.guildwars2.com/hc/en-us/articles/360013625034-Policy-Third-Party-Programs)，ArenaNet 不审核、不背书任何第三方工具，使用第三方插件均需自行承担风险。
- 发送到外部翻译接口的聊天内容将由你选择的翻译服务商处理，请留意其隐私政策与 API 资费规则。

Nexus、Guild Wars 2、Events: Chat 等名称与相关权利归各自所有者。
