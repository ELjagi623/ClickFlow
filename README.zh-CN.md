<div align="center">

<img src="assets/icon.png" width="96" alt="ClickFlow 图标">

# ClickFlow

**在屏幕上找到图标,按你定的顺序和等待时间依次点击。**

[![最新版本](https://img.shields.io/github/v/release/ELjagi623/ClickFlow?style=flat-square)](https://github.com/ELjagi623/ClickFlow/releases/latest)
[![MIT 许可证](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](LICENSE)
![平台](https://img.shields.io/badge/Windows_10%2F11-已测试-0078d4?style=flat-square)

[官网](https://clickflow.eljagi.com) · [下载](#下载) · [快速开始](#快速开始) · [功能](#功能) · [详细参考](docs/reference.md) · [English](README.md)

<img src="docs/images/screenshot-zh.png" width="760" alt="ClickFlow 主界面(简易模式):步骤列表、目标图像和速度设置">

</div>

ClickFlow 通过**图像匹配**在屏幕上找到图标并点击。你只需要排好步骤(找到这个、点击、等待、找到那个、点击、等待),ClickFlow 会不断重复,直到你让它停止。

它是通用工具,代码里没有任何针对某个网站的逻辑。自带的 `instagram_story_like` 配置(给故事点赞并跳到下一个)只是一份数据:两个步骤,一个爱心和一个"下一个"箭头。

> [!WARNING]
> 自动点赞(或任何自动化操作)可能违反 Instagram 或其他服务的使用条款,并可能导致账号被限制或封禁。请少量使用,设置较长且带随机性的延迟(抖动设置),并设置较小的最大点击次数。使用后果由你自己承担。ClickFlow 是独立项目,与 Instagram、Meta 或任何其他服务没有关联,也未获其认可。

## 下载

在[最新发布页](https://github.com/ELjagi623/ClickFlow/releases/latest)有两种下载,都适用于 Windows 10 / 11(64 位),免安装,不需要 Python:

| 文件 | 适用情况 |
| --- | --- |
| `ClickFlow-<版本号>-windows-folder.zip` | **推荐。** 解压到任意位置,双击里面的 `ClickFlow.exe`(不要把它和旁边的文件分开)。启动大约一两秒。 |
| `ClickFlow.exe` | 想要单个文件。它每次启动都要先自己解压,所以打开会慢几秒。 |

- 首次运行会在 `C:\Users\你的用户名\ClickFlow\` 生成配置和日志。卸载就是删除程序文件夹(或 exe)和这个文件夹。
- exe 没有代码签名,Windows SmartScreen 可能提示"未知发布者",点 **更多信息 > 仍要运行**。
- 部分杀毒软件会误报 PyInstaller 打包的程序。可以核对发布页里各个 `.sha256` 文件的校验值,或者[自己从源码构建](docs/reference.md#build-the-exe-yourself)。

想用源码运行?需要 Python 3.11+。Windows 运行 `run.bat`,macOS / Linux(X11)运行 `./run.sh`,脚本会自动创建虚拟环境并启动程序。

## 快速开始

下面以 Instagram 故事配置为例。每台电脑上的图标外观都不同,所以你需要在自己的屏幕上截取一次。

1. 启动 ClickFlow,会打开 `instagram_story_like` 配置。
2. 打开故事页面,让爱心和"下一个"箭头可见。
3. 选中一个步骤,点 **重新框选**。先拖框圈住图标,紧接着再拖一个**搜索框**,框住图标出现的区域。步骤 1 截取未点赞的(空心)爱心,步骤 2 截取"下一个"箭头。爱心这一步已经打开了「镂空 / 透明图标」,快拍背景再花也能认出来。
4. 点 **Test this step**。它只查找一次,明确告诉你运行时会不会点击以及相似度。如果不会,它会说明原因并提供一键修复。
5. 点 **Dry run**,观察整个流程(只画框,不点击)。
6. 点 **Start**。开始前有 2 秒时间切换到故事窗口。

> [!IMPORTANT]
> 默认配置以最快速度运行,点击上限 500 次且无限循环。正式使用前请先调低 **Speed** 滑块和点击上限。

想安全练习,可以运行 `python -m clickflow.mock_window`,它会显示一个会统计点击次数的模拟故事页面。

## 功能

- **灵活的步骤。** 每个步骤都有自己的模板图、匹配阈值、搜索框、点击偏移、点击类型(左键、右键、双击)、等待、超时,以及找不到时怎么办(跳过、重试、停止或按备用键)。
- **速度条。** 一个滑块控制点击间隔,从无额外延迟到 1.5 秒。勾选 *Advanced* 可手动编辑每步的等待。
- **搜索框与显示器预设。** 搜索框把查找限制在图标出现的区域,无论屏幕多大,单次扫描约 55 毫秒。预设按显示器分辨率保存搜索框,并为每个显示器自动切换。
- **Test this step。** 只查找一次,告诉你运行时会不会点击。失败时诊断原因(图标大小变了、在搜索框外、是镂空图标、阈值太严、屏幕上没有),并可一键修复。
- **透明图标。** 「镂空 / 透明图标」模式只比对图标本身的线条,空心爱心这类透明图标在花哨的背景上也能找到。
- **找不到时的兜底。** 可以选择在上次找到的位置附近再找一次,或者直接点上次的位置。点之前会先检查「看到这张图就跳过」(例如红色的已点赞爱心),避免把已经点过的赞取消掉。详见[详细参考](docs/reference.md#transparent-icons-and-not-found-fallbacks)。
- **安全设计。** 试运行、点击总数上限、随机延迟抖动,以及可选的结束条件图像。
- **实时日志和运行面板。** 运行时显示状态、点击数、循环数、用时和最近一次匹配;打开 *日志* 面板可以看到每一步的相似度、位置和点击坐标。
- **简易 / 高级两种模式**,简洁的浅色主题,界面默认英文,可在顶栏一键切换为中文。

<p align="center">
  <img src="docs/images/screenshot-running.png" width="380" alt="运行中的面板(英文界面)">
  <img src="docs/images/screenshot-advanced.png" width="380" alt="高级模式「Match &amp; area」页(英文界面)">
</p>

## 如何停止

以下任何一种方式都可以随时停止:

| 方式 | 操作 |
| --- | --- |
| 快捷键 | 按 **F8**(可在 *Global settings* 中修改) |
| STOP 按钮 | 点击屏幕顶部中央悬浮的红色按钮 |
| 屏幕角落 | 把鼠标移到屏幕任意一个角 |
| 程序内停止 | 点击 ClickFlow 窗口里的 *Stop* |

## 平台说明

- **Windows** 开箱即用,支持 125% / 150% 显示缩放。除非 ClickFlow 也以管理员身份运行,否则无法向管理员权限的窗口发送输入;锁屏状态下无法截屏。
- **macOS** 需要"屏幕录制"和"辅助功能"权限(停止快捷键可能还需要"输入监控")。ClickFlow 启动时会检查并提示缺少哪项。
- **Linux** 需要 X11 会话。Wayland 会阻止截屏和模拟输入。

> [!NOTE]
> ClickFlow 只在 Windows 11 上测试过,macOS 和 Linux 为尽力支持。

## 文档

- [详细参考](docs/reference.md)(英文):匹配原理、显示器预设、设计决策、架构、测试、已知限制和排错
- [参与贡献](CONTRIBUTING.md):开发环境、运行测试、设计规则
