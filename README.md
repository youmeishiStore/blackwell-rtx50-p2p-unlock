# Blackwell RTX50 Series Heterogeneous P2P-Unlock · RTX50系显卡异构（5070ti+5060）GPU P2P解锁

> Ubuntu 26.10 异构双卡（RTX 5070 Ti + RTX 5060）实装记录。nvdriver 时期（2026-12-16～18）：把官方内核驱动换成
> [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（clean-room Rust 实现，`nvidia_rs.ko`），点亮两张**异构** Blackwell 卡做 headless 计算，
> 并打通**跨芯片** PCIe P2P（stock libcuda 按架构拒绝，需打补丁；一键脚本已把全流程自动化）。
> 回滚官方 620.85.02 驱动后（2026-12-20）做了一整套对照，摸清了 P2P 的收益边界——
> basalt/strata 式专家存放基本不受影响（走的是没被封的拷贝路径），张量并行每层同步才真吃 P2P（掉速 30~45%，数据见下）。

## 一键安装脚本 · One-line Install

不想手动一步步折腾的，仓库自带一键脚本 [`scripts/One-line-build-nvdriver-GPU-P2P`](scripts/One-line-build-nvdriver-GPU-P2P)（详细说明见 [`scripts/install-guide.md`](scripts/install-guide.md)）。

**一键运行**（三步）：

```bash
# 1) 下载脚本（被墙时先开 VPN）
curl -fsSL https://raw.githubusercontent.com/youmeishiStore/blackwell-rtx50-p2p-unlock/main/scripts/One-line-build-nvdriver-GPU-P2P -o One-line-build-nvdriver-GPU-P2P
# 2) 检测 + 构建（普通用户）
bash One-line-build-nvdriver-GPU-P2P
# 3) 安装（需要 root；检测/构建有缓存）
sudo bash One-line-build-nvdriver-GPU-P2P
```

> 🌐 **网络提示**：下载需访问 `raw.githubusercontent.com`，被墙时 curl 报 `(35) 连接被对方重置`：先开 VPN 再下载。
> ⚠️ 不能 `sudo bash <(curl …)`（fd 被关）——按上面顺序：先落盘，再 `sudo bash 脚本`。

跑起来先出检测汇总，再进菜单：**①** 只装驱动 **②** 装驱动 + 打 P2P 补丁并验证 **③** 什么也不做退出。

> ⚠️ **使用前必读**：这**不是**通用驱动安装器——仅适用 **Debian/Ubuntu 系 + x86_64 + nvdriver 硬件表收录的 NVIDIA 卡**，且需**已装 stock NVIDIA 用户态驱动**；**请用未接显示器的 headless 卡**（避免显示器异常）。适用边界（RTX 20–50 系）、支持列表与风险见 [`scripts/install-guide.md`](scripts/install-guide.md)。

> 🔄 **无 DKMS · 升级内核需重跑**：一键安装**不配置 DKMS**，只为**当前运行的内核**编译并安装驱动。**内核升级后 `nvidia_rs.ko` 不会自动重编**——需重启进新内核后**重新跑一遍一键脚本**。
>
> **它做什么**——一条命令全自动：
>
> 2. **自动检测环境**：8 道闸门（x86_64 / Debian·Ubuntu 系 / NVIDIA 显卡 / 构建工具 / 内核构建树 / gcc 版本匹配 / 磁盘空间 / raw.githubusercontent.com 可达），**任一道不过就拒绝运行**并说明差距；
> 3. **构建驱动**：为**当前运行的内核**编译 [nvdriver](https://github.com/nvdriver/nvdriver) 内核模块 `nvidia_rs.ko`；
> 4. **可选安装**：调上游 `install.sh` 完成安装（需 root）；
> 5. **可选 GPU P2P**：菜单选择是否打 GPU P2P 补丁（异构双卡 peer 直连）并验证。

> 🖥️ **非 580 驱动的图形显示**：上游 Stage 2（rust 版 `nvidia_rs_modeset`/`nvidia_rs_drm`，不依赖 stock 模块）**仅支持 580**。安装 615/620/621（driver profile）时，脚本会把它们从自动加载列表移除——若本机只有 NVIDIA 显卡，桌面回退到 **simpledrm 软件绘制**（计算/P2P 不受影响）；如机器有核显或其他显卡承担显示，请自行安装并设置其驱动（桌面会用那块卡，而非 simpledrm）。620 硬件加速桌面需上游 Stage 1（详见 [`scripts/install-guide.md`](scripts/install-guide.md)）。

## 硬件

| 设备                                                     | PCI ID      | 芯片    | 角色                            |
| ------------------------------------------------------ | ----------- | ----- | ----------------------------- |
| RTX 5070 Ti（GALAX，VBIOS 98.03.3B.40.EB，16 GiB）         | `10de:2c05` | GB203 | 计算主卡                          |
| RTX 5060（GALAX `1b4c:2294`，VBIOS 98.05.5F.00.C7，8 GiB） | `10de:2f06` | GB205 | 辅卡 + 显示输出（DP-8 / DP-11 / HDMI-A-2 接 3 屏） |

两卡拓扑为 **PHB**（经 CPU 桥，无 NVLink）；CPU 为 Ryzen 7 5700X（无核显）。
~~Intel DG1 亮机卡~~ 已于 2026-12-26 拔除：此前显示走 DG1/i915，现在显示器全接 **5060**，由 nvdriver 的 `nvidia_rs_drm` + `nvidia_rs_modeset` 驱动（2026-12-27 在 7.3.0-23 + master 实测 gnome-shell 正常）；5070 Ti 仍 headless。

**开通 P2P 的硬件条件**（插槽布线是硬前提，软件补丁救不了布线）：

- 主板必须支持 PCIe 拆分，能引出**两个独立、直连 CPU 的 x16 插槽**。本机 5070 Ti / 5060 分别挂在
  CPU 根端口 `00:03.1` / `00:03.2` 下（`nvidia-smi topo -m` 显示 PHB），这是能开通 P2P 的拓扑基础
- **走南桥 / PCH 的插槽开不了 GPU P2P**——芯片组侧是共享上行链路，不是 GPU 间 peer-to-peer 的直连路由；
  卡插在那类槽位上，P2P 建不起来
- 消费级 GeForce 没有 NVLink 兜底，P2P 全靠 PCIe 布线——插卡前先用 `lspci -t` / `nvidia-smi topo -m`
  确认两张卡都挂在 CPU 直连根端口下

## 官方驱动（stock 620.85.02）实测

2026-12-20 回滚官方驱动后复测（官方 open 620.85.02 内核模块 + 官方用户态，两卡 headless，当时显示走 DG1/i915；DG1 于 2026-12-26 拔除）：

- **P2P：官方驱动不支持**——`nvidia-smi topo -p2p r` 两对全 `NS`，`cudaDeviceCanAccessPeer` / `can_device_access_peer` 双向 False；换补丁版 libcuda（`~/libcuda-p2p` + `LD_LIBRARY_PATH`）结果不变——官方内核直接封了跨芯片 P2P，单靠用户态补丁打不开（要 nvdriver 内核放行）
- 其余能力正常：双卡计算（两卡 `vecadd PASS`，D2D 5070 Ti 382.5 GB/s / 5060 192.3 GB/s）、NVENC/NVDEC（h264 编码 ≈346 fps、解码 ≈726 fps）、cuvid 解码器齐全
- **llama.cpp 双卡张量并行（无 P2P）**（`llama.app b13219`，Qwen4-35B-A3B UD-Q4_K_XL GGUF，`-sm tensor -ts 2.3/1`，专家→CPU，`-p 0,128,512,1024 -n 128,256 -r 5`）：无 CUDA peer access 时，TP 每层 all-reduce 只能经**主机内存中转**：

| test   | 无 P2P（官方驱动，tok/s） | 带 P2P（nvdriver + 补丁 libcuda） | 变化     |
| ------ | -----------------:| ----------------------------:| ------:|
| pp128  | 166.7 ± 10.3      | 230.9 ± 9.3                  | +38.5% |
| pp512  | 220.3 ± 9.6       | 311.8 ± 4.9                  | +41.6% |
| pp1024 | 217.6 ± 2.8       | 315.2 ± 6.4                  | +45.5% |
| tg128  | 26.6 ± 0.3        | 34.8 ± 0.1                   | +30.7% |
| tg256  | 27.0 ± 0.5        | 34.8 ± 0.1                   | +28.9% |

- **basalt 双卡 peer（无 P2P）**（basalt-bench，Qwen4-35B-A3B NVFP4，`--gpu 0,1 --gpu-mode peer --kv nvfp4 --ple-io direct --drafter dflash2 -p 16384 -r 1`）：

| test      | 单卡    | 双卡 peer 无 P2P（官方驱动） | peer + P2P（nvdriver） |
| --------- | -----:| -------------------:| --------------------:|
| pp16384   | 12307 | 8795（-29%）          | 9589                 |
| tg conv   | 305   | 345（+13%）           | 361                  |
| tg struct | 720   | 744（+3%）            | 744                  |
| tg prose  | 259   | 258（~0%）            | 271                  |

  另测 Qwen3.8-Flash-Next（IQ3_XXS 87.6G，mtp spec 6，-r 2，同口径）：

| test      | 单卡         | 双卡 peer 无 P2P（官方驱动） | peer + P2P（nvdriver） |
| --------- | ----------:| -------------------:| --------------------:|
| pp16384   | 3289 ± 553 | 3253 ± 491          | 2482 ± 365           |
| tg conv   | 81 ± 0     | 117 ± 2             | 112 ± 2              |
| tg struct | 117 ± 1    | 217 ± 2             | 216 ± 4              |
| tg prose  | 83 ± 2     | 115 ± 2             | 116 ± 1              |

  P2P 无可见收益；**basalt 双卡收益主要来自容量 + 5060 共同计算，Qwen4 默认仍是单卡最优**  

### 原因：官方封的是“能力”，不是“带宽”

- **封掉的**：peer access 整套——`canAccessPeer=0`、`enablePeerAccess` 拒绝、kernel 直接解引用对端显存报 illegal memory access、跨卡 VMM 映射（`cuMemSetAccess`）被拒（官方 GeForce 的 P2P caps 表对 Ampere+ 直接给 0）
- **没封的**：`cudaMemcpyPeer` 拷贝路径——实测 13.5 GB/s（≈ PCIe 4.0 x8 链路满速，数据校验 PASS）；4 KiB 延迟 8.4 µs，还优于主机中转两段的 11.0 µs。**直读与拷贝走同一条 PCIe，带宽上限相同**，差的只是“零拷贝”那一点指令/延迟开销
- GeForce显卡的CudaMemcpyPeer能力并没有被封禁，pcie拆分后，basalt中的5060将专家计算结果通过pcie直连通道交给主卡5070ti，属于最短路径，只有通过PCH/南桥的CUDA之间的copy，因为链路长带宽小，影响副卡将计算结果通过copy的方式交给主卡的速度。basalt/strata这类推理引擎的专家储存机制，并不吃真正的GPU P2P（peer access），所以并无明显影响。副卡主要作为cache为主卡提供专家的计算服务然后再copy给主卡。

两个 CUDA API 摆在一起对比更清楚：

|       | `cudaMemcpyPeer`                   | peer access（`cudaDeviceEnablePeerAccess`）              |
| ----- | ---------------------------------- | ------------------------------------------------------ |
| 做什么   | 显式拷贝，copy engine 一次搬完              | kernel **直接 load/store 对端显存**（零拷贝，还可跨卡原子 / VMM 映射）     |
| 本机实测  | **13.5 GB/s**（官方驱动不 enable 也能跑）    | 官方 GeForce 封死；要 nvdriver + 补丁 libcuda                  |
| 适合的负载 | 大块、稀疏、异步（basalt 拉专家 blob、副卡交回计算结果） | 小消息、低延迟、每层都来（TP all-reduce）                            |
| 实测增量  | —（基准路径）                            | llama.cpp TP **+30~45%**；basalt peer 0~9%（qwen3.8 ≈ 0） |

一句话：**适合张量并行（vLLM/SGLang/llama.cpp TP）的场景：多显卡、多用户、多并发请求，模型全在显卡里（不卸载到内存，或只少量卸载）——这种场景 P2P 必有用，且卡越多越值**；basalt/strata 反过来，是大模型往内存/显卡分着放、卸载到内存的玩法，多卡的价值在显存容量与共同计算（qwen3.8 双卡 decode +40~85%），不依赖 peer access。

### 张量并行（TP）在什么状态下有收益

五个条件，缺一个大概率白干：

1. **容量是前提**：模型/KV 单卡装不下（或装下后 KV/激活没余量），TP 是硬需求；装得下时 TP 只是可选项，不是默认加速钮
2. **通信通路要通**：得有 peer access——NCCL 探到 `canAccessPeer=0` 就不走 P2P transport，退回主机中转（本机实测为此付 30~45%）；互联质量 NVLink > 同 PCIe switch > PHB；卡越多每步通信轮次越多，这条越致命
3. **算力要配平**：TP 每层 all-reduce 是屏障，最慢卡定节奏；`-ts` 按算力（不是显存）配；异构卡失配必亏——本机 5070 Ti vs 5060 算力差 ≈2.3×，无 P2P 的 TP 全面慢于单卡
4. **并发要够**：多用户、多并发请求、长上下文才有肉——这些负载下每张卡都被填满，同步开销才藏得住；单用户 decode 最弱（本机 TP+P2P 的 tg 只追平单卡）
5. **框架/算子要支持**：真 TP = vLLM `--tp` / SGLang / TensorRT-LLM（NCCL）；llama.cpp `-sm tensor` 是实验性（要 `-fa on`、KV 非量化、dense 架构）；basalt 不支持 TP（`tensor` 是保留模式）

本机（异构 5070 Ti+5060、PHB）实测阶梯：

| 状态                        | pp512 / tg128（tok/s）       |
| ------------------------- | -------------------------- |
| 单卡默认（专家 CPU）              | 433 / 34                   |
| TP，无 P2P                  | 220 / 27（全面亏）              |
| TP + P2P                  | 312 / 35（tg 追平，pp 仍 -28%）  |
| TP + P2P + 34 层专家上卡（显存填满） | **1576 / 79**（3.6× / 2.3×） |

——所以这台机器上 TP 的真实收益来自**显存容量把专家装进卡**，P2P 只是保证同步不拖后腿。异构多卡想靠“算力相加”吃到红利，标准 TP 不是唯一路，更现实的是这两条：

1. **合理分配专家层（layer）到不同显卡的显存**：按各卡算力和显存把专家层摊匀，让每张卡每层的工作量尽量接近（本机“34 层专家上卡 + `-ts 2.3/1`”就是这个形态）——摊平了，每层同步屏障才不会变成等慢卡；
2. **basalt/strata 式专家存放**：一张主卡 + 不限张数副卡，副卡各拿一批专家**就地计算**，把计算结果（不是专家权重）拷回主卡、由主卡聚合后生成 token。这条路不需要逐层 all-reduce，对卡数和卡代际差异都不敏感，理论上副卡可以一直加：传输用 `cudaMemcpyPeer` 就能跑（官方驱动封了 peer access 也没封它）；更进一步是 **peer access（直接访问显存，而不是 CUDA 拷贝）**——让不同代际的显卡互相直读直写对端显存，省掉拷贝那一跳，延迟更低，这才是 nvdriver 解锁真正打开的上限。

### 多人同时用时，两种多卡方案怎么选

**“副卡帮忙算专家”这种方案（basalt/strata 这类，就是上面第 2 条路）**：一个人用很强，多人同时用就吃力。原因很朴素——它一次基本只伺候一个请求，后面的人排队；就算同时伺候几个，副卡算完要“把结果递回主卡”，用的人越多递的东西越多，卡之间的通道先堵死。别人测过：人越多，人均速度掉得越狠，总量还会封顶（CPU 专家端吞吐从 batch 30 的 35% 理论值掉到 batch 600 的 11%，llama.cpp 系并发 64 时总量 plateau 在 ~100 tok/s）。

**vLLM/SGLang 这类方案**：人多也稳。它们的绝活是把大家的请求打包成一批一起算、显存也用得更聪明——同一张卡，64 个人同时用，llama.cpp 那边总共 ~100 tok/s，vLLM 能到 ~700。而且要注意：**“打包一起算”这种方式一旦上多卡，反而更依赖“显卡直读显存”（access peer）这种调用**——批次越大，每层要同步给别的卡的数据越大，直读不到就得绕道内存中转，人越多、卡越多，这一环掉速越狠。

**一句话**：多人同时用、要上生产，选 vLLM/SGLang；nvdriver 解锁的显卡直读，帮它们的是多卡之间传数据那一环——卡越多、并发越大，这一环越重要。（参考：KTransformers SOSP'25；vLLM custom all-reduce 对 P2P 的硬性依赖；NCCL 无 P2P 退回主机中转）

## 目录

| 文档                                               | 内容                                                 |
| ------------------------------------------------ | -------------------------------------------------- |
| [scripts/install-guide.md](scripts/install-guide.md)           | nvdriver 一键安装脚本：适用边界、8 道闸门、支持硬件、风险（手动构建过程见 git 历史） |
| [docs/p2p-key-points.md](docs/p2p-key-points.md) | P2P 要点：硬件前提、官方驱动封什么/不封什么、libcuda 补丁与接入、验证、收益在哪     |

## 上游参考

- 驱动仓库：[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（MIT，Rust，`nvidia_rs.ko`）
- Blackwell / R620 profile：[PR #2055](https://github.com/nvdriver/nvdriver/pull/2055)（作者 CodingHoo；PR 目前仍 open，但 master 已以重构形式原生支持 GB20x on GMCAPI —— 一键脚本会自动检测，仅在没有该支持的旧基线上 cherry-pick 其 3 个提交）
- 5060 设备表缺口与 sanctioned process：[issue #1764](https://github.com/nvdriver/nvdriver/issues/1764)（本人所提，已关闭）
- 5060 post-580 overlay PR：[PR #1891](https://github.com/nvdriver/nvdriver/pull/1891)（本人提交，2026-12-18 已合并进 master）
- P2P 指南：[Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus)
- libcuda P2P 补丁脚本：[aikitoria patch-libcuda-p2p.py](https://github.com/aikitoria/open-gpu-kernel-modules/blob/1650e67d6798b88b5184099716002356ea450c9c/patch-libcuda-p2p.py)（写给 620.85.02）

## Credits & Acknowledgements · 致谢

本文档由 [CodingHoo](https://github.com/youmeishiStore) 独立整理与编写。本记录的完成大量依托以下项目、作者与社区讨论，在此致谢：

- **nvdriver/nvdriver** — © QuixiAI / Eric Hartford（MIT）。本仓库主体的 clean-room Rust NVIDIA 驱动（`nvidia_rs.ko`）；Blackwell / GB20x（R620 620.85.02）支持源自本仓库提交的 [PR #2055](https://github.com/nvdriver/nvdriver/pull/2055)，让两张卡得以点亮（PR 仍 open；master 现已原生支持该支持）。
- **aikitoria** — [patch-libcuda-p2p.py](https://github.com/aikitoria/open-gpu-kernel-modules/blob/1650e67d6798b88b5184099716002356ea450c9c/patch-libcuda-p2p.py)，击穿 libcuda「跨架构拒绝」、让 P2P 得以开通的关键补丁（该仓库是 NVIDIA open-gpu-kernel-modules 的 fork，上游 MIT 许可）。
- **Cinderella-Man** — [how-to-enable-p2p-on-nvidia-gpus](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus)（MIT），P2P 开通指南，本仓库排障路线的主要参考。
- **NVIDIA** — 原驱动厂商与 [open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules) 开源项目；620.85.02 `.run` 安装包（GB20x GSP 固件由其提取）。
- **nvdriver 上游社区** — [#25](https://github.com/nvdriver/nvdriver/issues/25) 等 issue 里关于「libcuda 拒绝跨架构 peer access」的排查与讨论，为定位根因指了路。

基准测试用到的工具与模型（非本仓库依赖，仅用于产出数据）：**basalt** 推理服务（v0.8.0）、**Qwen** 系列模型（Qwen4-35B-A3B、Qwen3.8-Flash-Next，）。

## 免责声明

- 这是**非官方内核驱动的替代方案**
- 与 NVIDIA 无关联；所有商标属各自所有者。记录仅供学习参考，照做风险自负。
