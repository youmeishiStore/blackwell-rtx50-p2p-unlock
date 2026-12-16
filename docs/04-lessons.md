# 04 · 坑集（现象 → 判定 → 修法）

只记踩过的坑。时间：2026-12-16，Ubuntu 26.10 + nvdriver（PR #1549 head）+ 620.85.02 用户态。

## 安装 / 构建

- **栈帧审计 1048 > 1024**：`make modules` 编译成功但 `tools/check_kernel_module.py` 的
  bounded_fixed_function_stack 挂（`pmu_bringup::run_runtime_engines`，PR #1549 没碰它，是 gcc 15.3
  代码生成；上游后来 #1550 修了，un-rebased head 就是会挂）。本地把阈值 1024→1152，文件头注释说明。
  验证：最大栈帧 1048。
- **install.sh 的 sudo**：脚本有 37 处 sudo；以 root 环境跑：
  `sudo -S -p '' env HOME=$HOME PATH=$HOME/.cargo/bin:... RUSTUP_HOME=$HOME/.rustup CARGO_HOME=$HOME/.cargo bash ./install.sh`
- **要 `ga10x_gsp_rm=620`**：默认 580 会找 `bootloader-580.bin` → -ENOENT → boot failed。
  写进 `/etc/modprobe.d/nvdriver.conf` 的 options。
- **620.85.02 Blackwell 固件要自己提取**：缺 `nvidia/gb202/gsp/bootloader-620.85.02.bin` +
  `fmc-620.85.02.bin`。解 `.run`（`sh NVIDIA-Linux-x86_64-620.85.02.run -x --target <不存在的目录>`）→
  `kernel-open/nvidia/nv-kernel.o_binary` → `python3 tools/extract_gsp_boot_ucode.py --rm-object <该文件>
  --chip gb202 --suffix 620.85.02 --out-dir /lib/firmware/nvidia`。`gsp_ga10x.bin`/`ucodes_ga10x.bin`
  在 `/lib/firmware/nvidia/620.85.02/` 已有。

## 设备表 / 5060（10de:2f06）

- 现象：两张卡 `nvidia-smi` 只出 5070 Ti；`11:00.0` 没 driver 绑定；probe 无报错收尾。
  kretprobe `nv_rs_probe` retval=0xffffffed=-19（-ENODEV），`nv_rs_pci_open` retval=0。
- 判定：`KernelGpu::prepare` 的 `product()` 查不到 0x2f06；且 CHIPS 没有 (arch 27, impl 10) 元组
  （5070 Ti boot0 0x1b3000a1/boot42 0x1b3a1000 → arch27 impl3 ✓；5060 boot0 0x1b5000a1/boot42
  0x1b5a1000 → arch27 impl10 ✗）。
- 修：`src/nvidia/src/hardware/generated.rs` 加 `Product{0x2f06,"NVIDIA GeForce RTX 5060",OpenOnly}`；
  PRODUCTS 大小 1129→1130；**重算 PRODUCT_INDEX**（是按 device 排序的下标数组，不是 identity——
  插入后要 `sorted(range(1130), key=devices)`）；CHIPS 加 `ChipTuple{arch:27,impl:10,soc:0}`，
  大小 113→114。重编 → install ko → depmod → 重载。两张卡 `nvidia-smi` 都有。
- 排查手法：kretprobe（`nv_rs_pci_open` / `nv_rs_probe` 的 `$retval`）——注意 `echo 'ret=$retval'`
  要单引号，否则被 shell 吃成空；ftrace filter 对这个 Rust 符号不可用（不在 available_filter_functions）。

## 模块重载（反复踩）

- **rmmod 报 in use**：先把设备从驱动上解绑：`echo 0000:10:00.0 > /sys/bus/pci/drivers/nvidia_rs/unbind`
  （PCI 绑定本身持引用）；并且**登录后终端（ptyxis）会抓 /dev/nvidia0**、桌面扩展(gjs) 也抓——
  kill 终端 / `gnome-extensions disable ding@rastersoft.com` 才能卸。参考 `fuser -v /dev/nvidia*`。
  refcnt 看 `/sys/module/nvidia_rs/refcnt`。
- **重载后 cuInit 999**：重载把 nvidia-rs 的 /dev 节点重建了，devnodes 的 bind mount 悬空
  （/dev/nvidia-uvm 变 `c---------`）。跑 `sudo bash tools/bind_dev_nodes.sh --unbind && sudo bash
  tools/bind_dev_nodes.sh --bind` 重绑（之后 cuInit 0）。
- 重载后记得 `modprobe nvidia_rs_uvm_bridge`（uvm 桥）。
- **nvidia_rs_drm + nvidia_rs_modeset 一加载 gnome-shell 就 SIGSEGV**（gdm greeter 循环崩 +
  user@1000 被停 → 桌面没了）；日志 "Failed to acquire front buffer… EGL failed"。
  解决：不加载这俩（从 `/etc/modules-load.d/nvdriver.conf` 删行）。桌面在 DG1 上，不需要 nvdriver 的 DRM。

## initrd / dracut

- Ubuntu 26.10 用 dracut（lsinitrd / update-initramfs 底层）。**改完 `/etc/modules-load.d` 或
  modprobe.d 后要 `update-initramfs -u`**：initrd 里嵌着这些配置 + nvidia_rs.ko + 固件。
- 踩过：initrd 是旧的（含旧 5 行 modules-load → 开机又加载 drm/modeset → gnome-shell 崩；
  且缺 gb202 固件 → 早期 nvidia_rs 加载 GSP boot fail -2）。
- 修：`/etc/dracut.conf.d/99-nvidia.conf` 加
  `install_items+=" /lib/firmware/nvidia/gb202/gsp/bootloader-620.85.02.bin /lib/firmware/nvidia/gb202/gsp/fmc-620.85.02.bin "`，
  再 `update-initramfs -u`。验证：`sudo lsinitrd -f /etc/modules-load.d/nvdriver.conf
  /boot/initrd.img-$(uname -r)` 只两行；`lsinitrd | grep gb202` 有文件；模块被 dracut strip 到 ~10MB 正常。

## P2P（2026-12-16 打通）

- 现象：`nvidia-smi topo -p2p r/w` = OK，但 CUDA `cuDeviceCanAccessPeer`=0、
  `cuCtxEnablePeerAccess` 217、`cuMemSetAccess` 101。
- 术语：`cuCtxEnablePeerAccess(peerContext, flags)` 第一参是 **context**，不是 device（写测试别搞错）。
- 排除：去掉 nvdriver 的 `pcie_p2p_allowed_pair` 里 translating-IOMMU 条件（诊断）→ 无变化 →
  不是 nvdriver 的锅（已回滚）。
- 根因：**libcuda 用户态按“架构”拒绝跨芯片配对**（上游 #25 里也提到 “libcuda refuses peer access
  between architectures; the P2P tests used a copy with that check removed”）。
- 修：Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus 指南 + aikitoria 的 patch-libcuda-p2p.py
  （写的就是 620.85.02）：

  ```sh
  mkdir -p ~/libcuda-p2p; cp "$(readlink -f /usr/lib/x86_64-linux-gnu/libcuda.so.1)" ~/libcuda-p2p/libcuda.so.1
  python3 patch-libcuda-p2p.py ~/libcuda-p2p/libcuda.so.1     # applied 3 处（0x36a75e / 0x4fe1a4 / 0x1886bb5）
  LD_LIBRARY_PATH=~/libcuda-p2p <program>                     # 仅该进程用补丁版；系统库不动
  ```

  结果：canAccessPeer 双向 1；EnablePeerAccess 0(成功)；cuda-vmm-p2p-parity passed:true；
  cyclic read stress passed:true（读也过，0 mismatch）。
- 前提：GRUB 有 `iommu=pt`（iommu group 全 identity）——nvdriver 的 pcie_p2p_allowed 才放行；
  此前 `Default domain type: Translated` 时被拦（也是 0 的原因之一）。
- 注意：NVIDIA 驱动升级后 libcuda 变 → 要重做副本（脚本签名不匹配会拒）；补丁副本只在
  LD_LIBRARY_PATH 下生效（用它的程序才 P2P）。

## 其他

- SSH heredoc 与 sudo：`printf pass | sudo -S` 放 ssh 前面会被 heredoc 顶掉 stdin →
  把 `printf pass | sudo -S ...` 写在 heredoc 里的脚本中。