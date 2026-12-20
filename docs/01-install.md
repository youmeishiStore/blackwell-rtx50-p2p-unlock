# 01 · nvdriver 构建与安装（Ubuntu 26.10 + Blackwell）

## 背景与选择

- 系统：Ubuntu 26.10，内核 7.3.0-15-generic，GNOME Wayland；显示由独立亮机卡 Intel DG1（i915）承担
- 两张 Blackwell N 卡纯 headless 计算：RTX 5070 Ti（`10de:2c05`，GB203）+ RTX 5060（`10de:2f06`，GB205）
- 驱动：[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（MIT，clean-room Rust，`nvidia_rs.ko`）
- 用户态不动：libcuda / nvidia-smi 等仍用 stock 620.85.02（`.run` 安装），nvdriver 只替代内核驱动

### 当前驱动基线（2026-12-17）

当前 Ubuntu 机上使用的源码与构建：

- 基准：`origin/master` = `297b1eeaa`
- cherry-pick PR [#2055](https://github.com/nvdriver/nvdriver/pull/2055) 的 3 个 R620/GB20x 提交：
  - `99193ef` profile(620.85.02)：GB202..GB207 class DB
  - `63aecb5` 256 字节 GSP_FMC_BOOT_PARAMS，启用 GB20x 的 GMCAPI profile
  - `d115cd2` R620 GB20x WPR2 heap、non-WPR heap、PMU reserve、FRTS offset
- 加 RTX 5060 post-580 overlay：`e729fdc05`（上游 PR [#1891](https://github.com/nvdriver/nvdriver/pull/1891)，2026-12-18 已合并）
- 本地集成分支：`local/latest-r620`（工作树 `~/nvdriver-r620`），DKMS 源目录 `/usr/src/nvdriver-0.3.2`
- 安装方式：**DKMS**，内核升级后自动重建；不再手工把 .ko 复制到 `/lib/modules/.../updates/nvdriver`

> 最新 `master` 单用 `ga10x_gsp_rm=620` 会拒绝 GB20x：日志 `gmc: a GMCAPI driver profile is for AD10x only`，GSP boot 返回 `-95`。PR #2055 三个提交目前仍未合并，因此本地必须带上它们，才能用 R620 GSP-RM / 620.85.02 用户态。

## RTX 5060（10de:2f06）设备表支持

5060 的 probe 返回 `-19`（-ENODEV），根因：

- `hardware::product()` 查不到 `0x2f06`（580 product matrix 无此行）
- `CHIPS` 没有 `(arch 27, impl 10)` 元组（5070 Ti: arch27/impl3；5060: arch27/impl10）

按上游 issue [#1764](https://github.com/nvdriver/nvdriver/issues/1764) 维护者要求，**不修改 hash-pinned 的 `abi/hardware` fixtures，也不直接改 `generated.rs`**，使用 post-580 overlay：

- `POST_580_PRODUCTS`：`10de:2f06`、GB205 RTX 5060、`Route::OpenOnly`
- `POST_580_CHIPS`：`(architecture 0x1b, implementation 0x0a, soc 0)`
- `product()` 在 `PRODUCTS` / `CMP_UNLOCK_PRODUCTS` 之后查 overlay
- `device_name()` 在 580 表无匹配时回退 overlay
- `runtime_chip_admitted()` 把 post-580 tuple 纳入运行时准入；`KernelGpu::prepare` 改用它
- 原 113 条 `CHIPS` / `chip_dispatch` 保持不变

完整 diff 见 [`patches/nvdriver-issue-1764-post-580-overlay.patch`](../patches/nvdriver-issue-1764-post-580-overlay.patch)。

> 旧版 `patches/nvdriver-blackwell-local.patch` 是历史补丁（早期 GB20x 基线上直接改 `generated.rs` + 栈阈值 1152），不要再用于当前 master。

## 构建与 DKMS 安装

早期本地改动曾把栈阈值 1024→1152（`pmu_bringup::run_runtime_engines` 1048 B）；当前 master 在 7.3.0-15 上最大栈 1016 B，已不需要。

DKMS 源准备：

```sh
# 以集成分支导出干净源码（或直接同步 ~/nvdriver-r620）
git archive --format=tar --prefix=nvdriver-0.3.2/ HEAD | sudo tar -xf - -C /usr/src
# DKMS 包版本使用 dkms.conf 里的 PACKAGE_VERSION=0.3.2
sudo dkms add -m nvdriver -v 0.3.2
sudo dkms build -m nvdriver -v 0.3.2 -k "$(uname -r)"
sudo dkms install -m nvdriver -v 0.3.2 -k "$(uname -r)"
sudo update-initramfs -u -k "$(uname -r)"
```

DKMS 配置要点（`/usr/src/nvdriver-0.3.2/dkms.conf`）：

- 除上游 0.3.2 的 4 个模块外，加入第 5 个 `nvidia_rs_uvm_bridge`，`BUILT_MODULE_LOCATION[4]="kernel-open/uvm_bridge"`
- DKMS 以 root 运行，需要显式给 Rust 工具链环境：`RUSTUP_HOME=$HOME/.rustup CARGO_HOME=$HOME/.cargo PATH=$HOME/.cargo/bin:...`
- `MAKE[0]` 里不要用 `$$(pwd)`（DKMS 会当 PID 展开），uvm_bridge 用绝对构建目录
- 编译后用 `modinfo -n nvidia_rs` 确认指向 `/lib/modules/$(uname -r)/updates/dkms/nvidia_rs.ko.zst`

## 模块参数与固件

默认 `ga10x_gsp_rm=580` 会找 `bootloader-580.bin` 而失败；GB20x + 620.85.02 用户态需要：

```text
# /etc/modprobe.d/nvdriver.conf
options nvidia_rs uvm_sysfs_compat=1 runtime_engines=1 pci_target=* ga10x_gsp_rm=620
```

620.85.02 的 Blackwell booter 固件需从 `.run` 提取：

```sh
sh NVIDIA-Linux-x86_64-620.85.02.run -x --target <一个不存在的目录>
python3 tools/extract_gsp_boot_ucode.py --rm-object <解包目录>/kernel-open/nvidia/nv-kernel.o_binary --chip gb202 --suffix 620.85.02 --out-dir /lib/firmware/nvidia
# 产出 /lib/firmware/nvidia/gb202/gsp/{bootloader,fmc}-620.85.02.bin
```

（`gsp_ga10x.bin` / `ucodes_ga10x.bin` 在 `/lib/firmware/nvidia/620.85.02/` 已有。）

## 持久化

- `/etc/modprobe.d/nvdriver.conf`：blacklist stock nvidia、`alias char-major-195-* nvidia_rs`、上面的 options
- `/etc/modules-load.d/nvdriver.conf`：只两行 `nvidia_rs`、`nvidia_rs_uvm_bridge`（**不要** `nvidia_rs_drm` / `nvidia_rs_modeset`——加载即 gnome-shell SEGV，桌面在 DG1 上不需要）
- `nvdriver-devnodes.service` enabled（把 `/dev/nvidia*` bind 到 nvidia-rs 节点）
- **dracut initrd**：`/etc/dracut.conf.d/99-nvidia.conf` 加 620.85.02 两个 booter 固件到 `install_items`，改 modules-load.d / modprobe.d 或升级内核后执行 `update-initramfs -u -k <kernel>`
- GRUB：`iommu=pt`（P2P 前提，见 [02-p2p.md](02-p2p.md)）

## 验证

```sh
nvidia-smi -L                                      # 两张卡
cat /sys/module/nvidia_rs/parameters/ga10x_gsp_rm  # 620
lsmod | grep nvidia                                # nvidia_rs + nvidia_rs_uvm_bridge
dkms status                                        # nvdriver/0.3.2, <kernel>: installed
```

## 维护与回滚

- **内核升级**：DKMS 会自动为内核 postinst 重建/安装 `nvdriver/0.3.2`；升级后检查 `dkms status`，必要时执行 `sudo dkms autoinstall -k <new-kernel>` 和 `sudo update-initramfs -u -k <new-kernel>`。旧版“未注册 DKMS，内核升级失联”已不适用
- **NVIDIA 驱动升级**：libcuda 变化后 P2P 补丁副本要重做（见 02）
- **重载模块**：先 `nvdriver-bind-dev-nodes --unbind`，解绑 PCI，`rmmod nvidia_rs_uvm_bridge nvidia_rs`；加载后再 `nvdriver-bind-dev-nodes --bind`（见 04）
- 回滚：仓库内 `./uninstall.sh` + 重启；stock 620.85.02 `.run` 安装包留底即可恢复
- **stock modules-load 列表要恢复**：一键脚本安装时会把 `/etc/modules-load.d/nvidia.conf` 备份改名为 `nvidia.conf.disabled-nvdriver`（systemd-modules-load 不看 modprobe 黑名单，不改名的话重启后 stock `nvidia` 会抢先加载，bridge 模块 duplicate symbol、devnodes 拒绝绑定 `/dev/nvidia*`）。回滚时（uninstall.sh 之后、重启之前）把它改回 `nvidia.conf`，或重装 stock 驱动包（会重写该文件）；否则 stock 驱动缺少开机加载列表
