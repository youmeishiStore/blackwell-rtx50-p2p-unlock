# 04 · 坑集（现象 → 判定 → 修法）

只记踩过的坑。时间：2026-12-16/17，Ubuntu 26.10 + nvdriver（最新 master + PR #1549 R620 提交 + 5060 overlay）+ 620.85.02 用户态。

## 安装 / 构建

- **旧版栈帧审计 1048 > 1024（历史）**：PR #1549 head 在 gcc 15.3 下 `pmu_bringup::run_runtime_engines` 生成 1048 B，旧记录把 `tools/check_kernel_module.py` 阈值改到 1152。当前 latest master 在 7.3.0-15 上最大栈 1016 B，**不需要**这个本地修改（上游 #1550 已修）。
- **最新 master 直接 `ga10x_gsp_rm=620` 对 GB20x 失败**：日志 `gmc: a GMCAPI driver profile is for AD10x only`，GSP boot 返回 `-95`。原因是该 driver profile / GMCAPI 路径当前只允许 AD10x；GB20x 的 R620 支持还在 PR #1549。修法：在最新 master 上 cherry-pick 这 3 个提交，再接 5060 overlay：
  - `d3436cc17`（GB202..GB207 class DB，注意新版 `Eng::Sec2` 是单例，旧 PR 的 `Sec2(0x26)` 要改成 `Sec2`）
  - `e92b06152`（256 字节 GSP_FMC_BOOT_PARAMS，启用 GB20x GMCAPI profile）
  - `da0aac20f`（R620 GB20x WPR2/heap/PMU/FRTS）
- **旧 `install.sh` 的 sudo**：脚本有 37 处 sudo；旧方法是以 root 环境跑：`sudo -S -p '' env HOME=$HOME PATH=$HOME/.cargo/bin:... RUSTUP_HOME=$HOME/.rustup CARGO_HOME=$HOME/.cargo bash ./install.sh`。
- **DKMS 构建要点（2026-12-17 内核升级后）**：
  - 源目录 `/usr/src/nvdriver-0.3.2`（`PACKAGE_VERSION=0.3.2`）；`dkms.conf` 要包含 `nvidia_rs_uvm_bridge`（`BUILT_MODULE_LOCATION=kernel-open/uvm_bridge`），不只上游 4 个模块。
  - root 的 DKMS 进程找不到 rustup：`MAKE[0]` 要显式带 `RUSTUP_HOME/CARGO_HOME/PATH`。
  - `MAKE[0]` 里 `$$(pwd)` 会被 DKMS 当 PID 展开（报错 `M=12345(pwd)`）→ 用绝对 build 路径。
  - `dkms install` 在 Ubuntu DKMS 3.2.2 装到 `/lib/modules/$(uname -r)/updates/dkms/`（`modinfo -n nvidia_rs` 可确认）。
- **要 `ga10x_gsp_rm=620`**：默认 580 会找 `bootloader-580.bin` → -ENOENT → boot failed。写进 `/etc/modprobe.d/nvdriver.conf` 的 options（前提是带上了上述 R620 GB20x 提交）。
- **620.85.02 Blackwell 固件要自己提取**：缺 `nvidia/gb202/gsp/bootloader-620.85.02.bin` + `fmc-620.85.02.bin`。解 `.run`（`sh NVIDIA-Linux-x86_64-620.85.02.run -x --target <不存在的目录>`）→ `kernel-open/nvidia/nv-kernel.o_binary` → `python3 tools/extract_gsp_boot_ucode.py --rm-object <该文件> --chip gb202 --suffix 620.85.02 --out-dir /lib/firmware/nvidia`。`gsp_ga10x.bin`/`ucodes_ga10x.bin` 在 `/lib/firmware/nvidia/620.85.02/` 已有。

## 设备表 / 5060（10de:2f06）

- 现象：两张卡 `nvidia-smi` 只出 5070 Ti；`11:00.0` 没 driver 绑定；probe 无报错收尾。kretprobe `nv_rs_probe` retval=0xffffffed=-19（-ENODEV），`nv_rs_pci_open` retval=0。
- 判定：`KernelGpu::prepare` 的 `product()` 查不到 0x2f06；且 CHIPS 没有 `(arch 27, impl 10)` 元组（5070 Ti boot0 `0x1b3000a1`/boot42 `0x1b3a1000` → arch27 impl3；5060 boot0 `0x1b5000a1`/boot42 `0x1b5a1000` → arch27 impl10）。
- 当前修法（上游推荐）：**不要改 `abi/hardware` fixtures / `generated.rs`**。在 `src/nvidia/src/hardware.rs` 加 post-580 overlay：
  - `POST_580_PRODUCTS`：`Product { device: 0x2f06, name: "NVIDIA GeForce RTX 5060", route: Route::OpenOnly }`
  - `POST_580_CHIPS`：`ChipTuple { architecture: 0x1b, implementation: 0x0a, soc: 0 }`
  - `product()` 在 `PRODUCTS`/`CMP_UNLOCK_PRODUCTS` 之后查 overlay；`device_name()` 回退 overlay；新增 `runtime_chip_admitted()`，`KernelGpu::prepare` 用它。
  - 旧版直接改 `generated.rs`（PRODUCTS 1129→1130、重算 `PRODUCT_INDEX`、CHIPS 113→114）只是历史 workaround，已保存在旧补丁里。当前 PR 见 [nvdriver/nvdriver#1891](https://github.com/nvdriver/nvdriver/pull/1891)（本人提交，2026-12-18 已合并；首版 #1810 关闭未合并）。
- 排查手法：kretprobe（`nv_rs_pci_open` / `nv_rs_probe` 的 `$retval`）——注意 `echo 'ret=$retval'` 要单引号，否则被 shell 吃成空；ftrace filter 对这个 Rust 符号不可用（不在 available_filter_functions）。

## 模块重载（反复踩）

- **rmmod 报 in use**：先把设备从驱动上解绑：`echo 0000:10:00.0 > /sys/bus/pci/drivers/nvidia_rs/unbind`（PCI 绑定本身持引用）；并且**登录后终端（ptyxis）会抓 /dev/nvidia0**、桌面扩展 `ding@rastersoft.com`（gjs）也抓——kill 终端 / `gnome-extensions disable ding@rastersoft.com` 才能卸。参考 `fuser -v /dev/nvidia*`、`/sys/module/nvidia_rs/refcnt`。
- **重载后 cuInit 999**：重载把 nvidia-rs 的 /dev 节点重建了，devnodes 的 bind mount 悬空（`/dev/nvidia-uvm` 变 `c---------`，权限 000）。跑 `sudo nvdriver-bind-dev-nodes --unbind && sudo nvdriver-bind-dev-nodes --bind`（旧路径 `tools/bind_dev_nodes.sh` 等效）重绑（之后 cuInit 0）。
- 重载后记得 `modprobe nvidia_rs_uvm_bridge`（uvm 桥）。
- **nvidia_rs_drm + nvidia_rs_modeset 一加载 gnome-shell 就 SIGSEGV**（gdm greeter 循环崩 + user@1000 被停 → 桌面没了）；日志 “Failed to acquire front buffer… EGL failed”。解决：不加载这俩（从 `/etc/modules-load.d/nvdriver.conf` 删行）。桌面在 DG1 上，不需要 nvdriver 的 DRM。

## initrd / dracut

- Ubuntu 26.10 用 dracut（lsinitrd / update-initramfs 底层）。**改完 `/etc/modules-load.d` 或 modprobe.d、升级内核、或 DKMS 安装新模块后要 `update-initramfs -u -k <kernel>`**：initrd 里嵌着这些配置 + nvidia_rs.ko + 固件。
- 踩过：initrd 是旧的（含旧 5 行 modules-load → 开机又加载 drm/modeset → gnome-shell 崩；且缺 gb202 固件 → 早期 nvidia_rs 加载 GSP boot fail -2）。
- 修：`/etc/dracut.conf.d/99-nvidia.conf` 加 `install_items+=" /lib/firmware/nvidia/gb202/gsp/bootloader-620.85.02.bin /lib/firmware/nvidia/gb202/gsp/fmc-620.85.02.bin "`，再 `update-initramfs -u`。验证：`sudo lsinitrd -f /etc/modules-load.d/nvdriver.conf /boot/initrd.img-$(uname -r)` 只两行；`lsinitrd | grep gb202` 有文件；模块被 dracut strip 到 ~10MB 正常。
- **内核升级 7.3.0-9 → 7.3.0-15（2026-12-17）**：旧 nvdriver 只在旧内核目录，新内核 boot 后 systemd-modules-load 报 `Failed to find module 'nvidia_rs'`，stock nvidia 被加载；用 DKMS 重编安装 + `update-initramfs -u -k 7.3.0-15-generic` 后重启，nvdriver 自动恢复。

## 编解码 / NVENC / NVDEC（2026-12-17）

- 旧版 PR #1549 代码（含旧版 cherry-pick #1578/#1617）在 5060 上：`nvEncOpenEncodeSessionEx` 后 CUDA `cuStreamSynchronize` 永不返回，GPU 中毒需重启。
- 当前最新 master + PR #1549 R620 提交 + 5060 overlay：编解码恢复。旧 `parity-dbg` 的 `hwEncodeStatus=2` 是测试程序 bug（真实 libnvidia-encode 在完成帧上返回 2，上游修在 `d5f2ab552` / #1628 / #1723）；用最新 `tools/cuda_nvdec_nvenc_bitstream_parity.c` 重编后 5060 结果为 `passed:true`（NVENC 4 帧 7516 B，NVDEC 4/4，YUV 393216 B）。
- 实测 15s 1080p H.264 视频（`聚宝仙盆` 源片切片）在 5060 上：ffmpeg NVDEC 硬解成功、h264_nvenc 硬编成功、NVDEC→NVENC 组合转码成功；basalt qwen4 视频输入也可用。
- basalt 的 FFmpeg：basalt 不打包 FFmpeg，运行时 dlopen 系统 shared libs；Ubuntu apt 的 `libavformat62/libavcodec62/libavutil60/libswscale9`（FFmpeg 8.1.2）满足要求，日志应显示 `video on, FFmpeg 8 (...)`。`/usr/local/bin/ffmpeg` 的静态 CLI 不会被 basalt 使用。

## P2P（2026-12-16 打通）

- 现象：`nvidia-smi topo -p2p r/w` = OK，但 CUDA `cuDeviceCanAccessPeer`=0、`cuCtxEnablePeerAccess` 217、`cuMemSetAccess` 101。
- 术语：`cuCtxEnablePeerAccess(peerContext, flags)` 第一参是 **context**，不是 device（写测试别搞错）。
- 排除：去掉 nvdriver 的 `pcie_p2p_allowed_pair` 里 translating-IOMMU 条件（诊断）→ 无变化 → 不是 nvdriver 的锅（已回滚）。
- 根因：**libcuda 用户态按“架构”拒绝跨芯片配对**（上游 #25 里也提到 “libcuda refuses peer access between architectures; the P2P tests used a copy with that check removed”）。
- 修：Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus 指南 + aikitoria 的 patch-libcuda-p2p.py（写的就是 620.85.02）：

  ```sh
  mkdir -p ~/libcuda-p2p; cp "$(readlink -f /usr/lib/x86_64-linux-gnu/libcuda.so.1)" ~/libcuda-p2p/libcuda.so.1
  python3 patch-libcuda-p2p.py ~/libcuda-p2p/libcuda.so.1     # applied 3 处（0x36a75e / 0x4fe1a4 / 0x1886bb5）
  LD_LIBRARY_PATH=~/libcuda-p2p <program>                     # 仅该进程用补丁版；系统库不动
  ```

  结果：canAccessPeer 双向 1；EnablePeerAccess 0(成功)；cuda-vmm-p2p-parity passed:true；cyclic read stress passed:true（读也过，0 mismatch）。
- 前提：GRUB 有 `iommu=pt`（iommu group 全 identity）——nvdriver 的 pcie_p2p_allowed 才放行；此前 `Default domain type: Translated` 时被拦（也是 0 的原因之一）。
- 注意：NVIDIA 驱动升级后 libcuda 变 → 要重做副本（脚本签名不匹配会拒）；补丁副本只在 LD_LIBRARY_PATH 下生效（用它的程序才 P2P）。

## 其他

- SSH heredoc 与 sudo：`printf pass | sudo -S` 放 ssh 前面会被 heredoc 顶掉 stdin → 把 `printf pass | sudo -S ...` 写在 heredoc 里的脚本中。
