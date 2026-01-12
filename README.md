## 本地环境配置

首先创建一个空的 img 文件作为我们的系统盘，之后我们的操作都会在这里面进行:
```bash
dd if=/dev/zero of=disk.img bs=1G count=15 status=progress
fdisk disk.img
```
键盘输入 n 创建新分区，使用默认选项，使用 w 写入分区表。
之后挂载并格式化新分区：
```bash
sudo losetup --show -fP disk.img
sudo mkfs.ext4 /dev/loop0p1
sudo mkdir -v /mnt/lfs
sudo mount /dev/loop0p1 /mnt/lfs
```

接下来的流程可以直接从 LFS 文档的 [4. Final Preparations](https://www.linuxfromscratch.org/lfs/view/systemd/chapter04/introduction.html) 开始，由于我们的目标平台是 RISC-V，有以下需要注意的点：

## 安装过程中需要注意的点
在 [4.4. Setting Up the Environment](https://www.linuxfromscratch.org/lfs/view/development/chapter04/settingenvironment.html) 一章中，作者将 `LFS_TGT` 变量设为了 `$(uname -m)-lfs-linux-gnu`，由于我们是为 RISC-V 为目标构建，那么需要手动将 `LFS_TGT` 设置为 `riscv64-lfs-linux-gnu`。

在 [5.4. Linux-6.17.9 API Headers](https://www.linuxfromscratch.org/lfs/view/development/chapter05/linux-headers.html) 一章中，原书因构建目标与主机一致，所以直接运行了 `make headers`，这里我们需要手动设置环境变量 `ARCH=riscv` 来指定架构。

目前 QEMU 在运行 Glibc 2.42 时存在兼容性问题：
Missing support for termios2 required on some architectures after glibc 2.42 upgrade
相关问题见：
https://gitlab.com/qemu-project/qemu/-/issues/3065

因此需要使用应用了以下补丁的 QEMU：
https://github.com/qemu/qemu/compare/v10.1.2...dramforever:qemu:add-termios2

在 [7.4. Entering the Chroot Environment](https://www.linuxfromscratch.org/lfs/view/systemd/chapter07/chroot.html) 之前，需要确保本地的 riscv64 binfmt 可用，可以这样检查：
```bash
systemctl status systemd-binfmt.service # 检查服务是否正常启动
cat /proc/sys/fs/binfmt_misc/qemu-riscv64 | head -1 # 检查是否为 enabled，对应的 interpreter 是否存在
```

在编译部分包，如  [Flex-2.6.4](https://linuxfromscratch.org/lfs/view/systemd/chapter08/flex.html) 时，可能遇到下面的问题：
```
configure: error: cannot guess build type; you must specify one
```

这时候只需要手动指定 `build` 参数即可：`--build=riscv64-unknown-linux-gnu`。

## 完成系统编译之后
完成系统编译之后，就可进入到 BLFS（Beyond Linux From Scratch）的流程，可参考https://linuxfromscratch.org/blfs/。

这里推荐先编译 [make-ca](https://linuxfromscratch.org/blfs/view/systemd/postlfs/make-ca.html) 及其依赖，不然使用 [curl](https://linuxfromscratch.org/blfs/view/systemd/basicnet/curl.html) 访问带有 https 的网站时会报错找不到根证书。

这里我自行编译了 [dhcpcd](https://linuxfromscratch.org/blfs/view/systemd/basicnet/dhcpcd.html)、[net-tools](https://linuxfromscratch.org/blfs/view/systemd/basicnet/net-tools.html)、[curl](https://linuxfromscratch.org/blfs/view/systemd/basicnet/curl.html) 以满足最基本的网络测试需求。

同时还编译了 [cmake](https://linuxfromscratch.org/blfs/view/systemd/general/cmake.html)、[git](https://linuxfromscratch.org/blfs/view/systemd/general/git.html) 以满足编译 `fastfetch` 的需求。

## 为 QEMU 编译内核
进入 Linux 内核目录中，先生成基础配置文件：
```bash
# 把 CROSS_COMPILE 换为你操作系统上的 riscv64 编译器
export ARCH=riscv
export CROSS_COMPILE=riscv64-aosc-linux-gnu-
make defconfig
```

将使用 [默认的配置](https://github.com/torvalds/linux/blob/master/arch/riscv/configs/defconfig) 生成 `.config` 文件，可使用 `make menuconfig` 对配置进行修改。

然后可以直接使用 `make` 指令编译：
```
make -j$(nproc)
```

编译后将内核移动至硬盘的目录下，使用 qemu-system 启动：
```
cp linux-6.17.8/arch/riscv/boot/Image lfs-riscv && cd lfs-riscv

qemu-system-riscv64 \
  -machine virt \
  -m 1G \
  -kernel Image \
  -append "root=/dev/vda1 rw console=ttyS0 init=/sbin/init" \
  -drive file=disk.img,format=raw,id=hd,if=none \
  -device virtio-blk-device,drive=hd \
  -nographic
```

QEMU 将使用内建的 OpenSBI 引导内核启动。

## 给虚拟机连接网络
需要确保系统内已有 [iproute2](https://linuxfromscratch.org/lfs/view/systemd/chapter08/iproute2.html) 跟 [dhcpcd](https://linuxfromscratch.org/blfs/view/systemd/basicnet/dhcpcd.html)：
只需要给启动指令加上 netdev 即可：
```bash
qemu-system-riscv64 \                               
  -machine virt \
  -m 1G \
  -kernel Image \
  -append "root=/dev/vda1 rw console=ttyS0 init=/sbin/init" \
  -drive file=disk.img,format=raw,id=hd,if=none \
  -device virtio-blk-device,drive=hd \
  -netdev user,id=net0 \
  -device virtio-net-device,netdev=net0 \
  -nographic
```

使用 `ip a` 可见网卡后，启动并通过 dhcpcd 获取 IP：
```bash
$ ip link set eth0 up
$ dhcpcd eth0
```

之后可通过 `curl` 测试网络请求：
```
curl baidu.com
<a href="http://www.baidu.com/">Moved Permanently</a>.
```
