# P2P 要点（GPU 直接访问显存）

一句话：GPU P2P（peer access）= 两张显卡**直接读写对方的显存**，不用绕道主机内存。本机打通需要两处配合：内核侧 `iommu=pt` + 用户态 libcuda 补丁（一键脚本已内置）。

## 1. 硬件前提（布线问题软件救不了）

- 两张卡都要插在 **CPU 直连**的 PCIe 槽：`nvidia-smi topo -m` 两卡交点应是 `PHB`/`PXB`/`PIX`；走南桥/PCH 的槽开不了
- 主板要能把 x16 拆成两条直连槽（本机 x8+x8，5070 Ti / 5060 挂 `00:03.1` / `00:03.2`）；消费级 GeForce 没有 NVLink 兜底，全靠 PCIe 布线
- IOMMU 直通：GRUB 加 `iommu=pt`；验证 `cat /sys/kernel/iommu_groups/*/type | sort -u` 只有 `identity`（Translated 会拦 P2P）

## 2. 官方 GeForce 驱动：封什么、不封什么（2026-12-20 复测）

- **封掉**：peer access 整套——`canAccessPeer` 全 0、`enablePeerAccess` 拒绝、kernel 直接解引用对端显存报 illegal memory access。换补丁 libcuda 也打不开，**是内核在封**，必须 nvdriver 放行
- **没封**：`cudaMemcpyPeer` 大块拷贝——实测 13.5 GB/s ≈ PCIe 4.0 x8 链路满速
- 这个"封能力不封拷贝"的分界，决定了哪些场景吃 P2P 收益（见第 6 条）

## 3. 症状识别（nvdriver 装了但 P2P 不通时）

`nvidia-smi topo -p2p r/w` 显示 OK，但 CUDA 层全红（`canAccessPeer=0`、`EnablePeerAccess=217`、VMM `cuMemSetAccess=101`）→ 问题在**用户态 libcuda**：它按芯片架构拒绝跨芯片配对（5070 Ti impl 3 vs 5060 impl 10，上游 issue #25 同款），不是内核的锅。

## 4. 解锁方法（手动版，一键脚本自动做）

```sh
mkdir -p ~/libcuda-p2p
cp "$(readlink -f /usr/lib/x86_64-linux-gnu/libcuda.so.1)" ~/libcuda-p2p/libcuda.so.1
python3 patch-libcuda-p2p.py ~/libcuda-p2p/libcuda.so.1   # 3 处 4 字节补丁：跨架构判断改恒真
LD_LIBRARY_PATH=~/libcuda-p2p <program>
```

- 原则：**只打副本，不动系统库**（补丁脚本：[aikitoria patch-libcuda-p2p.py](https://github.com/aikitoria/open-gpu-kernel-modules/blob/1650e67d6798b88b5184099716002356ea450c9c/patch-libcuda-p2p.py)，写给 620.85.02；方法参考 [Cinderella-Man 指南](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus)）
- 引擎要用上补丁版才会真开 P2P，两种指法：
  1. `LD_LIBRARY_PATH=~/libcuda-p2p <命令>`；常驻服务写进 systemd unit：`Environment=LD_LIBRARY_PATH=%h/libcuda-p2p`
  2. 引擎从自身目录优先加载库（RPATH=`$ORIGIN`）的，直接在引擎目录放软链：`ln -s ~/libcuda-p2p/libcuda.so.1 <引擎目录>/`
- 补丁**只对指向它的进程生效**，每个要 P2P 的服务都得单独配
- **NVIDIA 驱动升级后系统 libcuda 会变，补丁副本要重做**（脚本对不上签名会拒绝）

## 5. 验证（本机实测）

| 检查项 | 未打补丁 | 打补丁后 |
|---|---|---|
| `cuDeviceCanAccessPeer`（双向） | 0 | **1** |
| `cuCtxEnablePeerAccess` | 217 | **0**（成功） |
| `cuda-vmm-p2p-parity`（nvdriver 仓库自带） | — | **passed: true** |
| `cuda-p2p-cyclic-read-stress` | — | **passed: true**（读也通） |

写测试注意：`cuCtxEnablePeerAccess(peerContext, flags)` 第一参是 **context**，不是 device。

## 6. 收益在哪（2026-12-20 复测结论）

- 张量并行（vLLM / SGLang / llama.cpp `-sm tensor`）每层都要跨卡同步，**吃 P2P，收益大**（本机 pp +38~46%、tg +29~31%）
- basalt/strata 这类“专家放副卡、结果拷回主卡”的玩法走的是**没被封的拷贝路径**，P2P 基本无感（对照：README「双卡实测」节——官方驱动下双卡同速）
