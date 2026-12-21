<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <img alt="LaserControlAuto" src="docs/zh_cn/develop/maalaser-logo_512.png" width="140" height="140" />
</p>

<h1 align="center">激光控制自动化 · LaserControlAuto</h1>

<p align="center">在激光器控制软件里自动设置参数，等设备稳定后到测量软件读取数值，逐点记进 CSV。</p>

<p align="center">
  <a href="https://github.com/connorjam/LaserControlAuto/releases"><img alt="最新版本" src="https://img.shields.io/github/v/release/connorjam/LaserControlAuto?style=flat-square"></a>
  <a href="https://github.com/connorjam/LaserControlAuto/blob/main/LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/connorjam/LaserControlAuto?style=flat-square"></a>
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?style=flat-square">
  <img alt="MaaFramework v5.15.0" src="https://img.shields.io/badge/MaaFramework-v5.15.0-blue?style=flat-square">
</p>

<p align="center">
  由 <a href="https://github.com/MaaXYZ/MaaFramework">MaaFramework</a> 驱动 ·
  <a href="https://github.com/connorjam/LaserControlAuto/releases">下载最新版本</a> ·
  <a href="https://github.com/connorjam/LaserControlAuto/issues">问题反馈</a>
</p>

---

## 它做什么

循环做下面五件事，直到扫完整个区间：

1. 在 A 软件（激光器控制软件）里找到参数那一行，填入本轮的值，点 `Setting`
2. 等设备稳定（默认 10 秒）
3. 到 B 软件（测量软件）里读取这一项的测量值
4. 把序号、设定值、测量值、时间写进 CSV
5. 换下一个值

扫描范围、步长或点数、等待时间、保存位置都在界面上填，不用改代码。程序用文字识别找界面上的控件，不用提前量坐标，换电脑或调整窗口大小也不受影响。

## 功能亮点

- **整条链路自动跑**：设参 → 等待稳定 → 读数 → 写 CSV → 下一个值，中途不用人盯着。
- **两款 A 软件内置支持**：`Low_Noise_Drive_Debugger_V2.13`（默认）与 `LDPD1.94` 在「A 软件选择（激光器控制软件）」里切换。
- **不量坐标**：按界面文字定位控件，换电脑或调整窗口大小不用改配置。
- **读数更可信**：1 秒多点采样取平均，超差自动重测，连续异常会留痕并发送告警邮件。
- **四种扫描方向**：正向、反向、先正后反、先反后正；后两种自动跑两轮、各出一份 CSV。
- **结果直接可用**：UTF-8 BOM 的 CSV 用 Excel 打开不乱码，还能用「绘制曲线图」任务生成 PNG 曲线图。

## 目录

- [它做什么](#它做什么)
- [功能亮点](#功能亮点)
- [快速开始](#快速开始)
- [任务列表](#任务列表)
- [扫描设置](#扫描设置)
- [结果文件](#结果文件)
- [绘制曲线图](#绘制曲线图)
- [常见问题](#常见问题)
- [换成别的软件](#换成别的软件)
- [开发](#开发)
- [更新记录](#更新记录)
- [鸣谢](#鸣谢)
- [许可证](#许可证)

## 快速开始

需要准备：

- Windows 10/11（64 位）
- [VC++ 运行库](https://aka.ms/vs/17/release/vc_redist.x64.exe)：提示「应用程序无法正常启动」时安装
- [.NET Desktop Runtime](https://dotnet.microsoft.com/download/dotnet)：启动提示缺少 .NET 时安装
- 从 [Releases](https://github.com/connorjam/LaserControlAuto/releases) 下载压缩包，解压后双击 `MFAAvalonia.exe`。包里自带 Python，无需另装

开始前，先把 A、B 两个软件都打开，停在有目标参数的那一页。

操作步骤：

1. 控制器选「桌面端」，资源选「默认」
2. 「A 软件选择（激光器控制软件）」里选择你用的控制软件：`Low_Noise_Drive_Debugger_V2.13`（旧版，默认）或 `LDPD1.94`（新版）。只打开你选的那一个 A 软件，两个窗口同时开会连不上控制器
3. 在「激光参数扫描」的「扫描设置（范围与输出）」里点「展开设置」，填好起始值、结束值、步长或扫描点数
4. 在「扫描设置」下面的「扫描方向」下拉框里选（顶层独立选项，不受「扫描设置」展开/收起影响）
5. 勾选「激光参数扫描」，点开始。想停下就点界面上的停止按钮
6. 结束后会自动打开 `output` 文件夹，本次的 CSV 就在里面

扫描期间程序要自己操作鼠标和键盘，请不要动手。

## 任务列表

| 任务 | 做什么 |
| --- | --- |
| 激光参数扫描 | 主流程：逐点设参数、读数、写 CSV |
| 打开输出文件夹 | 打开 `output` 目录，也可以用来找上一次的结果 |
| 邮件通知 | 给最近一次扫描的结果发一封汇总邮件 |
| 邮件测试 | 立刻发一封测试邮件，检查邮件设置 |
| 绘制曲线图 | 把扫描的 CSV 画成 PNG 曲线图 |

## 扫描设置

### 扫描方向

| 选项 | 怎么扫（以 20 → 30 为例） | 生成的 CSV |
| --- | --- | --- |
| 正向（默认） | 20 → 30 | 1 份，文件名带 `_正向` |
| 反向 | 30 → 20 | 1 份，文件名带 `_反向` |
| 先正后反 | 先 20 → 30，再 30 → 20 | 2 份，`_正向` 和 `_反向` |
| 先反后正 | 先 30 → 20，再 20 → 30 | 2 份，`_反向` 和 `_正向` |

「扫描方向」是「扫描设置」下面的顶层独立选项（不在折叠组里），展开或收起「扫描设置」都不影响它。

「反向」不是把起始值和结束值对调，而是用同一组点倒着扫。选「先正后反」或「先反后正」时，第一段跑完会自动开始第二段，组号重新从 1 开始；两份 CSV 在同一个文件夹里，文件名前半部分相同，只有末尾的 `_正向` / `_反向` 不同，方便对照。

### 步长与点数

「扫描点数」填 0（默认）时按「步长」逐点走。填大于 0 的数时按点数算，步长自动反算，「步长」这一项就不起作用了。比如 20 → 30、扫描点数填 6，就是 20、22、24、26、28、30。

「每轮等待秒数」指在 A 软件设好参数后，等多久再到 B 软件读数，默认 10 秒。按设备的实际稳定时间来填。

### 读数采样与校验

这两项默认都开着，一般不用改。

- **读数采样**：每个点在 1 秒内反复读数，去掉明显读错的，取平均值写进 CSV。仪表读数本来就会抖，取平均能让曲线平稳一些。采样时长可改，填 0 等于只读一次。
- **读数校验**：新读数和上一个有效读数比较，超过阈值就等 3 秒重读同一个点。连续 5 次还是异常会发告警邮件，然后按「异常后继续测试」的设置处理：默认继续扫下一个点，关掉则停止扫描。默认「保留异常读数」会把这组最后读到的值写进 CSV，并标在「备注」列。

绝对偏差阈值 3.0 和相对偏差阈值 1% 满足其中一项就算正常。其他可调项：

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| 读数校验 | 开 | 关掉 = 读到什么记什么 |
| 重测等待秒数 | 3 | 判为异常后等多久再读同一个点 |
| 连续异常次数 | 5 | 连续这么多次就发告警，中间恢复一次就清零 |
| 保留异常读数 | 开 | 异常组写最后读到的数；关掉写空值占位 |
| 异常后继续测试 | 开 | 关掉 = 连续异常时终止整个扫描 |
| 读数异常时发送邮件 | 开 | 告警发到「邮件通知」里配置的邮箱 |

### 邮件通知

邮箱信息只需要在「邮件通知」任务的「邮件设置」里填一次，其他任务都会读这份配置。

- 「邮件通知」任务：扫描结束后发一封汇总邮件
- 「邮件测试」任务：立刻发一封测试邮件，确认设置能不能用
- 读数异常时的告警邮件：在「读数校验」的「读数异常时发送邮件」里开关

「SMTP 密码/授权码」一栏要填邮箱服务商给的授权码，不是邮箱登录密码。QQ 邮箱的服务器是 `smtp.qq.com`，端口 465；其他邮箱的服务器和端口看邮箱的帮助页。默认「通知方式」是 `email`；不想发邮件可以改成 `off`，只写日志。`auto` 则是配了就发，没配只记日志。

这些设置也可以写在本机的 `config/laser_sweep_mail.json` 里（不会进 git）。界面里填了就以界面为准。

## 结果文件

默认存在软件目录的 `output/` 下，一次扫描一个子文件夹：

```text
output/
└── 20261016_110530_output/
    └── 20261016_110530_20_30_11_正向.csv
```

「结果文件夹名」留空时用系统时间命名（如 `20261016_110530_output`）；「结果文件名」留空时用 `时间_起始值_终止值_总点数_方向` 的格式，其中总点数是实际跑的组数。两个名字都可以自己填，支持 `%Y%m%d`、`{date}`、`{time}`、`{datetime}` 时间占位符。想换存放位置，改「输出总目录」（默认 `output`）。

CSV 用 UTF-8 BOM 编码，Excel 双击打开不会乱码：

| 序号 | 设定参数 | B软件测量值 | 时间 | 备注 |
| --- | --- | --- | --- | --- |
| 1 | 20 | -79.72 | 2026-09-22 16:51:25 | |
| 2 | 25 | -79.94 | 2026-09-22 16:51:32 | |
| 3 | 30 | -80.11 | 2026-09-22 16:51:58 | |
| 4 | 35 | -18.14 | 2026-09-22 16:52:20 | 跳变(自 -14.68) |

「备注」为空是正常读数。有内容时，这一行要留意：

| 备注 | 什么意思 |
| --- | --- |
| `跳变(自 -14.68)` | 连续几次重读都一样、和上一个点差得多，按真实跳变记下。只证明读数可重复，不证明一定真实，建议复核 |
| `连续5次异常，保留读数` | 这一组连续异常，保留的是最后读到的值，请当可疑数据看 |
| `读数失败，保留本组上次读数` | 这一次没读到，沿用了本组上一次的数 |
| `读数失败` | 没读到数，写的是空值占位 |

选了两段方向时，每段各一份 CSV，序号各自从 1 开始。

## 绘制曲线图

任务列表里的「绘制曲线图」是独立任务，不影响扫描。默认取最近一轮扫描的 CSV，横轴是「设定参数」，纵轴是「B软件测量值」，图片存在 CSV 旁边，默认叫 `<CSV 文件名>_曲线.png`。

如果这一轮有两份 CSV（先正后反 / 先反后正），会画两张图。想画指定的 CSV，在「绘图设置」的「CSV 文件」里填文件路径（也可以填目录）。「图片文件名」留空就用默认名。画完后默认会打开图片，可在「完成后打开图片」里关掉。

## 常见问题

| 现象 | 怎么处理 |
| --- | --- |
| 提示「应用程序无法正常启动」 | 安装 VC++ 运行库 |
| 任务列表是空的 | `interface.json` 没加载成功，看日志里有没有「文件 interface.json 加载失败」；常见原因是 `welcome` 写成了字符串数组，见[打包文档](docs/zh_cn/develop/packaging.md) |
| 点开始没反应，A 软件没动静 | 确认 A 软件已打开，且「A 软件选择（激光器控制软件）」选对了 |
| 提示找不到窗口 | 窗口标题对不上，见「换成别的软件」 |
| 数值一直读不到 | 确认 B 软件已打开，读数标签的文字是对的 |
| 数值和手抄的略有出入 | 正常，CSV 里是 1 秒内的平均值，不是某一瞬间的值 |
| LDPD1.94 温度小数位一直不变（32.1 后还是 32.1） | 升级到 v1.1.9 或以上；新版用三击全选清空输入框 |
| 没收到邮件 | 看「通知方式」是不是 `off`，确认邮箱、授权码、端口填对；先跑一次「邮件测试」 |
| 扫描中途停了 | 「异常后继续测试」被关掉了，且连续读数异常触发了保护；看日志或告警邮件 |
| 某几行是空的 | 这一组连续多次异常，并且「保留异常读数」关掉了，或一个数都没读到 |
| 某几行有值，备注写着「保留读数」 | 这是异常判废后留下的最后读数，请按可疑数据处理 |
| 选了「反向」还是从小到大 | 热修复包要把 `interface.json`、`resource/pipeline/my_task.json`、`agent/laser_sweep.py` 三个文件都覆盖，少一个都可能还是旧行为 |
| 绘制曲线图提示找不到 CSV | 先跑一次扫描，或在「绘图设置」的「CSV 文件」里填路径 |
| 日志里没有 `[laser_sweep]` 开头的行 | 用的是旧版，换新包 |

日志在通用 UI 的运行日志面板里，`[laser_sweep]` 开头的行就是本工具的输出。

## 换成别的软件

### A 软件（被操作的那个）

「A 软件选择（激光器控制软件）」里已经内置两个版本：`Low_Noise_Drive_Debugger_V2.13`（旧版，默认）和 `LDPD1.94`（新版）。用这两款选一下就行。

用其它 A 软件：改 `assets/interface.json`（打包后在软件目录的 `interface.json`）的 `controller[].win32.window_regex`（窗口标题，写成 `^...$` 的格式），再改 `resource/pipeline/my_task.json` 里 `LaserSweepFindTemperature` 的 `anchor_text`（参数标签文字）。界面有多个同名标签时，用 `near_text` 或 `anchor_index` 指定是哪一个。

### B 软件（读数的那个）

编辑 `resource/pipeline/my_task.json` 里的 `LaserSweepReadValueB`：`window_regex` 填窗口标题，`anchor_text` 填要读的标签（可以写多个）。程序会先找标签右边同一行的数，再找标签正下方的数。

## 开发

打包和发布的完整说明见 [docs/zh_cn/develop/packaging.md](docs/zh_cn/develop/packaging.md)。

```bash
python tools/prepare_embedded_python.py
python tools/install.py v1.2.0 win x86_64
python tools/pack_zip.py
```

打一个 `v*` 标签推上去，GitHub Actions 会自动打包并创建 Release。只改了脚本或配置时，可以用 `python tools/pack_hotfix.py v1.2.0` 打一个小得多的热修复包。

改完代码可以跑自检（不用连软件）：`tools/` 下的 `check_pickers.py`、`check_output.py`、`check_guard.py`、`check_sample.py`、`check_plot.py`。

当前使用的工具链：MaaFramework v5.15.0、MFAAvalonia v2.16.4、Python 3.13.7；便携版 Python 的 `maafw` 也锁定 5.15.0（`tools/prepare_embedded_python.py`）。

### 目录结构

```text
LaserControlAuto/
├── assets/        界面配置、流程配置、OCR 模型和图片
├── agent/         核心逻辑：laser_sweep.py（扫描）、plot_curve.py（绘图）
├── tools/         打包和自检脚本
├── docs/          文档
└── .github/       GitHub Actions
```

## 更新记录

下表仅列主要版本节点，完整记录见 [Releases](https://github.com/connorjam/LaserControlAuto/releases)。

| 版本 | 主要更新 |
| --- | --- |
| v1.2.0 | 锁定 Python `maafw` 5.15.0；修复「扫描方向」在「扫描设置」折叠时退回默认正向、只跑一段的问题：把「扫描方向」移出折叠组，改为「扫描设置」下面的顶层独立选项 |
| v1.1.9 | 修复 LDPD1.94 温度输入框在 0.1 步进时小数位不变；输入框改为三击全选 → Delete → 键入新值 |
| v1.1.5 | 新增「A 软件选择（激光器控制软件）」，支持 `Low_Noise_Drive_Debugger_V2.13` 与 `LDPD1.94`；支持 LDPD1.94 上下排布温控区定位 |
| v1.1.0 | 升级 MaaFramework v5.15.0 / MFAAvalonia v2.16.4；新增扫描方向与两段扫描 |
| v1.0.21 | 新增绘制曲线图任务并设置软件图标 |
| v1.0.17 | 新增读数采样、读数校验与告警邮件 |
| v1.0.8 | 新增按扫描点数扫描、结果目录与文件名自定义 |

## 鸣谢

由 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 驱动，基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 起步。

## 许可证

MIT，见 [LICENSE](./LICENSE)。
