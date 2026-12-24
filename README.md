# CnC_Remastered_Collection

> 本仓库是 [electronicarts/CnC_Remastered_Collection](https://github.com/electronicarts/CnC_Remastered_Collection) 的个人 fork，用于保存与研究《命令与征服：重制版合集》（Command & Conquer Remastered Collection）开放的部分引擎源码。
> **本仓库只包含源代码，不含游戏素材、可执行文件或安装程序，不能单独编译出可玩的游戏。**

## 1. 这是什么

2020 年 6 月，Electronic Arts 随《命令与征服：重制版合集》发售，以 GPLv3 及附加条款开放了 `TiberianDawn.dll` 与 `RedAlert.dll` 的源码（含地图编辑器相关代码），用于支持 Steam 创意工坊与社区 Mod 开发。本 fork 同步自上游 2020-06-01 的最终提交；上游仓库现已归档，不再接受 Issue 与 Pull Request。

- 对应游戏：《泰伯利亚黎明》（Tiberian Dawn，1995）与《红色警戒》（Red Alert，1996）
- 代码年代：1994–1996 年 Westwood Studios 原始 C++ 与 x86 汇编（`.ASM`）
- 主要语言：C++（含少量 x86 汇编、MFC 资源）

## 2. 这个仓库主要能做什么

| 用途 | 说明 |
|---|---|
| 源码存档与研究 | 阅读 1990 年代 Westwood 的原始实现：单位 AI、寻路、雷达、地图编辑器、`.MIX` 资源打包、IPX/TCP-IP 联机协议，文件头部普遍保留函数清单与注释 |
| 编译 DLL 制作 Mod | 编译出游戏逻辑 DLL，配合正版《重制版合集》客户端加载，可修改规则、单位参数、界面，或配合 Steam 创意工坊分发 Mod |
| 学习 Git / GitHub | 适合作为低风险练习对象：克隆、改文档、提交、推送、回滚，不影响线上服务 |

**明确做不到的四件事：**

1. **不能独立启动游戏**：产物只是 DLL，必须依附重制版客户端；美术、音乐、视频、关卡均不在此仓库，EA 亦未开源。
2. **不能当作原创作品展示**：它是对官方仓库的未修改 fork（0 star、0 原创改动），作品集价值有限。
3. **不能向上游贡献代码**：EA 官方仓库已归档，不接受 Issue 与 Pull Request。
4. **不能用 EA 商标发布衍生品**：GPLv3 附加条款禁止使用 "Command & Conquer" 等商标或宣称与 EA 有关联，修改版须显著标注。

## 3. 文件与目录功能说明

### 3.1 根目录逐项

| 文件 / 目录 | 功能 |
|---|---|
| `README.md` | 本说明文档：仓库来源、用途、文件结构、编译与运行条件、授权声明 |
| `License.txt` | GPLv3 全文及 EA 依第 7 条附加的条款（商标限制、免责与赔偿责任等） |
| `CnCRemastered.sln` | Visual Studio 解决方案文件，包含 `TiberianDawn` 与 `RedAlert` 两个工程，仅 `Release\|x86` 配置；用于一次性批量构建 |
| `TIBERIANDAWN/` | 《泰伯利亚黎明》DLL 全部源码与工程文件 |
| `REDALERT/` | 《红色警戒》DLL 全部源码与工程文件 |

### 3.2 两个游戏目录内的核心模块

`TIBERIANDAWN/` 与 `REDALERT/` 各有约 250 个源码文件，命名遵循 Westwood 的模块约定（同名文件在两套代码中往往功能相近，但实现各自独立）。以下按功能分类列出代表性文件：

| 类别 | 代表文件 | 功能 |
|---|---|---|
| 宿主接口 | `DLLInterface.cpp`、`DLLInterface.h`、`DLLInterfaceEditor.cpp` | 实现重制版「Instance Server」所要求的 API：接收加载/启动地图、玩家输入、游戏模拟与渲染状态请求；`Editor` 版本对应编辑器接口 |
| 主循环 | `CONQUER.CPP`、`CONQUER.H`、`STARTUP.CPP`、`INIT.CPP` | `CONQUER.CPP` 含主游戏循环 `Main_Loop` 与地图编辑循环 `Map_Edit_Loop`；`INIT.CPP` 负责全局变量与系统初始化 |
| 阵营与经济 | `HOUSE.CPP`、`HOUSE.H`、`RULES.CPP`、`CREDITS.CPP` | `HouseClass` 处理阵营 AI、生产队列、资金、泰伯利亚/矿石储量、威胁评估与受击通报；`RULES.CPP` 为规则参数 |
| 单位与建筑基类 | `TECHNO.CPP`、`UNIT.CPP`、`BUILDING.CPP`、`INFANTRY.CPP`、`AIRCRAFT.CPP`、`VESSEL.CPP`、`OBJECT.CPP` | `TechnoClass` 是可作战/可移动对象的共同基类（目标指定、开火、维修、被俘获等）；其余文件分别实现车辆、建筑、步兵、飞行器、舰船与通用对象 |
| 战斗与寻路 | `COMBAT.CPP`、`BULLET.CPP`、`FINDPATH.CPP`、`TARGET.CPP`、`WEAPON.CPP`、`WARHEAD.CPP` | 伤害计算、弹道、路径搜索、目标选择、武器与弹头定义 |
| 地图与场景 | `MAP.CPP`、`CELL.CPP`、`TERRAIN.CPP`、`SCENARIO.CPP`、`MAPEDIT.CPP`、`MAPEDDLG.CPP` | 地图格、地形、任务剧本加载；`MAPEDIT.CPP` 与 `MAPEDDLG.CPP` 是地图编辑器主逻辑与对话框 |
| 任务与触发 | `MISSION.CPP`、`TRIGGER.CPP`、`TEAM.CPP`、`TEAMTYPE.CPP`、`TACTION.CPP`、`TEVENT.CPP` | 关卡通关条件、事件触发器、AI 小队与任务动作（其中多个仅存在于 `REDALERT/`） |
| 资源与存档 | `MIXFILE.CPP`、`CCFILE.CPP`、`SAVELOAD.CPP`、`INI.CPP`、`RAWFILE.CPP` | `.MIX` 资源包的索引与读取、文件抽象、存档读写、`.INI` 配置解析 |
| 界面与音频 | `DISPLAY.CPP`、`SIDEBAR.CPP`、`DIALOG.CPP`、`GADGET.CPP`、`AUDIO.CPP`、`THEME.CPP` | 画面绘制、侧边栏、对话框与控件、音效与背景音乐调度 |
| 联机与网络 | `IPX.CPP`、`IPXMGR.CPP`、`TCPIP.CPP`、`NETDLG.CPP`、`CONQUER` 相关连接模块 | IPX 与 TCP/IP 传输、联机大厅与连接管理（重制版以 Steam 联机替代了旧协议，源码保留作历史参考） |
| 工程文件 | `TiberianDawn.vcxproj`、`RedAlert.vcxproj` 及 `.filters` | Visual Studio 工程配置，均为 `DynamicLibrary`，输出目录 `..\bin\Win32\`；默认目标名为 `$(ProjectName)I`（即 `TiberianDawnI.dll` / `RedAlertI.dll`），实际替换重制版 DLL 时需注意文件名差异 |

### 3.3 子目录 `WIN32LIB/` 与 `RESOURCE/`

- **`WIN32LIB/`**：两款游戏共用的底层 Win32 图形/输入/内存库（DirectDraw 封装 `DDRAW.CPP`、图形缓冲 `GBUFFER.CPP`/`BUFFER.CPP`、调色板 `PALETTE.CPP`、字体 `FONT.CPP`、鼠标键盘 `MOUSEWW.CPP`/`KEYBOARD.CPP`、图像格式 `WSA.CPP`/`IFF.CPP`/`WRITEPCX.CPP`、内存管理 `MEM.CPP`/`ALLOC.CPP`、定时器 `TIMER.CPP`，以及 `.ASM` 汇编优化例程）。两目录内容高度相似，各自带少量专属文件（如 `TIBERIANDAWN/WIN32LIB/` 含 `FACINGFF.ASM`、`REMAP.ASM`，`REDALERT/WIN32LIB/` 含 `LCWCOMP.ASM`、`SOS*.H` 音频头文件）。
- **`RESOURCE/`**：仅含 Windows 资源脚本与头文件（`TiberianDawn.rc` / `RedAlert.rc`、`resource.h`），定义版本信息等资源，不含游戏素材。

### 3.4 扩展名与命名规律

| 扩展名 | 含义 |
|---|---|
| `.CPP` / `.H` | C++ 实现与头文件；全大写文件名多为 1990 年代原始文件，大小写混合的 `DLLInterface.cpp`、`MiscAsm.cpp` 等为后期为适配重制版新增/改写 |
| `.ASM` / `.INC` | x86 汇编源码与汇编包含文件，用于性能敏感的图像缩放、调色板映射、 decompression 等 |
| `.vcxproj` / `.vcxproj.filters` | Visual Studio 工程与目录筛选器配置 |
| `.sln` | Visual Studio 解决方案 |
| `.rc` / `.h`（`RESOURCE/`） | Windows 资源脚本与资源 ID 定义 |

> 注：以上为按模块归纳的说明，未逐一罗列全部约 500 个源码文件；每个 `.CPP` 头部通常有 `* Functions:` 清单，可据此查阅具体函数职责。

## 4. 编译条件（仅 Windows / Win32）

依赖（与上游官方说明一致）：

- **Visual Studio 2017**（推荐；更高版本可能因 Windows SDK 头文件结构体打包差异导致编译报错）
- **Windows 8.1 SDK**
- **MFC for Visual Studio C++**

步骤：

1. 用 Visual Studio 打开 `CnCRemastered.sln`。
2. 选择 **Build → Batch Build**，点击 **Select All**，再点击 **Rebuild**。
3. 编译产物位于仓库根目录新建的 `bin` 文件夹（默认 `bin\Win32\`），为动态库文件。

## 5. 运行前提（重要）

- 编译出的 DLL **必须依附正版《命令与征服：重制版合集》客户端加载**，用于替换或扩展游戏逻辑与 Mod 功能；无法脱离客户端独立启动。
- 游戏本体需自行购买：[Steam（AppID 1213210）](https://store.steampowered.com/app/1213210/Command__Conquer_Remastered_Collection/) 或 [EA App](https://www.ea.com/games/command-and-conquer/command-and-conquer-remastered/buy/pc)。
- 美术、音乐、过场视频、关卡与地图等资源**不在本仓库内**，EA 亦未将其开源；本仓库不包含也不提供任何游戏资源文件。

### 只想直接玩原版？

- **原版免费官方发布**：EA 已将初代《命令与征服》与《红色警戒》以 freeware 形式发布，可通过 [CnCNet 下载页](https://cncnet.org/download/) 获取社区安装器，完整单机战役与联机均可免费运行（安装器使用原版引擎，并非本仓库的 Remastered DLL）。
- **开源引擎方案**：[OpenRA](https://www.openra.net/) 是用现代技术重写的开源引擎，仍需配合合法取得的原版游戏资源。

## 6. 许可与法律声明

源码依据 **GNU GPL v3** 授权，并附 EA 依 GPL 第 7 条增加的附加条款（详见 `License.txt`），要点包括：

- 不授予 "Command & Conquer" 或任何其他 EA 商标与宣传权；
- 不得以 EA 商标分发修改版，不得宣称与 EA 或其关联方存在隶属、背书或合作关系；
- 分发修改版必须显著标注其为修改版，并保留版权与许可声明；
- 程序按“原样”提供，无任何明示或默示担保。

本仓库仅用于源码保存、学习与合规的 Mod 开发，与 Electronic Arts Inc. 无任何关联。
