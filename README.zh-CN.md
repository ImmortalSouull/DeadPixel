<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="DeadPixel" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/DeadPixel/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/DeadPixel?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/358"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

**Minecraft Java 与 Trepang2 同时运行，它的方块、生物和爆炸会出现在 Trepang2 的画面里**——深度正确、位于 HUD
之下、光照与场景一致。搭建掩体，看着它被子弹打烂；用专注放慢时间，Minecraft 也跟着变慢；把砖房炸成弹坑；一脚把僵尸踢到屋子另一头。

## 功能
- **画面中的 Minecraft。** Trepang2 的摄像机驱动 Minecraft 的摄像机；Minecraft 的画面按深度缓冲合成进 Trepang2
  （ReShade 插件），并由周围场景重新打光。
- **子弹时间，方块时间。** 专注（Q）会让 Trepang2 变慢——Minecraft 的世界也一起变慢：生物、TNT 引线、箭和粒子都按 Trepang2 的时间流速运行。
- **方块就是掩体——而且会碎。** 每个 Minecraft 方块在 Trepang2 中都是实体（你和 AI 会撞上，子弹会被挡住）。子弹按硬度破坏方块：
  泥土和玻璃一枪就碎，木板和石头要几枪，铁块要一整个弹匣，黑曜石永远打不碎。射击 TNT 会点燃它。
- **手雷会留下弹坑。** 破片手雷、榴弹、火箭和地雷也会在 Minecraft 里爆炸。
- **Minecraft 的 TNT 会稍微破坏 Trepang2 的房间。** 爆炸会掀飞家具和零散物件，炸掉旁边一块薄墙板（仅当后面有地板时）并留下焦痕。
  地板、门和脚本物件不受影响。可在 SETTINGS 中关闭。
- **两个游戏互相战斗。** 僵尸和苦力怕会攻击士兵和邪教徒；他们会真实地连射还击。TNT、苦力怕、箭和烟花会伤到 Trepang2 的人。
  你的飞踢能把生物踢飞，你的枪能击杀生物。
- **隐身（E）** 也能躲开 Minecraft 的生物。贴脸的生物会半透明显示。
- **建造模式（小键盘 0）。** 鼠标、滚轮和 1–9 交给 Minecraft：在你看着的地方放置方块——Trepang2 的地板、桌子、墙壁和椅子上都可以——
  使用任何物品；**E** 打开 Minecraft 的创造模式物品栏。
- **Minecraft 里的 Trepang2 关卡。** 地板、楼梯和墙壁会变成看不见的屏障，让生物能走遍每个关卡。每个关卡都有自己的一块 Minecraft 世界。

## 需求
- Windows 10/11，显卡能同时运行两个游戏（测试：RTX 4050 笔记本，1920×1200 下 60 fps）。
- **Trepang2**（Steam），在 build 2484（2024 年 7 月 30 日）上测试。单人。
- **Minecraft: Java 版** 及官方 Minecraft 启动器。DeadPixel 在独立的游戏文件夹中使用 Minecraft 26.3 与 Fabric Loader 0.19.5；
  启动器会在首次启动时自行下载游戏。

## 安装
1. 运行 **DeadPixel.exe**。它会自动找到 Trepang2（通过 Steam）和 Minecraft 启动器。
2. **INSTALL**——安装全部内容（约 30 MB）。Trepang2 文件夹中原有的文件会被备份。
3. **DEPLOY**——打开已选中 *DeadPixel* 配置的 Minecraft 启动器：在那里按 **开始游戏**。Minecraft 打开世界后，DeadPixel 会通过 Steam 启动 Trepang2。
4. 玩一个任务或战斗模拟。Minecraft 会出现在其中。

Windows SmartScreen 可能会提示未知发布者（exe 没有代码签名）：*更多信息 → 仍要运行*。部分杀毒软件会标记 `dwmapi.dll` / `dxgi.dll`
（UE4SS 和 ReShade 通过它们加载）：两者本来就是这样工作的。

## 操作
| 按键 | |
|---|---|
| 开火 | 子弹会破坏 Minecraft 方块并击中 Minecraft 的生物 |
| Q（专注） | Minecraft 跟你一起变慢 |
| E（隐身） | Minecraft 的生物会跟丢你 |
| 右键（飞踢） | 面前的生物被踢飞 |
| 小键盘 0 | 建造模式开/关（鼠标、滚轮和 1–9 交给 Minecraft） |
| 左键 / 右键 | 建造模式：挖掘、攻击、射箭 / 放置方块、使用物品 |
| 1–9、滚轮 | 建造模式：快捷栏格子 |
| E | 建造模式：Minecraft 物品栏（E 或 Esc 关闭） |
| F5 | 画面中的 Minecraft 开/关 |
| F6 | 重新校准地面 + 在面前放测试方块 |

## 设置
DeadPixel → **SETTINGS**：Minecraft 的渲染分辨率（默认 75%）、生物是否追杀你、友军是否也会与生物战斗。下次启动 Trepang2 时生效。

**崩溃报告：** 游玩结束后，启动器会检查游戏或 Minecraft 是否崩溃，并给作者发送简短报告（错误文本和调用栈，不含个人数据）。
SETTINGS →“Send crash reports”可以关闭。

## 卸载
DeadPixel → **INSTALL → UNINSTALL**（或 Windows *应用和功能 → DeadPixel*）。所有内容都会删除，备份的文件会还原，Minecraft 配置会被移除；
如果你要求，你的 Minecraft 世界会保留。

## 与 Trepang2 Co-op 一起使用
DeadPixel 和 [Trepang2 Co-op](https://github.com/ImmortalSouull/trepang2-coop)（1.0.29 或更新）可以按任意顺序装进同一个游戏。它们共用同一个 UE4SS，每个安装程序只添加自己的设置，
卸载其中一个不会影响另一个。在 1.1.x 上安装 DeadPixel 1.1.3 还会修复被 1.1.2 关掉的 Trepang2 Co-op。
- 在联机会话中 DeadPixel 暂时会自动关闭（联机支持正在开发中；单人游戏一切照常）。
- F6 和 F7 在两个模组里都有功能，按一次会同时触发两边。

## 疑难解答
- Trepang2 里看不到 Minecraft：开始关卡前 Minecraft 必须已进入世界；F5 切换画面。Trepang2 必须使用 DirectX 11 运行（默认；DEPLOY 会传入 `-dx11`）。
- 战斗模拟刚开始时专注没反应：Trepang2 本身的专注条一开始是空的（击杀会充能）。
- 日志：`…\Trepang2\CPPFPS\Binaries\Win64\ue4ss\UE4SS.log`、`…\ue4ss\Mods\T2Passthrough\history.log`、`…\Win64\ReShade.log`；
  Minecraft：`%LOCALAPPDATA%\DeadPixel\minecraft\logs\latest.log`。
- Trepang2 更新后：DeadPixel → INSTALL → REPAIR。

## 致谢
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)（MIT）、crosire 的 [ReShade](https://reshade.me)（BSD 3-Clause）、
  [Fabric Loader 与 Fabric API](https://fabricmc.net)（Apache 2.0）、rehan 的 *mc-gta5-passthrough* 示例（MIT）。
- 字体：Chakra Petch、Share Tech Mono、Press Start 2P、Russo One、Play、PT Mono（SIL Open Font License）。
- 由 Claude（Anthropic）在 Claude Code 中制作。粉丝作品，与 Trepang Studios、Team17、Mojang Studios 或 Microsoft 无关。
  *Trepang2* 和 *Minecraft* 是其所有者的商标。

## 许可
© 2026 ImmortalSouull。保留所有权利——本模组**不是开源的**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/trepang2/mods/358)。你可以游玩、在视频和直播中展示（注明模组名、作者 ImmortalSouull 以及下载页面并附链接），也可以加入 Nexus Collections。重新上传、修改版本、翻译和复用代码需要我的许可——Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
