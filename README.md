# Blackwell RTX50 Series Heterogeneous P2P-Unlock · RTX50系显卡异构（5070ti+5060）GPU P2P解锁

> Ubuntu 26.10 异构双卡实装、P2P 开通与双卡推理实测记录（2026-12-16/17）。把官方 NVIDIA 内核驱动换成
> [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（clean-room Rust 实现，`nvidia_rs.ko`），
> 点亮两张**异构** Blackwell 卡（GB203 的 RTX 5070 Ti + GB205 的 RTX 5060）做 headless 计算，并打通**跨芯片** PCIe P2P（stock libcuda 按架构拒绝，需打补丁），
> 最后用 basalt 做了单卡 vs 双卡 peer 的推理基准（P2P 真实启用，收益以容量为主）。

## 一键安装脚本 · One-line Install

不想手动一步步折腾的，仓库自带一键脚本 [`scripts/One-line-build-nvdriver-GPU-P2P`](scripts/One-line-build-nvdriver-GPU-P2P)（详细说明见 [`scripts/README.md`](scripts/README.md)）。

**它做什么**——一条命令全自动：

1. **自动检测环境**：7 道闸门（x86_64 / Debian·Ubuntu 系 / NVIDIA 显卡 / 构建工具 / 内核构建树 / gcc 版本匹配 / 磁盘空间），**任一道不过就拒绝运行**并说明差距；
2. **构建驱动**：为**当前运行的内核**编译 [nvdriver](https://github.com/nvdriver/nvdriver) 内核模块 `nvidia_rs.ko`；
3. **可选安装**：调上游 `install.sh` 完成安装（需 root）；
4. **可选 GPU P2P**：菜单选择是否打 GPU P2P 补丁（异构双卡 peer 直连）并验证。

**一键运行**：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/youmeishiStore/blackwell-rtx50-p2p-unlock/main/scripts/One-line-build-nvdriver-GPU-P2P)
```

> 🌐 **网络提示**：一键命令需从 `raw.githubusercontent.com` 拉取脚本，该域名在中国大陆网络下常被重置、难以直连。**为保证稳定安装，建议先开启 VPN / 搭梯子（科学上网）再执行一键脚本。**

跑起来先出检测汇总，再进菜单：**①** 只装驱动 **②** 装驱动 + 打 P2P 补丁并验证 **③** 什么也不做退出。

> ⚠️ **使用前必读**：这**不是**通用驱动安装器——仅适用 **Debian/Ubuntu 系 + x86_64 + nvdriver 硬件表收录的 NVIDIA 卡**，且需**已装 stock NVIDIA 用户态驱动**；**请用未接显示器的 headless 卡**（避免显示器异常）。适用边界（RTX 20–50 系）、支持列表与风险见 [`scripts/README.md`](scripts/README.md)。

> 🔄 **无 DKMS · 升级内核需重跑**：一键安装**不配置 DKMS**，只为**当前运行的内核**编译并安装驱动。**内核升级后 `nvidia_rs.ko` 不会自动重编**——需重启进新内核后**重新跑一遍一键脚本**。

## 硬件

| 设备 | PCI ID | 芯片 | 角色 |
|---|---|---|---|
| RTX 5070 Ti（GALAX，VBIOS 98.03.3B.40.EB，16 GiB） | `10de:2c05` | GB203 | 计算主卡 |
| RTX 5060（GALAX `1b4c:2294`，VBIOS 98.05.5F.00.C7，8 GiB） | `10de:2f06` | GB205 | 计算辅卡（**post-580 overlay 支持**） |
| Intel DG1（独立亮机卡） | `8086:4908` | — | 显示器（i915） |

两卡拓扑为 **PHB**（经 CPU 桥，无 NVLink）；CPU 为 Ryzen 7 5700X（无核显，显示必须靠 DG1）。

**开通 P2P 的硬件条件**（插槽布线是硬前提，软件补丁救不了布线）：

- 主板必须支持 PCIe 拆分，能引出**两个独立、直连 CPU 的 x16 插槽**。本机 5070 Ti / 5060 分别挂在
  CPU 根端口 `00:03.1` / `00:03.2` 下（`nvidia-smi topo -m` 显示 PHB），这是能开通 P2P 的拓扑基础
- **走南桥 / PCH 的插槽开不了 GPU P2P**——芯片组侧是共享上行链路，不是 GPU 间 peer-to-peer 的直连路由；
  卡插在那类槽位上，P2P 建不起来
- 消费级 GeForce 没有 NVLink 兜底，P2P 全靠 PCIe 布线——插卡前先用 `lspci -t` / `nvidia-smi topo -m`
  确认两张卡都挂在 CPU 直连根端口下

## 关键结果

- 两张卡都被 nvdriver 识别并绑定，GSP-RM 正常启动；`nvidia-smi` 用户态（620.85.02）直接可用
- 当前驱动基线（2026-12-17）：最新 master `297b1eeaa` + PR #2055 的 3 个 R620/GB20x 提交 + RTX 5060 post-580 overlay（`e729fdc05`）；DKMS 管理，内核 `7.3.0-15-generic` 上重启后自动加载
- RTX 5060（`10de:2f06`）不在 580.178.04 设备表里 → 按上游 #1764 要求用 post-580 overlay（`POST_580_PRODUCTS` / `POST_580_CHIPS` / `runtime_chip_admitted`）支持。**该缺口由本人上报并修复上游**：issue [#1764](https://github.com/nvdriver/nvdriver/issues/1764) 为本人所提，本人提交的 [PR #1891](https://github.com/nvdriver/nvdriver/pull/1891) 于 2026-12-18 合并进 master 并结案（首版 [PR #1810](https://github.com/nvdriver/nvdriver/pull/1810) 关闭未合并）
- NVENC / NVDEC 在 5060 上正常：15s 1080p H.264 ffmpeg NVDEC 硬解、h264_nvenc 硬编、NVDEC→NVENC 转码均通过；更新后的 `cuda_nvdec_nvenc_bitstream_parity` 为 `passed:true`；basalt qwen4 视频输入也可用（FFmpeg 8 shared libs）
- PCIe P2P 打通：`cuDeviceCanAccessPeer` 0→1、`cuCtxEnablePeerAccess` 217→0、VMM parity / cyclic read stress 全过
- basalt 双卡 peer 实测：解码 conv +38% / struct +87% / prose +40%，prefill 无收益（数据见下节）
- 2026-12-20：Ubuntu 已回滚到官方 620.85.02 驱动（nvdriver 移除）；官方驱动实测见下节

## 官方驱动（stock 620.85.02）实测

2026-12-20 把机器从 nvdriver 回滚回官方驱动后（内核模块：官方 open 620.85.02，DKMS 管理，`7.3.0-15-generic`；用户态：官方 620.85.02 `.run`），按与 nvdriver 相同的口径复测：

- **识别 / 驱动**：`nvidia-smi` 两张卡在列（KMD 620.85.02，CUDA UMD 13.5）；`lspci -k` 两卡 `Kernel driver in use: nvidia`；`nvidia_rs` 已卸载；两卡均 headless（`display_active=Disabled`，显示走 DG1/i915）
- **CUDA**（`nvcc 13.5.79`，`-arch=sm_120`）：两卡 `vecadd PASS`；D2D 拷贝 **5070 Ti 382.5 GB/s / 5060 192.3 GB/s**；H2D ≈10.3 GB/s、D2H ≈5.8 GB/s（pageable 内存测得）；cc 12.0，SM 70 / 30，可见显存 15.53 / 7.59 GiB
- **P2P：官方驱动不支持** —— `nvidia-smi topo -p2p r` 两对全 `NS`；`cudaDeviceCanAccessPeer` 0→1 = 0、1→0 = 0；VMM parity `can_p2p_01/10 = 0`、`cuMemSetAccess` = 101、`cuMemPoolSetAccess` = 217。换补丁版 libcuda（`~/libcuda-p2p` + `LD_LIBRARY_PATH`）结果不变——官方内核/用户态在 GeForce 上直接封了跨芯片 P2P，单靠用户态补丁打不开（要 nvdriver 内核放行）
- **NVENC / NVDEC**（ffmpeg n9.1）：`h264_nvenc` 15 s 1080p30 编码 1.30 s（≈346 fps，12435459 B），`-hwaccel cuda` 解码 0.62 s（≈726 fps），NVDEC→NVENC 转码 1.12 s；`hevc_nvenc` 720p 正常；`h264_cuvid` / `hevc_cuvid` / `av1_cuvid` 解码器齐全
- **PCIe**：最高 Gen4；5070 Ti 最大 x16、5060 最大 x8（空闲 P8 时会降速，实测瞬时 5070 Ti 2×8 / 5060 4×8）；两卡拓扑仍 PHB
- **IOMMU**：内核参数 `iommu=pt`，43 个 iommu group 全部 identity
- 结论：官方驱动下双卡计算、显存带宽、编解码都正常，但 P2P 不可用——这正是换 nvdriver 的动机

## 双卡实测（basalt：单卡 vs 双卡 peer）

被测模型 **Qwen3.8-Flash-Next-Basalt**（IQ3_XXS 量化，87.6 GB，`max-context 524288`=512K，KV nvfp4）。
同参数引擎（kv nvfp4、ple-io direct、mtp drafter、spec 6），`basalt-bench`（build bb70ebecd4，功耗墙 300 W）`-t conv,struct,prose -p 16384 -r 2`：

| 测试项 | 单卡（5070 Ti） | 双卡 peer（+5060） | 变化 |
|---|---:|---:|---:|
| 对话生成速度（tg conv） | 81 ± 1 tok/s | 112 ± 0 tok/s | **+38%** |
| 结构化输出生成速度（tg struct） | 113 ± 6 tok/s | 211 ± 2 tok/s | **+87%** |
| 散文生成速度（tg prose） | 83 ± 2 tok/s | 116 ± 6 tok/s | **+40%** |
| Prefill 速度（pp16384） | 3215 ± 636 | 3235 ± 481 | 0（噪声内） |
| 草稿接受率（draft accept） | 70.6 / 92.6 / 64.3 % | 69.3 / 92.3 / 64.8 % | 不变 |

- 收益来自两件事叠加：**容量**（5060 把 6.6 GiB 专家从主机内存接走，RAM 占比 80%→66%）+ **P2P 直连访问**
  （5070 Ti 读 5060 上的专家时 GPU→GPU 直达、不用先 DMA 到主机内存再转主卡，链路更短延迟更低；
  `peer access: 2 of 2 ordered pairs enabled`）；prefill 无收益（计算密集），收益在解码
- 代价：加载慢 ~9 s（41.1 → 47.2 GiB）
- 注意：bench 时未起 vision sidecar，5060 全量给 peer；实际服务里 vision 占 1.77 GiB，
  真实服务收益会小于上表
- 配置、分层数据与完整注意事项：[docs/03-dual-gpu-test.md](docs/03-dual-gpu-test.md)

## 目录

| 文档 | 内容 |
|---|---|
| [docs/01-install.md](docs/01-install.md) | nvdriver 构建与安装：固件提取、`ga10x_gsp_rm=620`、5060 设备表补丁、持久化、回滚 |
| [docs/02-p2p.md](docs/02-p2p.md) | P2P 开通：排障路径、libcuda 补丁、验证方法与结果 |
| [docs/03-dual-gpu-test.md](docs/03-dual-gpu-test.md) | 双卡推理实测：basalt 单卡 vs 双卡 peer 基准、配置、结论与注意事项 |
| [docs/04-lessons.md](docs/04-lessons.md) | 完整坑集（现象 → 判定 → 修法） |

## 上游参考

- 驱动仓库：[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（MIT，Rust，`nvidia_rs.ko`）
- Blackwell / R620 profile：[PR #2055](https://github.com/nvdriver/nvdriver/pull/2055)（作者 CodingHoo；上游未合并，一键脚本默认带上该 PR 的 3 个提交，master 已合入时自动跳过）
- 5060 设备表缺口与 sanctioned process：[issue #1764](https://github.com/nvdriver/nvdriver/issues/1764)（本人所提，已关闭）
- 5060 post-580 overlay PR：[PR #1891](https://github.com/nvdriver/nvdriver/pull/1891)（本人提交，2026-12-18 已合并进 master；首版 [PR #1810](https://github.com/nvdriver/nvdriver/pull/1810) 关闭未合并）
- P2P 指南：[Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus)
- libcuda P2P 补丁脚本：[aikitoria patch-libcuda-p2p.py](https://github.com/aikitoria/open-gpu-kernel-modules/blob/1650e67d6798b88b5184099716002356ea450c9c/patch-libcuda-p2p.py)（写给 620.85.02）

## Credits & Acknowledgements · 致谢

本文档由 [CodingHoo](https://github.com/youmeishiStore) 独立整理与编写。本记录的完成大量依托以下项目、作者与社区讨论，在此致谢：

- **nvdriver/nvdriver** — © QuixiAI / Eric Hartford（MIT）。本仓库主体的 clean-room Rust NVIDIA 驱动（`nvidia_rs.ko`）；Blackwell / GB20x（R620 620.85.02）支持由本仓库提交的 [PR #2055](https://github.com/nvdriver/nvdriver/pull/2055) 提供，让两张卡得以点亮。
- **aikitoria** — [patch-libcuda-p2p.py](https://github.com/aikitoria/open-gpu-kernel-modules/blob/1650e67d6798b88b5184099716002356ea450c9c/patch-libcuda-p2p.py)，击穿 libcuda「跨架构拒绝」、让 P2P 得以开通的关键补丁（该仓库是 NVIDIA open-gpu-kernel-modules 的 fork，上游 MIT 许可）。
- **Cinderella-Man** — [how-to-enable-p2p-on-nvidia-gpus](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus)（MIT），P2P 开通指南，本仓库排障路线的主要参考。
- **NVIDIA** — 原驱动厂商与 [open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules) 开源项目；620.85.02 `.run` 安装包（GB20x GSP 固件由其提取）。
- **nvdriver 上游社区** — [#25](https://github.com/nvdriver/nvdriver/issues/25) 等 issue 里关于「libcuda 拒绝跨架构 peer access」的排查与讨论，为定位根因指了路。

基准测试用到的工具与模型（非本仓库依赖，仅用于产出数据）：**basalt** 推理服务（v0.8.0）、**Qwen** 系列模型（Qwen4-35B-A3B、Qwen3.8-Flash-Next，阿里巴巴）。

## 免责声明

- 这是**非官方内核驱动的替代方案**，实验性质：当前已用 DKMS 管理（内核升级自动重建/安装，需检查 `dkms status` 与 initramfs）；
  出错时仍没有自动恢复路径（本机无 IPMI/看门狗），需要人工干预。
- 与 NVIDIA 无关联；所有商标属各自所有者。记录仅供学习参考，照做风险自负。