# GW2 通译 ChatLens（GW2ChatTranslate）

激战2 Nexus 聊天 / LFG 实时翻译插件（中文界面，内嵌聊天事件桥，支持多家翻译服务）。

## 下载与一键安装（直接拖进游戏目录）

最新版本：**v1.2.0**
1. 到 [Releases 最新页](https://github.com/pixel952700/gw2-chatlens/releases/latest) 下载 **`GW2ChatLens-v1.2.0.zip`**。
2. 退出游戏，解压这个 zip。
3. 把解压出的全部内容（`d3d11.dll`、`THIRDPARTYSOFTWAREREADME.txt`、`addons` 文件夹等）**直接拖进游戏根目录**（包含 `Gw2-64.exe` 的文件夹）覆盖即可。
4. 正常通过 Steam 或官方启动器启动游戏，按 **F7** 显示/隐藏翻译主窗口，**F8** 开关原生 LFG 中文翻译。

> 如果已装过同版本 Nexus，也可以只把 zip 里的 `addons` 文件夹拖进游戏根目录覆盖。覆盖前建议备份原有插件文件。

## 免 Key 与翻译服务说明

- 公开正式版 **不含任何预设 API Key**；默认使用免 Key 的 **MyMemory** 公共翻译，进游戏即可直接翻译。
- 需要更高质量的翻译，可在插件 **设置 → 服务** 中选择 DeepSeek、智谱、硅基流动、Kimi、通义千问等服务商并填入你自己的 API Key（Key 以 Windows DPAPI 加密保存在本机注册表）。

## v1.2.0 更新内容

- **内置 5 款中文字体**：方正粗圆（默认）、MiSans、鸿蒙黑体、霞鹜文楷、得意黑，打包在单 DLL 内，不依赖外部字体文件。
- **修复切换字体闪退**：修复字体数据所有权与切换时同帧释放旧图集导致的 `0xC0000374` 堆损坏崩溃，改为下一帧安全重建。
- **翻译体验优化**：清理 LFG 中文输出中的英文缩写残留，统一时间戳字号缩放基准；保留 LFG 英文缩写清理与术语词库。
- **内嵌 Events: Chat**：单 DLL 集成聊天事件桥，无需单独安装 Events: Chat 插件。
- 提供多服务商独立 Key 管理、批量 LFG 按 ID 回填、翻译缓存、广告过滤、DPAPI 密钥加密与可选自编译内置 Key 支持。

## 校验与测试

- 本 Release DLL SHA-256：`aaab6a2daeca9aead848e56f030dd6e841f35d204020be21ae6da38d35936223`（52,466,862 字节）。
- Nexus 插件签名：`0x6A7B3C21`，版本 `1.2.0`。
- 发布前 Windows 原生测试：`core_tests` **498 通过 / 0 失败**；`smoke` **20 次加载/卸载循环通过**；二进制明文 Key 扫描为 0。

## 许可证说明

- 插件代码开源，第三方依赖说明见源码仓库说明与包内 `THIRDPARTYSOFTWAREREADME.txt`（Nexus 加载器第三方许可证）。
- 内嵌字体版权归原作者所有（方正粗圆、MiSans、HarmonyOS Sans、LXGW WenKai、Smiley Sans），请遵循各自字体许可条款。
