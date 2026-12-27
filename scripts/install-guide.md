# One-line-build-nvdriver-GPU-P2P

在 **Debian/Ubuntu 系**系统上，为**当前正在运行的内核**构建并安装
[nvdriver](https://github.com/nvdriver/nvdriver)（clean-room Rust 实现的 NVIDIA 内核驱动）内核模块，
并可选打上 **GPU P2P（点对点直访）补丁**的脚本。

> **这不是通用 NVIDIA 驱动安装器。** 它是 nvdriver 的专用构建脚本，前提条件很硬
> （见下方「这是什么 / 不是什么」与「系统要求」）。请先确认再运行。

**适用边界**：**RTX 20–50 系显卡**的 GPU P2P 与部分性能解锁（异构双卡 peer 直连等）。P2P 目前只在 **RTX 50 / Blackwell 异构双卡**实测通过，理论上支持下述列表全部显卡，但是没有实际测试，其余代际不保证，欢迎勇敢测试——详见「支持的硬件」。

## ⚠️ 先看这个：这是什么 / 不是什么

| | |
|---|---|
| ✅ **是** | **nvdriver**（clean-room Rust 内核驱动，`nvidia_rs.ko`）的构建+安装脚本。替换**内核驱动**，**用户态不动**（libcuda / nvidia-smi / NVML 仍用 stock 驱动）|
| ❌ **不是** | **通用** NVIDIA 驱动安装器；**不是**任意显卡 / 任意系统都能用的工具 |
| 🖥️ **适用卡** | **仅限 headless（计算）卡**——别用在接显示器的显卡上，见下 |
| 👤 **适合谁** | **已知道 nvdriver 是什么、为何要用它**的人。只想"给显卡装个驱动"请另寻工具 |

> **⚠️ 显示器风险（重要）：不要在接了显示器（正在输出画面）的显卡上跑本脚本。**
> 脚本会**替换内核驱动**；若目标卡正负责显示输出，装后可能**显示异常 / 黑屏 / 无信号**。
> 请用**未接显示器的 headless 卡**做计算，显示输出交给别的卡或核显
> （本仓库早期实测如此：显示由 Intel DG1 亮机卡承担；DG1 已于 2026-12-26 拔除，现三台显示器接 5060，
> 2026-12-27 在 7.3.0-23 + nvdriver master 下 `nvidia_rs_drm`/`nvidia_rs_modeset` 驱动 + gnome-shell 实测正常——
> 但显示仍属实验路径，能避则避）。

## 这是什么

把官方 NVIDIA **内核驱动**换成 nvdriver（`nvidia_rs.ko`），**用户态不动**
（libcuda / nvidia-smi / NVML 仍用 stock 驱动）。脚本按顺序做四件事：

1. **检测**当前机器环境（8 道闸门，任一道不过就拒绝运行并说明差距）；
2. 为**当前运行内核**（`uname -r`）**构建** `nvidia_rs.ko`；
3. **可选**：调上游 `install.sh` 安装（需 root）；
4. **可选**：打 GPU P2P 补丁（aikitoria `patch-libcuda-p2p`）。

适合 Blackwell（RTX 50 系）异构双卡 P2P 等场景。完整实装记录、P2P 原理与双卡基准见仓库
[README](../README.md) 与 `docs/`。

## 快速开始

**先确认满足下方「系统要求」全部条件，再运行：**

```bash
# 1) 下载脚本（被墙时先开 VPN）
curl -fsSL https://raw.githubusercontent.com/youmeishiStore/blackwell-rtx50-p2p-unlock/main/scripts/One-line-build-nvdriver-GPU-P2P -o One-line-build-nvdriver-GPU-P2P

# 2) 检测 + 构建（普通用户；到菜单选 1/2 会提示需要 root）
bash One-line-build-nvdriver-GPU-P2P

# 3) root 安装（检测/构建有缓存，很快）
sudo bash One-line-build-nvdriver-GPU-P2P
```

> 🌐 `raw.githubusercontent.com` 被墙时 curl 报 `(35) 连接被对方重置`：先开 VPN 再下载。
> ⚠️ `sudo bash <(curl …)` 不行（fd 被关）；按上面的顺序：先落盘，再 `sudo bash 脚本`。

东西都落在**脚本所在目录（或你运行命令的当前目录）的 `build/`** 下（源码 / 产物 / 日志）；
rustup 装到 `~/.cargo`（用户态免 root），P2P 打补丁后的 libcuda 副本放 `~/libcuda-p2p`（**不动系统原库**；注意是**跑脚本那个用户**的 home——用 `sudo bash` 直接跑时为 `/root/libcuda-p2p`，普通用户接入时 `LD_LIBRARY_PATH` 要指到对应目录）。

## 系统要求（硬闸门）

构建前脚本会过 8 道环境闸门，**任一道不过就拒绝运行**并打印差距——这是**保护**（不会在不满足的机器上硬装）：

| # | 闸门 | 要求 |
|---|---|---|
| 1 | 架构 | `x86_64` |
| 2 | 发行版 | Debian / Ubuntu 系（其他系直接拒绝）|
| 3 | 显卡 | 有 NVIDIA 卡（sysfs / nvidia-smi 能枚举到；无卡拒绝运行）|
| 4 | 工具 | `git` / GNU `make` / `gcc` / `rustup` / `python3` / `zstdcat` / `modinfo`（缺了自动装）|
| 5 | 内核构建树 | `/lib/modules/$(uname -r)/build`（本机没有则免 root 下载 .deb 解包兜底）|
| 6 | gcc 匹配 | 系统 gcc 主版本必须等于当前内核 `.config` 记录的编译器，不一致退出不编 |
| 7 | 磁盘 | 工作目录余量 ≥ 10G |
| 8 | 网络 | `raw.githubusercontent.com` 可达（P2P 补丁脚本源；不通拒绝安装）|

另需：

- **事先装好 stock NVIDIA 用户态驱动**（libcuda / nvidia-smi / NVML），主版本须 ∈ `{580, 615, 620, 621}`——nvdriver 只替代内核驱动，用户态仍用 stock。
- 显卡**芯片**须在 nvdriver 源码硬件表内（见下节）。

## 支持的硬件

**适用边界**：面向 **RTX 20–50 系**显卡的 GPU P2P 与部分性能解锁。

**支持的显卡列表**（桌面 GeForce RTX，以 nvdriver 硬件表为准）：

| 系列 | 架构 | 主要型号 |
|---|---|---|
| RTX 20 | Turing | 2050 / 2060 / 2060 SUPER / 2070 / 2070 SUPER / 2080 / 2080 SUPER / 2080 Ti |
| RTX 30 | Ampere | 3050 / 3060 / 3060 Ti / 3070 / 3070 Ti / 3080 / 3080 Ti / 3090 / 3090 Ti |
| RTX 40 | Ada | 4060 / 4060 Ti / 4070 / 4070 SUPER / 4070 Ti / 4070 Ti SUPER / 4080 / 4080 SUPER / 4090 / 4090 D |
| RTX 50 | Blackwell | 5050 / 5060 / 5060 Ti / 5070 / 5070 Ti / 5080 / 5090 / 5090 D / 5090 D v2 |

> 表里还含 Max-Q / OEM / 笔记本 GPU，及更老 GeForce、Quadro / RTX PRO、数据中心卡（A100 / H100 / GB200 等）变体；上表列消费级桌面主流型号。

**如实说（防误导）：**

- **P2P 只在 RTX 50 / Blackwell 异构双卡实测过**（如 5070 Ti + 5060）。**理论上支持上表全部显卡，但 20/30/40 系及跨代组合没有实际测试**——能否 P2P 还取决于芯片能力与 PCIe 拓扑，**欢迎勇敢测试**、欢迎回报结果。
- **判定口径**：脚本拿显卡 PCI 设备 ID 去 nvdriver 源码硬件表查（grep 整棵 `src/`），表里没有 → 拒绝编译。个别卡（如 RTX 5060 0x2f06）历史上需要 post-580 overlay；PR #1891 已于 2026-12-18 合入 master，2026-12-27 实测 master 无需额外补丁。**“不在具名产品表” ≠ “不支持”**。
- **P2P 硬件前提**：两卡挂 CPU 直连 PCIe 插槽 + 非 translating IOMMU（`iommu=pt`）；走南桥/PCH 开不了。
- **想确认你的卡**：跑 `--check-only` 看汇总，或拿 PCI ID 对照 nvdriver 源码硬件表。

## 使用

跑起来先展示检测汇总，然后进安装菜单（**需 TTY + root**）：

```
1) 只安装驱动（无 GPU P2P）
2) 安装驱动 + 打 GPU P2P 补丁
3) 什么也不做，退出
```

安装调上游 `install.sh`（`AUTOLOAD=1` + 动态 `MODPROBE_ARGS`）；用户态版本按 libcuda SONAME 动态检测。

### 命令行选项

```
-r REF       nvdriver ref：分支/标签/sha（默认 master）
-w WORKDIR   工作目录（默认 <脚本目录>/build，内含 src/ out/）
-s SRC_DIR   用已有源码克隆（默认 <workdir>/src/nvdriver，缺则克隆）
-p PATCH     应用额外 git 补丁（绝对路径；仅 #1891 合并前的基线需要，默认不带）
--no-gb20x   不打 GB20x GSP 补丁（PR #2055 的 3 个提交；master 已原生支持时自动跳过）（RTX 50 系等 GB20x 卡别关：关了 GSP-RM 起不来）
--no-uvm     不构建 nvidia_rs_uvm_bridge（仅 --build-only 模式相关）
--skip-prep  跳过源码准备（手动解完 cherry-pick 冲突后续跑用）
--check-only 只跑检测，展示汇总后退出（不构建不安装）
--build-only 只构建 .ko 产物后退出（跳过安装菜单）
-h           帮助
```

## 产物

`<workdir>/out/<内核>-<ref>/` 下：

- `nvidia_rs*.ko`（`.zst` 已解压）
- `build-info.txt`（模块信息、vermagic 校验）
- `sha256sums.txt`
- 构建日志

## 风险与免责

- **内核驱动替换**：脚本会改动系统内核驱动（经上游 `install.sh`），操作不当可能导致**图形驱动异常、黑屏、进不去图形界面**。**自行斟酌；建议先在能容忍失败的机器上试。**
- **显示器风险**：**别在接显示器的卡上跑**（见顶部「这是什么 / 不是什么」），显示输出请交给别的卡。
- **Secure Boot**：SB 开启时 `install.sh` 尝试 MOK 签名（无已注册密钥会中止）。最简是固件里关 SB；或保持 SB 并注册 MOK 密钥（脚本会提示）。
- **GB20x（RTX 50 系）固件**：620 线需 GB20x GSP boot 固件在位，缺则给提取指引后中止。
- **P2P 属实验性**：P2P 补丁（模式 2）是异构双卡 peer 直访的实验性补丁，拓扑/配置不满足时可能不通或不稳，**最终以 `cuDeviceCanAccessPeer` 实测为准**。
- **网络**：克隆源码需 GitHub 连通；cargo 依赖需 crates.io 可达；`.venv` 装依赖需 PyPI/镜像可达。
- **无担保**：本脚本按"原样"提供，不作任何担保，详见 [LICENSE](../LICENSE)。

## 注意事项 / 已知边界

- **只为当前运行内核构建**：换内核 = 重启到新内核后再跑一遍。
- **root 边界**：检测/构建阶段尽量用户态（系统组件真缺才 root 装一次，打印精确命令）；安装阶段（菜单模式 1/2）需 root——`install.sh` 做系统修改。
- **cherry-pick 冲突会中止**：到源码目录解决后 `git cherry-pick --continue`，再 `--skip-prep` 重跑。
- **driver profile（615/620/621）下的桌面**：Stage 2（rust 版 `nvidia_rs_modeset`/`nvidia_rs_drm`）上游只支持 580。脚本在非 580 下会把它们从 `/etc/modules-load.d/nvdriver.conf` 自动加载列表移除（否则 `nvidia_rs_drm` 顶替 simpledrm、GNOME 在 `libnvidia-eglcore` 崩溃循环），桌面退回 simpledrm（软件绘制），计算/P2P 不受影响。如机器有核显或其他显卡承担显示，请自行安装并设置其驱动（桌面会用那块卡，而非 simpledrm）。要硬件加速桌面需上游 Stage 1（`make modeset-bridge NV_RS_MODESET_RELEASE=<release>` + stock nvidia-modeset/drm；620.85.02 还需上游 PR #3244/#3245）。
- **不支持 clang 构建的内核**。
- **P2P 需 CPU 直连 PCIe 插槽**：插槽布线是硬前提，软件补丁救不了布线（走南桥/PCH 的槽开不了 GPU P2P）。

## 致谢 / 署名

- **作者**：CodingHoo
- 驱动：[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（MIT，clean-room Rust 实现，© QuixiAI / Eric Hartford）。
- P2P 补丁：[aikitoria/open-gpu-kernel-modules](https://github.com/aikitoria/open-gpu-kernel-modules) 的 `patch-libcuda-p2p.py`。
- GB20x 支持：[PR #2055](https://github.com/nvdriver/nvdriver/pull/2055)（作者 CodingHoo；PR 仍 open，master 已原生支持 GB20x on GMCAPI，脚本自动检测，仅旧基线才 cherry-pick 其 3 个提交）。
- 本脚本：作者 CodingHoo，© youmeishiStore（MIT）。

## 许可

MIT——见仓库 [LICENSE](../LICENSE)。
