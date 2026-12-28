# 京杭筑迹

![《京杭筑迹》游戏封面](Assets/%E5%9B%BE%E7%89%87%E7%B4%A0%E6%9D%90/%E5%B0%81%E9%9D%A2.jpg)

《京杭筑迹》是一款以京杭大运河和中国传统营造技艺为主题的 **Unity 2D 剧情解谜游戏**。从北京一路南下到杭州，沿途参与斗拱组装、建筑修缮、园林探索和榫卯练习，最后动手搭一座西湖廊桥。

你叫沈榫，是一名古建匠人的学徒。师父去世后，留给你一封指路的信。沿着运河南下，你会遇见修不起屋顶的赵家人，也会遇见坐拥园亭却有满腹疑问的盐商。每修好一处建筑，你就能多读到一段师父的往事。

[作品演示](#作品演示) · [五关路线](#五关路线) · [实机画面](#实机画面) · [美术手稿](#美术手稿) · [基本操作](#基本操作) · [打开工程](#打开工程) · [工程结构](#工程结构) · [项目成员](#项目成员)

## 作品演示

- [省赛演示视频（B 站）](https://www.bilibili.com/video/BV1sCQEB4E9i/) · 2026 年第十八届上海市大学生计算机应用能力大赛
- [国赛演示视频（B 站）](https://www.bilibili.com/video/BV1WmGy6AE1P/) · 2026 年第十九届中国大学生计算机设计大赛

> **版本说明**：参赛版依赖的 AI 服务已失效，无法正常通关。视频和截图记录的是当时的参赛版本。公开源码已调整扬州问答逻辑，尚未验证能否完整通关。

## 五关路线

![运河主地图：从北京出发，经台儿庄、扬州、苏州抵达杭州](docs/gameplay/route.jpg)

| 关卡 | 玩法 | 场景入口 |
| --- | --- | --- |
| 北京 | 攀爬、拼图和建筑知识答题，最后组装斗拱。 | [进入北京](Assets/Level1/Scenes/1_Beijing.unity) |
| 台儿庄 | 完成修缮任务，通过对话选择推进剧情。 | [台儿庄开场](Assets/Level2/Scenes/2_1_Taierzhuang.unity) |
| 扬州 | 用营造工具检查和修复台基，完成剧情问答。 | [扬州开场](Assets/Level3_YangzhouPavilion/Scenes/Level3_Intro.unity) |
| 苏州 | 探索荷池、山楼、长廊和雨亭，收集线索、完成拼图与搭建。 | [苏州开场](Assets/Level4_Suzhou/Scenes/Level4_Intro.unity) |
| 杭州 | 练习透榫、半榫、燕尾榫和馒头榫，再分阶段搭建西湖廊桥。 | [杭州开场](Assets/Level5_Hangzhou/Scenes/Level5_Scene1_Opening.unity) |

## 实机画面

**北京 · 拼一座斗拱**

站在屋檐下仰望，很难一眼看清斗拱由哪些木件组成。北京关把它拆成一组散件，让你边看图样边动手，和画面另一侧的对手比拼组装速度。

![北京关的双侧斗拱拼装界面](docs/gameplay/dougong.jpg)

**台儿庄 · 修屋的钱不够，怎么办？**

赵家要换三根檩子，买齐杉木得花 6.6 两银子，你手里却只有 2 两。到了码头市场，你会跟商贩讨价还价，还是改用枣木？这次选择将推动后续的修缮剧情。

![台儿庄码头市场：与商贩讨价还价，或选择枣木代替](docs/gameplay/taierzhuang.jpg)

**扬州 · 给亭子查病因**

先用工具探查台基，再向黄老爷解释你的判断。参赛版在这里安排了与角色的问答：除了找出哪里需要修，还得说清楚为什么。

![扬州亭台修缮：工具探查提示和黄老爷的追问](docs/gameplay/yangzhou.jpg)

**苏州 · 循着线索游园**

从荷池到雨亭，线索藏在不同的景点里。先在园中选择去处，再把沿途找到的碎片拼起来，完成后续搭建。

![苏州园林中可供探索的景点](docs/gameplay/garden.jpg)

**杭州 · 把榫卯用在桥上**

最后一关先让你练习四种榫卯，再把视角从两个木件的接合处拉远到整座廊桥。你要对照图纸，分阶段把构件安放到桥身上。

![杭州关的廊桥搭建图纸与木构件](docs/gameplay/bridge.jpg)

## 美术手稿

把太和殿和运河街巷的草图放在一起看，能看出两种不同的取景方式。宫殿正对着玩家，台阶把视线引向中轴；街巷两边的屋檐向远处收拢，留出一条可以走进去的路。

<img src="docs/art/hall.jpg" alt="宫殿正立面与中轴台阶线稿" width="49%"> <img src="docs/art/street.jpg" alt="街巷两侧的屋檐与街道透视线稿" width="49%">

[翻看全部 10 张精选手稿](docs/sketchbook.md) · [阅读五关设计与脚本导览](docs/design.md)

## 基本操作

以下操作整理自参赛版《操作手册》。

- **推进剧情**：单击画面或右下角的「继续」。普通书信可以快速读完，关键剧情不能跳过。
- **拼装构件**：按住鼠标左键，将拼图碎片或木构件拖到对应位置后松开。
- **返回地图**：完成一站后自动返回主地图，解锁下一站。点击已通关的城市可以重访。
- **继续进度**：切换场景或完成关卡时自动保存。下次启动时选择「已有进度」。

<details>
<summary>参赛版中的 AI 交互（服务已失效）</summary>

参赛版接入了豆包大语言模型。遇到不认识的构件时，玩家可以点击左上角的黑色小鸟「小墨」，输入「斗拱怎么拼？」等问题。小墨负责随时答疑，扬州关的角色则会根据玩家输入的回答给出反馈。

</details>

## 打开工程

1. 克隆仓库，或在 GitHub 选择 **Code → Download ZIP**，下载后解压。
2. 在 Unity Hub 选择 **打开**，添加包含 `Assets`、`Packages` 和 `ProjectSettings` 的仓库根目录。
3. 使用 [工程指定的 Unity 2022.3.62f3c1](ProjectSettings/ProjectVersion.txt) 打开，等待资源和包导入。
4. 在 Project 面板打开 [`Assets/00_Cover.unity`](Assets/00_Cover.unity)，点击编辑器顶部的 **Play**，从封面进入游戏。

游戏内账号和关卡进度通过 Unity `PlayerPrefs` 保存在本机。公开版的扬州问答使用预设反馈和固定档位奖励，该环节不需要第三方 AI 密钥。

## 工程结构

想看拖拽怎么判定、四字谜题怎么校验，或参赛版 AI 问答在公开版里如何处理？[按关卡阅读实现说明](docs/design.md)，每一站都附有对应的 C# 脚本。

| 位置 | 内容 |
| --- | --- |
| [`Assets/`](Assets) | 游戏场景、C# 脚本和美术、音频等资源。五关位于 `Level1`、`Level2`、`Level3_YangzhouPavilion`、`Level4_Suzhou`、`Level5_Hangzhou`。 |
| [`Packages/manifest.json`](Packages/manifest.json) | Unity 项目依赖。 |
| [`ProjectSettings/EditorBuildSettings.asset`](ProjectSettings/EditorBuildSettings.asset) | 构建场景列表，包含封面、地图、各关和结局。 |

## 项目成员

- [Sakiel2025](https://github.com/Sakiel2025)
- [karen17tkL](https://github.com/karen17tkL)
- [Dominic-060123](https://github.com/Dominic-060123)
