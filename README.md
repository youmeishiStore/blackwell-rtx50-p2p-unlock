# Blackwell RTX50 Series Heterogeneous P2P-Unlock · RTX50系显卡异构（5070ti+5060）GPU P2P解锁

> Ubuntu 26.10 异构双卡实装、P2P 开通与双卡推理实测记录（2026-12-16）。把官方 NVIDIA 内核驱动换成
> [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（clean-room Rust 实现，`nvidia_rs.ko`），
> 点亮两张**异构** Blackwell 卡（GB203 的 RTX 5070 Ti + GB205 的 RTX 5060）做 headless 计算，并打通**跨芯片** PCIe P2P（stock libcuda 按架构拒绝，需打补丁），
> 最后用 basalt 做了单卡 vs 双卡 peer 的推理基准（P2P 真实启用，收益以容量为主）。

## 硬件

| 设备 | PCI ID | 芯片 | 角色 |
|---|---|---|---|
| RTX 5070 Ti（GALAX，VBIOS 98.03.3B.40.EB，16 GiB） | `10de:2c05` | GB203 | 计算主卡 |
| RTX 5060（GALAX `1b4c:2294`，VBIOS 98.05.5F.00.C7，8 GiB） | `10de:2f06` | GB205 | 计算辅卡（**需本地补设备表**） |
| Intel DG1（独立亮机卡） | `8086:4908` | — | 显示器（i915） |

两卡拓扑为 **PHB**（经 CPU 桥，无 NVLink）；CPU 为 Ryzen 7 5700X（无核显，显示必须靠 DG1）。

## 关键结果

- 两张卡都被 nvdriver 识别并绑定，GSP-RM 正常启动；`nvidia-smi` 用户态（620.85.02）直接可用
- RTX 5060（`10de:2f06`）不在上游设备表里 → 本地补丁后识别（已上报上游 [nvdriver/nvdriver#1764](https://github.com/nvdriver/nvdriver/issues/1764)）
- PCIe P2P 打通：`cuDeviceCanAccessPeer` 0→1、`cuCtxEnablePeerAccess` 217→0、VMM parity / cyclic read stress 全过
- basalt 双卡 peer 实测：解码 conv +38% / struct +87% / prose +40%，prefill 无收益（数据见下节）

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

- 收益来源是**容量**：5060 把 6.6 GiB 专家从 CPU 内存接走（RAM 占比 80% → 66%），不是带宽；
  P2P 真实启用（`peer access: 2 of 2 ordered pairs enabled`），但 PCIe PHB 拓扑下带宽不是瓶颈；
  prefill 无收益，长 prompt 仍主要在主卡上跑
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
- Blackwell / R620 profile：[PR #1549](https://github.com/nvdriver/nvdriver/pull/1549)（本记录基于其 head `da0aac20f`，未合并）
- 5060 设备表缺口：[issue #1764](https://github.com/nvdriver/nvdriver/issues/1764)
- P2P 指南：[Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus)
- libcuda P2P 补丁脚本：[aikitoria patch-libcuda-p2p.py](https://github.com/aikitoria/open-gpu-kernel-modules/blob/1650e67d6798b88b5184099716002356ea450c9c/patch-libcuda-p2p.py)（写给 620.85.02）

## 免责声明

- 这是**非官方内核驱动的替代方案**，实验性质：内核升级会导致模块失联（未注册 DKMS）；
  出错时没有自动恢复路径（本机无 IPMI/看门狗），需要人工干预。
- 与 NVIDIA 无关联；所有商标属各自所有者。记录仅供学习参考，照做风险自负。