# EGFAnalysisPy

**背景噪声互相关与经验格林函数的面波频散测量 · Python 3.10+ · CPU / NVIDIA GPU**

[下载 v1.0.0 程序包](https://github.com/zhangsuxiang021/EGFAnalysisPy/raw/refs/heads/main/EGFAnalysisPy-1.0.0.zip) · [快速开始](#快速开始) · [接入 NoiseCorrPy](#接入-noisecorrpy) · [自动拾取](#自动拾取) · [交互拾取](#交互拾取) · [GPU 加速](#gpu-加速) · [回归验证](#回归验证) · [报告问题](https://github.com/zhangsuxiang021/EGFAnalysisPy/issues)

EGFAnalysisPy 是姚华建老师开发的 [EGFAnalysisTimeFreq](https://github.com/ShaoboYang-USTC/EGFAnalysisTimeFreq) 的独立 Python 移植。程序读取台站对的双支互相关函数（CF）或经验格林函数（EGF），输出群速度、相速度频散图及频散曲线。支持批量成图、自动拾取、图形界面复核和人工拾取重放。

**可以直接读取 [NoiseCorrPy](https://github.com/zhangsuxiang021/NoiseCorrPy-1.0) 输出的 `Z-Z/ascii/*.dat`，也可以从原程序配套的 `.m` 和 `.fig` 文件中读取默认设置。** 整个计算过程无需 MATLAB。

| 使用场景 | 推荐入口 |
|---|---|
| 首次安装，检查本机计算结果 | `egfanalysis verify --backend cpu --exact` |
| 有互相关文件，想先查看频散图 | `egfanalysis run` 配合 `--mode images` |
| 已有研究区群、相速度参考曲线 | `egfanalysis run` 配合 `--mode auto` |
| 逐对检查波形、修改拾取或调整周期区间 | `egfanalysis gui` |
| 将频散图整理为 DisperPicker 的输入目录 | `egfanalysis export` |

> **验证结果**　肥东示例共 32 对台站。CPU、NVIDIA RTX A6000 与原 MATLAB 归档两两比较，三组均有 **89/89 个输出文件逐字节一致**。验证范围为瑞利波、对称支、时域法、观测群速度变窗和自动拾取。详见[回归验证](#回归验证)。

<details>
<summary><b>English quick start</b> · Surface-wave dispersion measurement from CFs and EGFs</summary>

EGFAnalysisPy measures surface-wave group and phase velocities from two-sided ambient noise cross-correlations or empirical Green's functions. It supports batch imaging, automatic picking and interactive review. The CPU backend works without CUDA or MATLAB. NVIDIA GPU support is optional.

The repository distributes a ZIP archive. Run the following in a fresh directory on Linux with Python 3.10+, Git and unzip.

```bash
git clone https://github.com/zhangsuxiang021/EGFAnalysisPy.git
cd EGFAnalysisPy
unzip -q EGFAnalysisPy-1.0.0.zip
cd EGFAnalysisPy-1.0.0
python3 -m venv .venv
source .venv/bin/activate
python -m pip install dist/egfanalysispy-1.0.0-py3-none-any.whl
egfanalysis doctor
egfanalysis verify --backend cpu --exact
```

Expect `exact_count = 89` and `exact_pass = true` for the bundled Feidong example. To generate images from the included NoiseCorrPy stacks, run the command below.

```bash
egfanalysis run examples/NoiseCorrPy/ascii \
  --config configs/noisecorr.json --kind cf --mode images \
  --backend cpu --output results/example
```

Install Matplotlib for plots or interactive review. For CUDA, install one [compatible CuPy distribution](https://docs.cupy.dev/en/stable/install.html), then run `bash tools/check_backends.sh`. The script explicitly skips GPU validation if the device probe fails. Use a new output directory for every run. The example reference curves and quality thresholds are specific to the demonstration dataset.

</details>

## 快速开始

以下命令适用于 Ubuntu / Linux 的 Bash 终端。需要 Python 3.10 或更高版本。首次安装时需要可用的 Python 软件源或相应的离线依赖包。CPU 计算只依赖 NumPy、SciPy 和 threadpoolctl。

### 1. 获取程序

可直接下载页面顶部的 `EGFAnalysisPy-1.0.0.zip`，也可克隆仓库。

```bash
git clone https://github.com/zhangsuxiang021/EGFAnalysisPy.git
cd EGFAnalysisPy
```

从包含 `EGFAnalysisPy-1.0.0.zip` 的目录执行以下命令。

```bash
unzip -q EGFAnalysisPy-1.0.0.zip
cd EGFAnalysisPy-1.0.0
```

**后续命令均在解压后的程序目录运行。** 在这里应能看到 `dist/`、`configs/`、`examples/` 和 `tools/`。如果使用 GitHub 的 **Code → Download ZIP**，先解压仓库外层压缩包，再解压其中的版本包。

### 2. 安装

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install dist/egfanalysispy-1.0.0-py3-none-any.whl
egfanalysis --version
egfanalysis doctor
```

- 已有独立 Conda 环境时，激活环境后可直接从 `python -m pip install` 开始。使用 NoiseCorrPy 的环境也可安装本程序。
- 需要绘图或 GUI 时，另执行 `python -m pip install "matplotlib>=3.7"`。桌面交互还需要可用的图形后端。
- Ubuntu 系统 Python 缺少相应组件时，可按需安装 `python3-venv`、`unzip` 和 `python3-tk`。
- 修改源码时可在包含 `pyproject.toml` 的目录执行 `python -m pip install -e ".[plot]"`。命令不在 PATH 中时，可用 `python -m egfanalysis` 调用同一入口。

### 3. 验证安装

```bash
egfanalysis verify --backend cpu --exact \
  --output results/cpu --report results/cpu_verify.json
```

程序从肥东原始 CF 和参考曲线重新计算，再与 `examples/Feidong_disp/disp/` 中的归档文件逐一比较。成功时，终端摘要应包含以下字段。

```json
{
  "expected_count": 89,
  "actual_count": 89,
  "missing": [],
  "extra": [],
  "exact_count": 89,
  "numeric_count": 89,
  "exact_pass": true,
  "numeric_pass": true
}
```

省略 `--output` 时，`verify` 在临时目录中计算。重复运行请更换输出目录和报告名，或直接运行 `egfanalysis verify --backend cpu --exact`。请保留原始归档目录不变。

## 接入 NoiseCorrPy

### 用随包数据试算

```bash
egfanalysis run examples/NoiseCorrPy/ascii \
  --stations examples/NoiseCorrPy/OBSsta.txt \
  --config configs/noisecorr.json --kind cf --mode images \
  --backend cpu --output results/noisecorr \
  --report results/noisecorr.json
```

示例包含 G01–G06、G01–G10 和 G06–G10 三对台站的 Z–Z 叠加互相关。预期生成 3 个群速度矩阵和 3 个相速度矩阵，每个矩阵为 **901 行 × 77 列**。安装 Matplotlib 后，在命令中增加 `--plot svg` 即可同时将矢量图保存到输出目录下的 `plots/`。

### 换成自己的互相关结果

将下面的 `CF_DIR` 和 `STA_FILE` 改成实际路径。建议先试算一对，检查时间轴、台站坐标、信噪比和速度范围，再去掉 `--first 1 --last 1` 批量处理。

```bash
CF_DIR="/data/noisecorr_output/Z-Z/ascii"
STA_FILE="/data/project/OBSsta.txt"

egfanalysis run "$CF_DIR" --pattern 'ZZ_*.dat' \
  --stations "$STA_FILE" --config configs/noisecorr.json \
  --kind cf --mode images --window fixed --set snr=5 \
  --first 1 --last 1 --backend auto \
  --output results/pilot --report results/pilot.json
```

`configs/noisecorr.json` 是随包 5 Hz 互相关数据的成图示例。周期范围 2–40 s，速度范围 0.5–5.0 km/s。示例中的 `snr=0` 便于检查输入和成图，以上试算命令用 `--set snr=5` 覆盖它。实际分析应结合互相关有效频带、台间距、仪器响应及目标波长选择参数。

**已有 CF 选 `--kind cf`，已转换为 EGF 的数据选 `--kind egf`。** CF 模式对正、负支分别做 Hilbert 变换并取虚部。将 EGF 再按 CF 读入会重复变换，影响相位。NoiseCorrPy 的逐日 MAT 结构 `CFdata` 需要先整理为下述双支文本格式。

## 输入文件

| 数据 | 文件格式 |
|---|---|
| CF / EGF 波形 | 前两行分别为两台站的 `经度 纬度 [高程]`，高程单位 m。其后每行 `时延(s) 正时延支 负时延支`，时延从 0 开始并等间隔递增 |
| 台站表，可选 | 肥东格式为 `台站名 经度 纬度 [高程]`。NoiseCorr 格式为 `台站名 非数字台网代码 纬度 经度 [高程]`。若台网代码为纯数字，请改用肥东格式 |
| 波形列表 | 每行第一列是一个文件名。相对路径从列表文件所在目录解析。也可直接传入一个 DAT 或波形目录 |
| 群、相速度参考曲线 | 两列为 `周期(s) 速度均值(km/s)`，半宽取 `half_range`。三列时第三列提供逐周期半宽。上下界为均值减、加半宽 |
| 参考群速度窗 | `--ref-window` 指定四列文件，依次为周期、参考值、群速度下限、群速度上限。示例见 `configs/window.txt` |

波形文件头用于计算台间距。指定台站表后，程序按坐标查找台站名称，经度和纬度各自的差值都要小于 0.0001°。请尤其注意两种台站表的经纬度顺序。

目录输入优先查找 `CFs/list.txt` 和 `list.txt`。无列表时按 `--pattern` 匹配、排序。`--first` 和 `--last` 从 1 开始，包含两端。输入文件的基本文件名必须唯一。

## 自动拾取

下面的命令使用肥东原始波形、台站表和两份参考曲线。它与 `verify` 使用同一套示例参数，并将计算与比对分为两步。

```bash
FD=examples/Feidong_disp
egfanalysis run "$FD/CFs/list.txt" \
  --stations "$FD/station.txt" \
  --config configs/feidong.json --mode auto \
  --group-ref "$FD/G_disp_mean_G1.txt" \
  --phase-ref "$FD/C_disp_mean_C1.txt" \
  --backend auto --output results/feidong \
  --report results/feidong.json

egfanalysis compare results/feidong "$FD/disp" \
  --exact --report results/comparison.json
```

`--mode auto` 需要 `--phase-ref`。启用群速度拾取时还需要 `--group-ref`。参考曲线的周期必须严格递增并覆盖分析范围，程序使用 PCHIP 插值到计算周期网格。

**新研究区建议先成图，再建立本区的参考范围。** 可以选取不同距离和方位的高质量路径人工复核，确定群、相速度随周期变化的合理范围。肥东的 0.2–5 s 参考曲线不能覆盖 NoiseCorrPy 示例的 2–40 s 周期带。

## 交互拾取

在有图形桌面的环境下，运行 `egfanalysis gui` 可以选择波形文件或列表。也可直接打开肥东示例的第 2 对台站 FD03–FD05。

```bash
FD=examples/Feidong_disp
egfanalysis gui "$FD/CFs/list.txt" --first 2 \
  --stations "$FD/station.txt" --topo examples/topomap.mat \
  --config configs/feidong.json --mode auto \
  --group-ref "$FD/G_disp_mean_G1.txt" \
  --phase-ref "$FD/C_disp_mean_C1.txt" \
  --backend auto --output results/review
```

界面示例见解压目录下的 `reports/gui_example.png`。如需从空白拾取开始，将 `--mode auto` 换成 `--mode manual`。

1. 检查台站位置、正负时延支、信号窗和信噪比。点击群速度图上的目标脊线，用一个或多个点约束双向追踪。
2. 对 `window=obs`，群速度拾取决定相速度分析窗。修改群速度后需要重新核对相速度。人工模式第一次打开时，须先拾取群速度才显示相速度图。
3. 用 **Apply interval** 设置有效周期区间。按 `u` 撤销，按回车或点 **Save pair** 保存，再用方向键切换。修改参数或切换台站对前请先保存。

<details>
<summary><b>在服务器重放人工拾取</b></summary>

```bash
egfanalysis run examples/Feidong_disp/CFs/FD03_FD05.dat \
  --config configs/feidong.json --mode manual \
  --picks configs/manual_picks.json --backend cpu \
  --output results/replay
```

这个例子使用演示种子。重放自己的记录时，使用相同的 DAT、保存的 `*.settings.json` 和 `manual_picks.json`。命令行 `manual` 模式要求每个输入文件都有对应种子。若只在自动模式下修订部分曲线，保留 `--mode auto` 和原来的参考文件，同时传入 `--picks`。

</details>

## 沿用 MATLAB 设置

```bash
egfanalysis config original/EGFAnalysisTimeFreq.m --report results/guide.json
egfanalysis config configs/feidong.json
```

保留同名 `.m` 和 `.fig` 文件。程序从 GUIDE 控件读取周期、速度、波型、信噪比等设置，再从 `.m` 里提取可识别的速度步长、Kaiser β、渐变段和噪声窗常量。`config` 可将结果保存为 JSON，`run` 和 `gui` 的 `--config` 也接受原版 `.m` 或 `.fig`。

读取过程不执行 MATLAB 代码。运行时临时指定的参数、未保存的鼠标操作及自定义表达式无法从默认控件恢复。`configs/guide_defaults.json` 记录原界面初始值，`configs/feidong.json` 记录肥东归档复现参数。**读取原界面默认值时，输入类型默认为 `egf`。处理 NoiseCorr 互相关时请显式传入 `--kind cf`。**

<details>
<summary><b>主要参数、单位与计算顺序</b></summary>

参数优先级从低到高为程序默认值、`--config` 文件、命令行选项、`--set 键=值`。例如 `--set snr=5 --set wavelength=2 --set beta=8`。用 `egfanalysis run --help` 查看命令行选项。

| 参数 | 含义 |
|---|---|
| `kind` / `branch` | `cf`、`egf`。`symmetric` 合并两支，`positive`、`negative` 分别选择正、负时延支 |
| `wave` / `method` | `rayleigh`、`love`。相速度方法为时域 `time`、频域 `freq`、Aki/SPAC `spac` |
| `mode` / `group` | `images` 仅成图，`auto` 自动拾取，`manual` 人工拾取或重放。`--set group=false` 可关闭群速度分析 |
| `tmin`、`tmax`、`dt` | 起止周期与周期步长，单位 s。波形采样间隔从输入时延列读取 |
| `vmin`、`vmax`、`dv` | 起止速度与步长，单位 km/s。周期与速度的跨度均应为对应步长的整数倍 |
| `window` | 时域 `fixed` 固定窗，`obs` 按拾取的群速度设窗，`ref` 按 `--ref-window` 文件设窗。仅成图时选 `fixed` 或 `ref` |
| `periods`、`minimum` | 观测群速度变窗的周期倍数和最短窗宽（s） |
| `bandwidth`、`beta`、`df` | 时域滤波周期全宽（s，缺省取 `dt`）、Kaiser 窗参数、频域目标频率间隔（Hz） |
| `snr`、`wavelength`、`half_range` | 信噪比阈值、最小台间距与波长之比、两列参考曲线的速度半宽（km/s） |

程序从波形头计算球面距离并计入高差。CF 经 Hilbert 变换后进入信号截窗和多周期分析。群速度图由高斯滤波后的归一化包络映射到速度网格。时域相速度分析使用双向 Kaiser 窗 FIR 滤波及 `D/(t−T/8)` 映射，随后追踪频散脊线、应用质量约束，并对有效的时域或频域相速度进行近场修正。SPAC 分支使用零点约束。

波长约束在近场修正之前检查 `D ≥ wavelength × V × T`。其中 `D` 为台间距，`V` 为候选速度，`T` 为周期。满足信噪比门槛的周期仍可能因参考范围、连续性或波长约束被剔除。

</details>

## GPU 加速

已有可用 CuPy 环境时，先运行 `egfanalysis doctor`。若 `gpus` 列出设备并且 `auto` 为 `gpu`，可直接做 GPU 验证。自检会在可见设备上比较小规模双精度包络和双向滤波结果。

新环境先确认 NVIDIA 驱动可用，再按 [CuPy 安装文档](https://docs.cupy.dev/en/stable/install.html) 选择**一种**与环境匹配的安装方式。

| 环境 | 安装命令 |
|---|---|
| 已有 CUDA 12.x Toolkit | `python -m pip install "cupy-cuda12x>=13"` |
| 已有 CUDA 13.x Toolkit | `python -m pip install "cupy-cuda13x>=14"` |
| 新建环境，有兼容驱动，需要 pip 安装 CUDA 12 组件 | `python -m pip install "cupy-cuda12x[ctk]>=14"` |

同一环境仅安装一个 CuPy 变体。已有项目固定使用 NumPy 1.x 时，请先核对依赖版本，优先沿用通过自检的环境。`nvidia-smi` 显示的 CUDA 版本不能单独证明已安装相应 Toolkit。

```bash
egfanalysis doctor
bash tools/check_backends.sh
```

一键脚本创建带时间戳的 `check_*/` 目录，依次检查 CPU 与原归档、GPU 与原归档、GPU 与 CPU。若没有设备通过自检，脚本会明确提示 `GPU test skipped`。需要强制检查指定 GPU 时使用以下命令。

```bash
egfanalysis verify --backend gpu --devices 0 --exact \
  --output results/gpu --report results/gpu_verify.json
```

| 运行方式 | 追加到 `run` 命令的选项 | 行为 |
|---|---|---|
| 自动选择 | `--backend auto` | 默认使用通过自检的可见 GPU。没有可用设备时在启动阶段选择 CPU |
| CPU | `--backend cpu --workers 4` | 按台站对并行，默认 1 个工作线程 |
| 单张 GPU | `--backend gpu --devices 0` | 仅使用指定设备。设备不可用时会报错 |
| 多张 GPU | `--backend gpu --devices 0,1` | 各卡分别处理不同台站对。`--devices all` 使用全部可用卡 |

GPU 通过 CuPy 承担批量 FFT、高斯滤波与解析包络、双向 FIR 卷积等计算。文件读写、插值和曲线拾取等仍在 CPU 上完成。`--batch-size` 为每批处理的周期数，默认 8。显存不足时可尝试 4、2 或 1。

`--plot png`、`--plot pdf` 或 `--plot svg` 需要单个 CPU 工作线程或单张 GPU。交互界面使用选定的第一张设备。

## 输出文件

输出名保留输入文件名。以 `FD03_FD05.dat` 为例。

| 文件 | 内容 |
|---|---|
| `G.FD03_FD05.dat` | 群速度频散图 |
| `C.FD03_FD05.dat` | 相速度频散图 |
| `GDisp.FD03_FD05.dat` | 群速度曲线 |
| `CDisp.T.FD03_FD05.dat` | 时域相速度曲线。频域和 SPAC 方法分别使用 `CDisp.F.`、`CDisp.A.` 前缀 |

**频散图**是无表头的空格分隔矩阵，行对应递增的速度，列对应递增的周期，按 5 位有效数字写出。肥东示例的速度范围为 0.5–4.0 km/s，步长 0.005 km/s，周期范围为 0.2–5.0 s，步长 0.1 s，对应 701 × 49。短记录可能导致速度下限上调，使用前核对报告中的 `vmin` 和 `shape`。

**频散曲线**的前两行分别是两台站的经度和纬度。其余各行依次是周期（s）、速度（km/s）、占位值和有效标志。以下片段来自随包的时域相速度曲线。

```text
117.772760     31.881843
117.851820     31.781587
0.200    2.340    0.000      1
0.300    2.320    0.000      1
0.400    0.000    0.000      0
```

**仅使用第四列为 1 的测点。** 第四列为 0 时，速度列中的零为无效值。没有有效测点时，程序不写对应的曲线文件。

<details>
<summary><b>用 Python 提取一条曲线上的有效相速度</b></summary>

以下代码读取快速开始生成的 FD03–FD05 曲线。该示例有 22 个有效测点，其中 2.5 s 对应的相速度为 2.993 km/s。

```python
import numpy as np

path = "results/cpu/CDisp.T.FD03_FD05.dat"
data = np.loadtxt(path, skiprows=2, ndmin=2)
period, velocity = data[data[:, 3] == 1, :2].T
print(period.size)
print(velocity[np.isclose(period, 2.5)])
```

</details>

### 导出给 DisperPicker

若已执行快速开始中的 CPU 验证，可以直接导出 50 个矩阵。

```bash
egfanalysis export results/cpu --output results/TestData
```

输出示例为 `group_image/FD03.FD05.dat` 和 `phase_image/FD03.FD05.dat`。`ZZ_G01-G10_2d.dat` 形式的输入也可识别。复杂命名可同时提供 `--stations` 和 `--data-dir`，通过原始波形头匹配站名。

`export` 只复制矩阵并转换文件名。使用 [DisperPicker](https://github.com/ShaoboYang-USTC/DisperPicker) 前，请核对模型要求的网格及矩阵尺寸。面向 [pDSurfTomo](https://github.com/zshang825/pDSurfTomo) 等层析成像程序时，应另行复核曲线并按台站坐标、周期、波型和速度类型整理观测数据。本包不执行层析反演。

## 回归验证

随包的 `check_20261215_131830/` 保存了 Linux 服务器实测结果。环境为 Python 3.10.21、NumPy 1.26.4、SciPy 1.15.2、单张 NVIDIA RTX A6000。CPU 使用 1 个工作线程，两个后端均按每批 8 个周期计算。

| 对照 | 数值一致 | 字节一致 | 报告文件 |
|---|---:|---:|---|
| CPU 与 MATLAB 归档 | 89/89 | 89/89 | `cpu_verify.json` |
| GPU 与 MATLAB 归档 | 89/89 | 89/89 | `gpu_verify.json` |
| GPU 与 CPU | 89/89 | 89/89 | `gpu_cpu.json` |

32 对台站中，25 对通过信噪比筛选。最终写出 25 张群速度图、25 张相速度图、19 条群速度曲线（495 个有效点）和 20 条相速度曲线（513 个有效点）。各组均无缺失或额外结果文件。

- `numeric_pass` 检查文件集合、曲线坐标头、矩阵尺寸、写出的数值及标志。对 ASCII 文件中的数值不使用容差。
- `exact_pass` 比较完整文件字节，包括空格和换行。`verify --exact` 和 `compare --exact` 以此为通过条件。
- 文件写出前，GPU 与 CPU 的群速度图和相速度图最大相对 L₂ 误差分别为 **3.14 × 10⁻¹⁶** 和 **3.43 × 10⁻¹³**。程序同时核对信噪比筛选、原始拾取网格值和有效标志。

<details>
<summary><b>复现参数、验证边界与运行时间</b></summary>

- 配置采用 `configs/feidong.json`。原包 `fd_config.png` 显示 SNR 为 0，未记录滤波器设计对话框的 β。用 SNR 为 0 复算会多出 7 对结果。以归档做参数对照后，统一采用 **SNR = 5、Kaiser β = 8** 可复现这批结果。详见 `reports/controls.json`。这两个值不一定是历史运行的唯一取值。
- `reports/feidong_cpu.json` 和 `reports/feidong_313.json` 为早期 CPU 验证记录。包内安装说明第 9 节反映的是早期测试环境，后续单卡实测请看 `check_20261215_131830/`。
- 比较对象是原程序随附的 MATLAB 输出。归档已按原格式舍入，文件一致不代表各平台的中间浮点量逐位相同。频域、SPAC、Love 波、人工拾取及多卡运行未纳入上述 89 个文件的验收。
- GPU 的 `verify` 会逐对调用 CPU 复算。其 `wall_seconds` 包含交叉检查，不能直接用于计算加速比。测量性能时，使用相同输入和配置分别执行 `run`，不要加 `--check-gpu`，完成后再运行 `compare`。

</details>

## 常见问题

| 现象 | 检查方法 |
|---|---|
| 找不到 `configs/` 或 `examples/` | 切换到解压后的 `EGFAnalysisPy-1.0.0/`。仅安装 wheel 不会将示例和归档复制到工作目录 |
| 有频散图但没有曲线 | 确认 `--mode`。`images` 只成图。自动拾取还要检查参考范围、信噪比、波长和连续性 |
| 某些台站对没有输出 | 查看 JSON 报告的 `records` 中的 `passed_snr`、`high_snr`、`noise_samples` 和 `outputs`。`noise_samples=0` 表示缺少可用的尾部噪声窗，程序会沿用原逻辑放行，建议单独复核 |
| 提示滤波频带无效 | 时域法需满足 `tmin − bandwidth/2 > 2/fs`，其中 `fs` 为波形采样率。还要核对互相关处理时保留的频带 |
| 服务器没有显示器 | 安装 Matplotlib 后，用 `run` 配合 `--plot pdf` 离线成图。人工复核需图形桌面或显示转发 |
| 报告已存在或输出目录有结果 | 为每次运行指定新目录及新报告名。程序会阻止批处理混用已有测量结果 |

<details>
<summary><b>v1.0.0 下载校验</b></summary>

[仓库提交 67a1d2c](https://github.com/zhangsuxiang021/EGFAnalysisPy/commit/67a1d2c36cca2203e00df6c3881027b6a9e04787) 中 `EGFAnalysisPy-1.0.0.zip` 的 SHA-256 如下。仅适用于该版本包，不适用于 GitHub 自动生成的仓库外层 ZIP。

```text
11f7d79a92b9cdbcc5fbd1503ffd7a9960bb6d07e3fd6c1656fb49ac4a192d3e
```

在解压前可运行 `sha256sum EGFAnalysisPy-1.0.0.zip` 核对。该提交中，包内 `SHA256SUMS` 仍保留旧版说明书的摘要，直接运行 `sha256sum -c SHA256SUMS` 会报告包内 `README.md` 不匹配。清单中其余 164 项已核对一致。后来增加的实机报告未列入这份清单。

</details>

提交 [Issue](https://github.com/zhangsuxiang021/EGFAnalysisPy/issues) 时，请提供 `egfanalysis doctor` 输出、运行命令、配置、报错和最小可复现示例。请先去掉敏感路径和未授权公开的观测数据。

## 引用与许可

感谢 Huajian Yao（姚华建）开发 EGFAnalysisTimeFreq，感谢 Hui Huang 对自动拾取算法、Ning Gu 对频散图输出的贡献。`original/` 中保留了 MATLAB 源程序、GUIDE 界面、原版手册和说明。使用相关方法时请引用原始工作，并注明实际使用的 EGFAnalysisPy 版本及计算配置。

- Yao, H., van der Hilst, R. D., & de Hoop, M. V. (2006). [Surface-wave array tomography in SE Tibet from ambient seismic noise and two-station analysis – I. Phase velocity maps](https://doi.org/10.1111/j.1365-246X.2006.03028.x). *Geophysical Journal International*, 166, 732–744.
- 使用 DisperPicker 时请同时引用 Yang, S., et al. (2022). [Automatically Extracting Surface Wave Group and Phase Velocity Dispersion Curves from Dispersion Spectrograms Using a Convolutional Neural Network](https://doi.org/10.1785/0220210280). *Seismological Research Letters*.

本仓库采用 [MIT License](./LICENSE)。随附的原始 MATLAB 软件、文档、示例数据和第三方依赖保留各自的版权声明及适用条款。
