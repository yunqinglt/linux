# Nordic S3 · Gigabyte B660I AORUS PRO DDR4

**Board-specific Linux 7.2.11 configuration, not a general B660 fix.** This branch
adds an x86 defconfig and optional Arch Linux packaging. It does not patch the
driver sources or change upstream defaults. For the upstream guide see [README](README).

这是针对 **技嘉 B660I AORUS PRO DDR4、BIOS F34** 的个人配置。基于 Linux stable
[`v7.2.11`](https://github.com/gregkh/linux/commit/a2de78ee6ed8bf8cd99d177c74865a6e8c3cb6ea)，
不是持续跟踪安全更新的发行版内核。`master` 保留上游主线，主板配置在 `b660i-s3`。

## 实测范围与取舍

测试机为 i9-12900K，UHD 770 / i915 输出，Tesla V100 计算，NVMe + ext4，Arch Linux。
普通桌面 S3 曾黑屏且无法唤醒。保留 NVIDIA 和 `pinctrl_alderlake`，同时排除
`intel_lpss_pci`、`intel_lpss` 和 `idma64` 后，桌面可用 `systemctl suspend` 进入
ACPI S3，风扇停转，机箱电源键可唤醒。没有修改 BIOS 或强制关闭温控。
这是组合规避方案，不能证明单个驱动存在缺陷。S4 只在虚拟机中验证，未验证这台机器的 S4。

**禁用 LPSS 会失去相关 I²C 控制器。** 测试机的六路控制器没有在用的外设；其他机器可能因此失去
触控板、传感器或音频等设备。完整配置还限制为 32 个逻辑 CPU，裁剪了显卡、存储等驱动。
不要把它当作通用内核。请保留可启动的原内核、initramfs 和救援菜单，先确认硬件匹配。

## 两种配置方式（任选一种）

在本分支独立的干净工作树中操作；以下命令会改写 `.config`。完整配置见
[`b660i_s3_defconfig`](arch/x86/configs/b660i_s3_defconfig)。使用空的 `LOCALVERSION` 避免 Git 工作树额外追加 `+`。

```sh
make LOCALVERSION= b660i_s3_defconfig
make -s LOCALVERSION= kernelrelease  # 7.2.11-nordic-s3
make LOCALVERSION= -j4 bzImage modules
```

若只想保留自己的硬件配置并尝试 LPSS 规避，先在单独的源码树放好自己的 `.config`，再合并
[`b660i_lpss.config`](arch/x86/configs/b660i_lpss.config)。这不会设置版本后缀、启动参数或 systemd。

```sh
make olddefconfig
make b660i_lpss.config
grep -E 'MFD_INTEL_LPSS|INTEL_IDMA64|PINCTRL_ALDERLAKE' .config
```

若 LPSS 或 IDMA64 仍为 `y` / `m`，其他选项可能强制选中了它们；先检查依赖，不要继续安装。
保留 `PINCTRL_ALDERLAKE`。在其他内核版本上需要重新审核配置和驱动依赖。

## Arch Linux 可选打包

在新克隆的本分支中，以普通用户运行以下命令。需要 `base-devel`，以及
[`PKGBUILD`](b660i/PKGBUILD) 所列的构建依赖。它从仓库根目录原地编译完整配置，
不是独立下载源码的 AUR 包，不要只复制 `PKGBUILD`，也不要对自己的定制 `.config` 运行它。

```sh
cd b660i
JOBS=4 makepkg
```

生成 `linux-b660-s3` 与 `linux-b660-s3-headers`，不会自动安装或改写引导器。安装两包后检查
`dkms status`、`/boot/vmlinuz-linux-b660-s3` 和 `/boot/initramfs-linux-b660-s3.img`。
NVIDIA、it87 DKMS 和微码需单独提供。不要覆盖同名的在用内核。

[`nordic-s3.grub`](b660i/nordic-s3.grub) 是菜单示例，假设 GPT、ext4 根分区内的 `/boot`、Intel 微码和 GRUB。
将两处 `@ROOT_UUID@` 替换为目标机器的根文件系统 UUID，按实际磁盘、加密和引导布局调整，
将新项作为额外选项加入已有菜单，保留救援入口。先做语法检查和手动启动验证，再考虑设为默认。

实测保留 `mem_sleep_default=deep pm_async=off`。菜单中的 `systemd.wants=nordic-s3.service`
只在内核版本和命令行同时匹配时让服务写入临时的 `/run/systemd/sleep.conf.d/90-nordic-s3.conf`。
不全局启用服务，不自动进入睡眠。版本变更时需同步检查服务条件和打包脚本。

## 验收与回退

1. 检查 `uname -r`、`cat /sys/power/mem_sleep`（应为 `s2idle [deep]`），使用配套服务时检查
   `systemctl is-active nordic-s3.service`。确认显示、输入、网络、存储和温控均正常。
2. 保存工作并停止计算和写盘任务；真实挂起可能卡死。在本地执行 `systemctl suspend`，约 20 秒后短按机箱电源键。
3. 用 `journalctl -b -k -g 'suspend entry|Low-level resume|Waking up from system sleep state|suspend exit'`
   检查实际进入 `deep` 并从 S3 恢复。检查 `/sys/power/suspend_stats/` 和外设状态。
4. 异常时启动原内核，移除新增菜单后再卸载两包。不要在运行该内核时删除它。
