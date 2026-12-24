# CnC_Remastered_Collection

> 本仓库是 [electronicarts/CnC_Remastered_Collection](https://github.com/electronicarts/CnC_Remastered_Collection) 的个人 fork，用于保存与研究《命令与征服：重制版合集》（Command & Conquer Remastered Collection）开放的部分引擎源码。
> **本仓库只包含源代码，不含游戏素材、可执行文件或安装程序，不能单独编译出可玩的游戏。**

## 1. 这是什么

2020 年 6 月，Electronic Arts 随《命令与征服：重制版合集》发售，以 GPLv3 及附加条款开放了 `TiberianDawn.dll` 与 `RedAlert.dll` 的源码（含地图编辑器相关代码），用于支持 Steam 创意工坊与社区 Mod 开发。本 fork 同步自上游 2020-06-01 的最终提交；上游仓库现已归档，不再接受 Issue 与 Pull Request。

- 对应游戏：《泰伯利亚黎明》（Tiberian Dawn，1995）与《红色警戒》（Red Alert，1996）
- 代码年代：1994–1996 年 Westwood Studios 原始 C++ 与 x86 汇编（`.ASM`）
- 主要语言：C++（含少量 x86 汇编、MFC 资源）

## 2. 目录结构

| 路径 | 内容 |
|---|---|
| `CnCRemastered.sln` | Visual Studio 解决方案，仅 `Release\|x86` 配置 |
| `TIBERIANDAWN/` | 《泰伯利亚黎明》DLL 源码及 `TiberianDawn.vcxproj` |
| `REDALERT/` | 《红色警戒》DLL 源码及 `RedAlert.vcxproj` |
| `License.txt` | GPLv3 全文及 EA 依第 7 条附加的条款 |

源代码中可见 `DLLInterface.cpp`（与重制版宿主程序的接口）、`CONQUER.CPP`、`HOUSE.CPP`、`TECHNO.CPP`、`MAPEDIT.CPP` 等原始模块，以及 Westwood 的 `.MIX` 资源读写、IPX/TCP-IP 联机实现。

## 3. 编译条件（仅 Windows / Win32）

依赖（与上游官方说明一致）：

- **Visual Studio 2017**（推荐；更高版本可能因 Windows SDK 头文件结构体打包差异导致编译报错）
- **Windows 8.1 SDK**
- **MFC for Visual Studio C++**

步骤：

1. 用 Visual Studio 打开 `CnCRemastered.sln`。
2. 选择 **Build → Batch Build**，点击 **Select All**，再点击 **Rebuild**。
3. 编译产物位于仓库根目录新建的 `bin` 文件夹，为 `TiberianDawn.dll` 与 `RedAlert.dll`。

## 4. 运行前提（重要）

- 编译出的 DLL **必须依附正版《命令与征服：重制版合集》客户端加载**，用于替换或扩展游戏逻辑与 Mod 功能；无法脱离客户端独立启动。
- 游戏本体需自行购买：[Steam（AppID 1213210）](https://store.steampowered.com/app/1213210/Command__Conquer_Remastered_Collection/) 或 [EA App](https://www.ea.com/games/command-and-conquer/command-and-conquer-remastered/buy/pc)。
- 美术、音乐、过场视频、关卡与地图等资源**不在本仓库内**，EA 亦未将其开源；本仓库不包含也不提供任何游戏资源文件。

### 只想直接玩原版？

- **原版免费官方发布**：EA 已将初代《命令与征服》与《红色警戒》以 freeware 形式发布，可通过 [CnCNet 下载页](https://cncnet.org/download/) 获取社区安装器，完整单机战役与联机均可免费运行（安装器使用原版引擎，并非本仓库的 Remastered DLL）。
- **开源引擎方案**：[OpenRA](https://www.openra.net/) 是用现代技术重写的开源引擎，仍需配合合法取得的原版游戏资源。

## 5. 许可与法律声明

源码依据 **GNU GPL v3** 授权，并附 EA 依 GPL 第 7 条增加的附加条款（详见 `License.txt`），要点包括：

- 不授予 "Command & Conquer" 或任何其他 EA 商标与宣传权；
- 不得以 EA 商标分发修改版，不得宣称与 EA 或其关联方存在隶属、背书或合作关系；
- 分发修改版必须显著标注其为修改版，并保留版权与许可声明；
- 程序按“原样”提供，无任何明示或默示担保。

本仓库仅用于源码保存、学习与合规的 Mod 开发，与 Electronic Arts Inc. 无任何关联。
