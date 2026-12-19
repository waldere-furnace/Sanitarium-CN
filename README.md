# Sanitarium Enhanced《疯人院：增强版》Steam 简体中文补丁

**[下载增强版简体中文补丁 v0.3.2](https://github.com/waldere-furnace/Sanitarium-CN/releases/download/enhanced-v0.3.2/SanitariumEnhanced_CN_v0.3.2_CG-Lock.zip)**　·　[发布说明](https://github.com/waldere-furnace/Sanitarium-CN/releases/tag/enhanced-v0.3.2)　·　[旧版下载](https://github.com/waldere-furnace/Sanitarium-CN/releases/tag/v1.0.0)

剧情文本沿用 **ChinaAVG** 汉化组的译文。**章节标题和图鉴由 AI 翻译**。

> **试玩与反馈**　本次增强版汉化只人工试玩了个别章节，尚未完整通关。如果遇到漏译、显示异常或卡关等问题，欢迎在 [B 站视频评论区](https://www.bilibili.com/video/BV1d4mZzdEgd/) 留言，或在 [GitHub Issues](https://github.com/waldere-furnace/Sanitarium-CN/issues) 联系我。请尽量附上游戏版本、所在章节和复现步骤。

适配 **Steam Windows 64 位 · AppID 4980620 · Build 27431776**。安装前请确认游戏版本。

| Steam 库中的名称 | 补丁 | 如何辨认 |
| --- | --- | --- |
| [Sanitarium Enhanced](https://store.steampowered.com/app/4980620/) | [增强版 v0.3.2](https://github.com/waldere-furnace/Sanitarium-CN/releases/download/enhanced-v0.3.2/SanitariumEnhanced_CN_v0.3.2_CG-Lock.zip) | 根目录有 `Sanitarium.exe` 和 `Sanitarium_Data` |
| [Sanitarium (Legacy)](https://store.steampowered.com/app/284050/) | [旧版 v1.0.0 下载](https://github.com/waldere-furnace/Sanitarium-CN/releases/tag/v1.0.0) | 根目录有 `Asylum.exe`，文本在 `Data\EN` |

## 安装增强版补丁

1. 退出游戏，在 Steam 库中右键游戏，选择“管理 → 浏览本地文件”。
2. 按压缩包内 `Original-SHA256.txt` 的清单，把将要覆盖的 12 个原文件备份到游戏目录外。
3. 将压缩包内的 `Sanitarium_Data` 解压到 `Sanitarium.exe` 所在文件夹，合并文件夹并覆盖同名文件。不要再套一层 `Sanitarium_Data`。
4. 启动游戏，语言选“简体中文”，在文本选项里开启“影片字幕”和“互动字幕”。补丁使用原英文槽位。

**字体设置**　完整补丁默认使用黑体。将“中文字体设置.exe”放到 Sanitarium.exe 所在目录，退出游戏后运行，选好字体并点击“应用字体”，再启动游戏即可。点击“恢复默认”可切回黑体。 已安装 v0.3.2 的玩家也可以[单独下载字体设置工具](https://github.com/waldere-furnace/Sanitarium-CN/releases/download/enhanced-v0.3.2/SanitariumEnhanced_CN_v0.3.2_FontSettings.zip)。

要卸载，请恢复同版本备份，或在 Steam 中验证游戏文件完整性。验证也会还原其他被修改的游戏文件。游戏更新后请先确认补丁兼容性。

## 官方增强版改了什么

- 游戏本体新增**跑步**和**交互标识**。按住 Shift 可以跑步，开启互动提示可以高亮可交互物件。另有手柄支持、按键重绑定、自动存档与对白跳过选项。
- 支持宽屏、画面滤镜及过场扫描线。大宅和虫巢的个别房间只有 640 像素宽，即使启用宽屏，引擎也会收窄这些房间的视野。
- 新增人物档案、美术图鉴、配乐和开发资料等附加内容。

详见 [Steam 商店介绍](https://store.steampowered.com/app/4980620/) 和 [开发团队更新说明](https://steamcommunity.com/app/4980620/discussions/0/569305282187113896/)。

## 中文补丁做了什么

- **正文与字幕**　沿用 ChinaAVG 译文，适配增强版文本编号和过场字幕分段，统一中文标点，重译 13 个章节标题，按增强版目录编号。中文字体默认使用黑体，保留游戏原有文字配色。
- **界面和附加内容**　翻译主菜单、设置、操作提示、游戏手册、成就与影片列表，补齐 84 份人物档案、32 个曲名和 13 个图鉴章节标题。
- **英文谜题**　某些刚需英文的解谜会保留英文单词和首字母。把鼠标移到三块黑板的上沿即可查看中文全文，移开恢复英文。
- **移动速度**　补丁在官方跑步功能的基础上**加快了走路速度。** 现在普通走路相当于增强版原来的跑步速度，按住 Shift 或手柄跑步键可达到原跑速的 1.5 倍。动画、对白和剧情计时保持原速。旧版 F6 至 F8 全局倍速不适用于增强版。
- **影片防误触**　原生播放器中所有影片都受保护，包括编号 0。鼠标左键不会跳过，**使用ESC键跳过**。普通对白由游戏的“允许跳过所有对白”选项控制。

## 使用范围

保留英语配音、制作人员原名和解谜所需英文。原画、扫描件及影片画面中直接绘入的外文未做图像汉化。补丁不含存档，不改变成就记录。


## 旧版补丁留档

[旧版 Steam 商店页](https://store.steampowered.com/app/284050/) 已标明停止销售。已拥有旧版的玩家仍可使用以下资源。仓库里的 `SanitariumCN`、`dist` 和旧安装脚本适用于 Legacy。

- [GitHub 旧版 v1.0.0](https://github.com/waldere-furnace/Sanitarium-CN/releases/tag/v1.0.0) · [直接下载 SanitariumCN.zip](https://github.com/waldere-furnace/Sanitarium-CN/releases/download/v1.0.0/SanitariumCN.zip)
- [百度网盘](https://pan.baidu.com/s/1M1qIW77FQsJHLwvRldwaDA?pwd=ptmu)（提取码 `ptmu`） · [夸克网盘](https://pan.quark.cn/s/f20b3cb0443a?pwd=fsJs)（提取码 `fsJs`）
- [旧版安装与操作说明](https://github.com/waldere-furnace/Sanitarium-CN/blob/v1.0.0/README.md) · [旧版演示视频](https://www.bilibili.com/video/BV1VApE6YEx3/)

## 署名

原中文译文来自 **ChinaAVG**。技术绿色由 habit、Shane007 完成，翻译工具由 Alexfont 提供。XQ、Jin、Neo、CaesarZX 翻译，CaesarZX 整理，Neo、XQ 校对，Bro.ichi 润色。

增强版补译、程序适配与测试使用了 Codex 辅助。旧版补丁的程序参考、工具与署名见旧版说明。

本项目为非商业爱好者补丁，需要已安装的正版游戏。游戏与原译文的权利归各自权利人所有。
