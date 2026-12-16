# 03 · 双卡推理实测（basalt：单卡 vs 双卡 peer）

用 basalt 推理服务（v0.8.0，本地 tar 包安装）在同一台机器上做的单卡 / 双卡对照基准。
驱动即本仓库 [01](01-install.md)/[02](02-p2p.md) 装出来的 nvdriver 环境。

## 环境

- 服务：basalt v0.8.0（`~/Applications/basalt-v0.8.0-linux-x64`，uv 管理的 `.venv`），
  systemd user unit `basalt.service`，API 监听 `:48306`，懒加载、idle 600 s 自动卸模型
- **被测模型**：Qwen3.8-Flash-Next-Basalt（alias `qwen3-flash-next`），量化 **IQ3_XXS**，
  文件 `Qwen3.8-FN-UD-IQ3_XXS.basalt`，**87.6 GB（81.6 GiB）**；加载后常驻 ~41 GiB。
- **上下文与 KV cache**：`max-context 524288` = **512K**（注意不是 1M——1M/1048576 是配置里
  另一个模型 qwen4-35b 的）；KV 量化 `nvfp4`，512K 上下文下单 slot ~4.8 GiB
- 两组共用的引擎参数：kv nvfp4、ple-io direct、mtp drafter（spec 6）、
  checkpoint-pool 2048、prompt-cache 4
- 基准工具：`basalt-bench`（build `bb70ebecd4`，功耗墙 300 W）`-t conv,struct,prose -p 16384 -r 2`
- 显示在 DG1 上，两张 N 卡纯计算（见 README 硬件表）

## 配置

**单卡（基线）**：`gpu: "0"`（5070 Ti）；`vision: "1"`（图像编码器 sidecar 放 5060，~1.9 GiB）。

**双卡 peer**：

- `gpu: "0,1"`、`gpu-mode: "peer"`，`vision: "1"` 保留（sidecar 在 GPU1 = 5060）
- 服务 unit 加 `Environment=LD_LIBRARY_PATH=%h/libcuda-p2p`——用 [02](02-p2p.md) 的补丁版 libcuda
- 启动日志确认：`gpus: peer; RTX 5070 Ti main share 0.67; RTX 5060 peer share 0.33 (bandwidth)`、
  **`peer access: 2 of 2 ordered pairs enabled`**（P2P 真实启用）

## 基准结果（qwen3-flash-next，同参数，-r 2）

| 测试项 | 单卡（5070 Ti） | 双卡 peer（+5060） | 变化 |
|---|---:|---:|---:|
| 对话生成速度（tg conv） | 81 ± 1 tok/s | 112 ± 0 tok/s | **+38%** |
| 结构化输出生成速度（tg struct） | 113 ± 6 tok/s | 211 ± 2 tok/s | **+87%** |
| 散文生成速度（tg prose） | 83 ± 2 tok/s | 116 ± 6 tok/s | **+40%** |
| Prefill 速度（pp16384） | 3215 ± 636 | 3235 ± 481 | 0（噪声内） |
| 草稿接受率（draft accept） | 70.6 / 92.6 / 64.3 % | 69.3 / 92.3 / 64.8 % | 不变 |

加载与专家分层：

| | 单卡 | 双卡 peer |
|---|---|---|
| 引擎就绪 | 53 s | 62 s |
| 加载量 | 41.1 GiB / 29 s | 47.2 GiB / 31 s |
| 分层 | VRAM 9.2 GiB (20%) + RAM 27.0+10.6 GiB (80%) | VRAM 9.2 GiB (20%) + **peer GPU 6.6 GiB (14%，3491 experts)** + RAM 20.0+11.1 GiB (66%) |

## 结论

- **解码提速明显（+38% ~ +87%），结构化输出收益最大**
- 收益来自两件事叠加：
  - **容量**：5060 把 6.6 GiB 专家从缓慢的主机内存接走（RAM 占比 80% → 66%），专家从内存挪进 5060 显存
  - **P2P 直连访问**：5070 Ti 读 5060 上的专家时，靠 P2P（peer access 2/2 enabled）**GPU→GPU 直达**，
    **不用先 DMA 到主机内存再转给主卡**（那条路是 5060 显存 → 主机 RAM → 5070 Ti，两趟 PCIe + 一次内存拷贝），
    P2P 省掉主机内存中转这一跳，链路更短、读专家延迟更低
- **prefill（pp16384）无收益**：prefill 是计算密集型（大块矩阵乘），读专家延迟不是它的主要瓶颈；收益集中在解码阶段
- 双卡的代价是加载慢 ~9 s（41.1 → 47.2 GiB）
- 服务级短测参考：同一道「三句话介绍自己」，单卡 46.6 tok/s → 双卡 53.2 tok/s（+14%，
  小样本），`pcie=16.1%`

## 注意（别把 bench 数字直接当服务收益）

- bench 时**没起 vision sidecar**，5060 把 6.59 GiB 全给了 peer（3491 experts）；
  实际服务配置 `vision=gpu1` 占 1.77 GiB，peer 只有 2573 experts / 4.86 GiB →
  **真实服务收益会小于上表**
- 服务态双卡显存占用：GPU0 15175 MiB、GPU1 7250 MiB（vision 1772 + peer 5332）
- 原始结果文件（Ubuntu 机器）：`~/bench_single.{md,err}`、`~/bench_dual.{md,err}`、
  `~/bench_logs_{single,dual}/`