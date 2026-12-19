# 补丁发布记录

## 《疯人院：增强版》简体中文补丁 v0.3.3

适用于 Steam Windows 64 位版 **Sanitarium Enhanced**（AppID 4980620，Build 27431776）。

剧情文本沿用 **ChinaAVG** 汉化组的译文。**章节标题和图鉴由 AI 翻译**，包括 84 份人物档案和美术图鉴的章节标题。增强版新增的菜单、手册、成就等文本也由 AI 补译。

**试玩与反馈**　本次增强版汉化只人工试玩了个别章节，尚未完整通关。如果遇到漏译、显示异常或卡关等问题，欢迎在 [B 站视频评论区](https://www.bilibili.com/video/BV1VApE6YEx3/) 留言，或在 [GitHub Issues](https://github.com/waldere-furnace/Sanitarium-CN/issues) 联系我。请尽量附上游戏版本、所在章节和复现步骤。

### 官方增强版与汉化补丁的区别

增强版游戏本体新增了跑步和交互标识，可高亮显示能互动的物件。汉化补丁在此基础上加快了走路速度。普通走路相当于增强版原来的跑步速度，按住 Shift 或手柄跑步键可达到原跑速的 1.5 倍。动画、对白和剧情计时保持原速。

- **官方增强版**还加入了手柄支持、按键重绑定、自动存档、宽屏显示和附加内容。详见[开发团队更新说明](https://steamcommunity.com/app/4980620/discussions/0/569305282187113896/)。
- **汉化补丁**适配了增强版的对白、字幕和界面，修复了手册字库并统一中文标点。默认使用黑体，沿用原版文字配色。三块黑板保留英文，鼠标移到上沿即可查看中文。原生播放器中的影片均有鼠标左键防误触保护，按空格可跳过。
- 本包保留原有图鉴解锁条件，不含存档。原画和扫描件里直接绘入的外文及英语配音保持原样。

### 安装

下载[增强版完整补丁（已含字体设置）](https://github.com/waldere-furnace/Sanitarium-CN/releases/download/enhanced-v0.3.3/SanitariumEnhanced_CN_v0.3.3.zip)。退出游戏，按包内清单备份原文件。将 `Sanitarium_Data` 解压至 `Sanitarium.exe` 所在目录，合并并覆盖。启动后选择“简体中文”，开启“影片字幕”和“互动字幕”。

**字体设置**　完整补丁默认使用黑体。将“中文字体设置.exe”放到 Sanitarium.exe 所在目录，退出游戏后运行，选好字体并点击“应用字体”，再启动游戏即可。点击“恢复默认”可切回黑体。 已安装 v0.3.2 的玩家也可以[单独下载字体设置工具](https://github.com/waldere-furnace/Sanitarium-CN/releases/download/enhanced-v0.3.3/SanitariumEnhanced_CN_v0.3.3_FontSettings.zip)。

完整补丁 SHA-256　`8148c4d04dc685195af356eaadd7294bd350a0a268416d8e42206526da81043b`

字体设置工具 ZIP SHA-256　`8246a849db032739009b198dc300cdf2090751c1d1bdfe712339448a7ca94a31`

仍在玩 Sanitarium (Legacy) 的玩家请下载[旧版 v1.0.0 补丁](https://github.com/waldere-furnace/Sanitarium-CN/releases/tag/v1.0.0)。两个版本不能混用。

---

## Sanitarium (Legacy) v1.0.0 · 旧版首个公开版本

覆盖即用整合包（不包含游戏本体）：

- 全篇中文：对白、选项、物件交互、菜单、读档、章节标题
- 长中文自动换行，不重复、不压头像；全角标点规范化
- CG 字幕排版、字体颜色跟随（不混色）
- 非开场 CG 鼠标跳过保护（键盘跳过保留）
- 窗口尺寸自适应 + 自动居中
- 全局倍速 F6 / F7 / F8，状态写入 sanitarium_cfg.txt

已完整通关验证（第 1–13 章）。

**安装**：把 `SanitariumCN.zip` 解压到游戏根目录覆盖即可。
**注意**：三块黑板（资源 1068–1075）刻意保留英文，是解谜的一部分，不要汉化。
