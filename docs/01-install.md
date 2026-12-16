# 01 · nvdriver 构建与安装（Ubuntu 26.10 + Blackwell）

## 背景与选择

- 系统：Ubuntu 26.10，内核 7.3.0-9-generic，GNOME Wayland；显示由独立亮机卡 Intel DG1（i915）承担
- 两张 Blackwell N 卡纯 headless 计算：RTX 5070 Ti（`10de:2c05`，GB203）+ RTX 5060（`10de:2f06`，GB205）
- 驱动选择：[nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（MIT，clean-room Rust，`nvidia_rs.ko`）。
  Blackwell 支持在 [PR #1549](https://github.com/nvdriver/nvdriver/pull/1549)（R620 620.85.02 profile + GB202-207 class DB，
  head `da0aac20f`，裸机 5070 Ti 验证过；截至本记录未合并）。
- 用户态不动：libcuda / nvidia-smi 等仍用 stock 620.85.02（`.run` 安装），nvdriver 只替代内核驱动。

## 构建

```sh
git clone https://github.com/nvdriver/nvdriver && cd nvdriver
git fetch origin '+refs/pull/*/head:refs/remotes/origin/pr/*'
git checkout -b blackwell origin/pr/1549        # head da0aac20f
make modules                                 # 十几分钟
```

两个本地必改点：

1. **栈帧审计**：`tools/check_kernel_module.py` 要求每函数栈帧 ≤ 1024 B，本机 gcc 15.3 在
   `pmu_bringup::run_runtime_engines` 生成 1048 B（PR #1549 未触碰该函数；上游后由 #1550 修复）。
   本地把阈值提到 1152 并在文件头注释说明。
2. **5060 设备表**（见下节）。

> 这两处本地改动的完整 diff 存在 [`patches/nvdriver-blackwell-local.patch`](../patches/nvdriver-blackwell-local.patch)，
> 对 upstream `da0aac20f` 可直接 `git apply` / `patch -p1` 应用，便于复现 Release 里的 .ko。

## 安装

1. 停掉 stock nvidia 模块并卸载（注意占用：终端/桌面扩展会抓 `/dev/nvidia*`，见坑集）
2. 跑 `install.sh`（脚本内有 37 处 sudo，建议以 root 环境执行：
   `sudo -S env HOME=$HOME PATH=...:$HOME/.cargo/bin RUSTUP_HOME=$HOME/.rustup CARGO_HOME=$HOME/.cargo bash ./install.sh`）
3. **模块参数**：默认 `ga10x_gsp_rm=580` 会找 `bootloader-580.bin` → `-ENOENT` → GSP boot 失败。
   写 `/etc/modprobe.d/nvdriver.conf`：

   ```
   options nvidia_rs uvm_sysfs_compat=1 runtime_engines=1 pci_target=* ga10x_gsp_rm=620
   ```

4. **Blackwell 固件要自己提取**（620.85.02 的包不带现成的）：

   ```sh
   sh NVIDIA-Linux-x86_64-620.85.02.run -x --target <一个不存在的目录>   # 解包
   # 得到 kernel-open/nvidia/nv-kernel.o_binary，然后：
   python3 tools/extract_gsp_boot_ucode.py --rm-object <该文件> \
       --chip gb202 --suffix 620.85.02 --out-dir /lib/firmware/nvidia
   # 产出 /lib/firmware/nvidia/gb202/gsp/{bootloader,fmc}-620.85.02.bin
   ```

   （`gsp_ga10x.bin` / `ucodes_ga10x.bin` 在 `/lib/firmware/nvidia/620.85.02/` 已存在。）

5. 重载模块 → GSP-RM up。

## RTX 5060（10de:2f06）设备表补丁

5070 Ti 开箱即认；5060 的 probe 返回 `-19`（-ENODEV），因为：

- `hardware::product()` 查不到 `0x2f06`（product-matrix 无此行）
- `CHIPS` 没有 `(arch 27, impl 10)` 元组（boot42 解出 arch27/impl10；表内 arch-27 只有 impl {2,3,5,6,7,11,12}）

**本地 workaround**（直接改生成物 `src/nvidia/src/hardware/generated.rs`，不可提交上游；
正规流程见上游 [issue #1764](https://github.com/nvdriver/nvdriver/issues/1764) 的讨论）：

- 加 `Product { device: 0x2f06, name: "NVIDIA GeForce RTX 5060", route: Route::OpenOnly }`，PRODUCTS 1129→1130
- **重算 `PRODUCT_INDEX`**：`product()` 用 `partition_point` 对该数组二分，数组必须按 device 有序；
  插行不重排索引照样识别不了
- 加 `ChipTuple { architecture: 27, implementation: 10, soc: 0 }`，CHIPS 113→114
  （kernel 侧 probe 有 chip admission 关：CHIPS 查无对应元组返回 `-95`/ENOTSUP）
- 重编 → `install -m 0644 kernel-open/nvidia_rs.ko /lib/modules/$(uname -r)/updates/nvdriver/` → `depmod -a` → 重载

之后两张卡 `nvidia-smi` 都认：5070 Ti 16303 MiB / 5060 8151 MiB。

## 持久化

- `/etc/modprobe.d/nvdriver.conf`：blacklist stock nvidia、`alias char-major-195-* nvidia_rs`、上面的 options
- `/etc/modules-load.d/nvdriver.conf`：只两行 `nvidia_rs`、`nvidia_rs_uvm_bridge`
  （**不要** `nvidia_rs_drm` / `nvidia_rs_modeset`——加载即 gnome-shell SEGV，桌面在 DG1 上不需要）
- `nvdriver-devnodes.service` enabled（把 `/dev/nvidia*` bind 到 nvidia-rs 节点）
- **dracut initrd**：Ubuntu 26.10 用 dracut；`/etc/dracut.conf.d/99-nvidia.conf` 加
  `install_items+=" /lib/firmware/nvidia/gb202/gsp/bootloader-620.85.02.bin /lib/firmware/nvidia/gb202/gsp/fmc-620.85.02.bin "`，
  然后 `update-initramfs -u`。改 modules-load.d / modprobe.d 后都要重建 initrd（旧 initrd 曾导致开机重新加载 drm/modeset + 缺固件）
- GRUB：`iommu=pt`（P2P 的前提，见 [02-p2p.md](02-p2p.md)）

## 验证

```sh
nvidia-smi -L                                    # 两张卡
cat /sys/module/nvidia_rs/parameters/ga10x_gsp_rm  # 620
lsmod | grep nvidia                              # 只应有 nvidia_rs + nvidia_rs_uvm_bridge
```

## 维护与回滚

- **内核升级 = 失联**：模块未注册 DKMS。升级后需重走：`make modules` → install ko → `depmod -a` → 重建 initrd
- **NVIDIA 驱动升级**：libcuda 变化后 P2P 补丁副本要重做（见 02）
- 回滚：仓库内 `./uninstall.sh` + 重启；stock 620.85.02 `.run` 安装包留底即可恢复