# 分区与文件系统

!!! note "主要作者"

    [@taoky][taoky]、[@iBug][iBug]、[@stevapple][stevapple]、[@Integral-Tech][Integral-Tech]

!!! success "本文已完成"

## 相关概念 {#concepts}

块设备

:   常见的磁盘设备的读写均以块（而不是字节）为单位，因此在 Linux 中，设备文件分为块设备和字符设备两种。

    可以使用 `lsblk` 命令查看系统中的块设备。一个桌面系统的例子如下：

    ```text
    NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
    nvme0n1     259:0    0  1.9T  0 disk 
    ├─nvme0n1p1 259:1    0  260M  0 part 
    ├─nvme0n1p2 259:2    0   56G  0 part [SWAP]
    └─nvme0n1p3 259:3    0  1.8T  0 part /var/lib/docker/btrfs
                                         /var
                                         /tmp
                                         /opt
                                         /home
                                         /
    ```

分区表

:   一个块设备上可以有一个或多个分区，而分区表则记录了分区的信息，常见的分区表有 MBR 和 GPT 两种格式。

    可以使用 `fdisk` 查看块设备的分区表，例如：

    ```console
    $ sudo fdisk -l /dev/nvme0n1
    Disk /dev/nvme0n1: 1.86 TiB, 2048408248320 bytes, 4000797360 sectors
    Disk model: INTEL SSDPEKNU020TZ                     
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: gpt
    Disk identifier: BAF03C52-854E-41AD-9C42-6DD5C0E9F156

    Device             Start        End    Sectors  Size Type
    /dev/nvme0n1p1      2048     534527     532480  260M EFI System
    /dev/nvme0n1p2    534528  117975039  117440512   56G Linux swap
    /dev/nvme0n1p3 117975040 4000796671 3882821632  1.8T Linux filesystem
    ```

    可以看到，该块设备使用了 GPT 分区表，有三个分区。

文件系统

:   每个分区需要被格式化成某种文件系统后，才能存储文件。

## 块设备命名规则 {#blk-dev-naming}

块设备名的前缀指定了操作块设备时使用的驱动子系统。

### SCSI {#scsi}

支持 SCSI 命令（SCSI、SAS、UASP）、ATA（PATA、SATA）的存储设备和 USB 大容量存储设备，比如固态硬盘、SATA 接口的机械硬盘和 U 盘，均由 SCSI 驱动子系统处理。
这些设备的命名以 `sd` 开头，之后是一个从 `a` 开始的小写字母，`a` 表示第一个发现的设备，`b` 表示第二个发现的设备，以此类推。

例如：

- `/dev/sda` - 设备 `a`，第一个发现的设备。

- `/dev/sde` - 设备 `e`，第五个发现的设备。

### NVMe {#nvme}

使用 NVMe 协议的设备，比如 NVMe 固态硬盘，名称以 `nvme` 开头。
之后是一个从 `0` 开始的数字，表示设备控制器（Controller）号。
`nvme0` 表示第一个发现的 NVMe 控制器，`nvme1` 表示第二个发现的，以此类推。
然后是字母 `n` 和一个从 `1` 开始的数字，表示控制器上的命名空间（Namespace）。
比如 `nvme0n1` 表示第一个控制器上的第一个命名空间，`nvme0n2` 表示第一个控制器上的第二个命名空间，以此类推。

例如：

- `/dev/nvme0n1` - 控制器 `0` 上的命名空间 `1`，第一个控制器上的第一个命名空间。
- `/dev/nvme2n5` - 控制器 `2` 上的命名空间 `5`，第三个控制器上的第五个命名空间。

!!! note "命名空间（Namespace）" {#namespace}

    命名空间是 NVMe 用于保存用户数据的结构。一个 NVMe 控制器可以包含多个命名空间。目前，大多数 NVMe 固态硬盘都只有一个命名空间，但在虚拟化、安全等领域需要使用多个命名空间。

### MMC {#mmc}

SD 卡、多媒体存储卡（MMC 卡）和 eMMC 存储设备由 `mmc` 驱动处理。这些设备的名称以 `mmcblk` 开头，之后是一个从 `0` 开始的数字表示设备号。
比如 `mmcblk0` 表示第一个发现的设备，`mmcblk1` 表示第二个发现的设备，以此类推。

例如：

- `/dev/mmcblk0` - 设备 `0`，第一个发现的设备。
- `/dev/mmcblk4` - 设备 `4`，第五个发现的设备。

!!! note "注意" {#usb-sd-card-device-naming}

    如果 SD/MMC 读卡器使用 USB 接口，则对应的块设备将由 [SCSI 驱动子系统](#scsi)处理，并遵循其命名规则。

### SCSI 光盘驱动器 {#scsi-optical}

通过 SCSI 驱动子系统支持的接口连接的光盘驱动器，其名称以 `sr` 开头。之后是一个从 `0` 开始的数字，表示设备号。比如 `sr0` 表示第一个发现的设备，`sr1` 表示第二个发现的设备，以此类推。
udev 也提供到 `/dev/sr0` 的软链接，名为 `/dev/cdrom`。软链接的名称 `/dev/cdrom` 与驱动器支持的光盘类型和插入的介质无关。

例如：

- `/dev/sr0` - 光盘驱动器 `0`，第一个发现的光盘驱动器。
- `/dev/sr4` - 光盘驱动器 `4`，第五个发现的光盘驱动器。
- `/dev/cdrom` - 到 `/dev/sr0` 的符号链接。

### VirtIO 块设备（虚拟磁盘） {#virtio}

VirtIO 块设备的名称以 `vd` 开头。之后是一个从 `a` 开始的小写字母，`a` 表示第一个发现的设备（`vda`），b 表示第二个发现的设备（`vdb`），以此类推。

例如：

- `/dev/vda` - 设备 `a`，第一个发现的设备。
- `/dev/vde` - 设备 `e`，第五个发现的设备。

### 分区 {#device-partitions}

将驱动器设备名与对应的分区编号（从 1 开始）组合起来，就得到了分区设备名。
对于设备名以数字结尾的驱动器，需要用字母 `p` 分隔驱动器名和分区编号。

例如：

- `/dev/sda1` - `/dev/sda` 上的分区 `1`。
- `/dev/nvme2n5p3` - `/dev/nvme2n5` 上的分区 `3`。
- `/dev/mmcblk3p4` - `/dev/mmcblk3` 上的分区 `4`。
- `/dev/vda1` - `/dev/vda` 上的分区 `1`。
- `/dev/loop0p2` - `/dev/loop0` 上的分区 `2`。

## 本地回环 {#loop}

Linux 支持「本地回环设备」，支持挂载一个文件作为块设备使用，类似于「虚拟光驱」类软件。
因此，可以通过本地回环的方式，在不购买新硬件的情况下进行一些磁盘相关的实验。

!!! note "本地回环与容器" {#loop-devices-in-containers}

    Linux 目前不支持设备命名空间（隔离），因此如果需要在容器环境内对本地回环进行挂载等操作，需要特权容器，并且为 root 权限。
    Linux 内核开发中曾有过允许非特权用户挂载本地回环的讨论（[loopfs LWN](https://lwn.net/Articles/819625/)），
    但是由于安全性问题（内核文件系统开发时假设挂载的内容不会被恶意构造，而提供相关支持会破坏这样的假设），未进入主线。

    这也是 Vlab 不支持本地回环的原因。

可以使用 `mount` 命令挂载文件到本地回环。最常见的用途是挂载一个 ISO 文件：

```console
$ sudo mount -o loop ./debian-12.4.0-amd64-DVD-1.iso /media/iso
$ cd /media/iso
$ ls
boot/  debian@  doc/  firmware/  install.amd/  md5sum.txt  pool/        README.mirrors.html  README.source
css/   dists/   EFI/  install/   isolinux/     pics/       README.html  README.mirrors.txt   README.txt
$ cd
$ sudo umount /media/iso
```

但是有的时候，我们需要挂载测试磁盘镜像中的某个分区，此时使用 `mount` 就会麻烦很多——需要计算对应的偏移量。
此时可以使用 `kpartx` 命令，它会自动识别磁盘镜像中的分区，并创建对应的回环设备：

```console
$ fdisk -l ./root.img
Disk ./root.img: 5 GiB, 5368709120 bytes, 10485760 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 9E89351F-1674-4BA6-9FA3-D063E7C028E0

Device       Start      End Sectors  Size Type
./root.img1   2048   499711  497664  243M EFI System
./root.img2 499712 10483711 9984000  4.8G Linux filesystem
$ sudo kpartx -av ./root.img
add map loop0p1 (254:0): 0 497664 linear 7:0 2048
add map loop0p2 (254:1): 0 9984000 linear 7:0 499712
$ ls -l /dev/mapper/loop0p*
lrwxrwxrwx 1 root root 7 Feb 10 17:22 /dev/mapper/loop0p1 -> ../dm-0
lrwxrwxrwx 1 root root 7 Feb 10 17:22 /dev/mapper/loop0p2 -> ../dm-1
$ sudo mount /dev/mapper/loop0p2 /media/root
$ ls /media/root
...
$ sudo umount /media/root
$ sudo kpartx -dv ./root.img
del devmap : loop0p1
del devmap : loop0p2
loop deleted : /dev/loop0
```

系统的本地回环信息可以使用 `losetup` 命令查看。该命令也可以管理本地回环设备：

```console
$ sudo kpartx -av ./root.img
...
$ sudo losetup -a
/dev/loop0: [0028]:18723300 (/home/username/tmp/root.img)
$ sudo losetup -D
$ sudo losetup -a  # 正在使用的设备不会被立刻删除
/dev/loop0: [0028]:18723300 (/home/username/tmp/root.img)
$ sudo losetup --partscan --find ./root2.img  # partscan 用于自动识别分区，find 用于自动分配本地回环设备
$ # 也可以自己指定本地回环设备路径
$ sudo losetup -a
/dev/loop1: [0028]:18789360 (/home/username/tmp/root2.img)
/dev/loop0: [0028]:18723300 (/home/username/tmp/root.img)
$ ls -lha /dev/loop1*  # 该镜像中包含的两个分区自动识别为了 loop1p1 和 loop1p2
brw-rw---- 1 root disk   7, 1 Feb 10 17:30 /dev/loop1
brw-rw---- 1 root disk 259, 4 Feb 10 17:30 /dev/loop1p1
brw-rw---- 1 root disk 259, 5 Feb 10 17:30 /dev/loop1p2
$ sudo losetup -d /dev/loop1
$ sudo losetup -a
/dev/loop0: [0028]:18723300 (/home/username/tmp/root.img)
$ sudo kpax -dv ./root.img  # 清理现场
$ sudo losetup -a
```

## 分区表 {#partition}

以下介绍 MBR 与 GPT 分区表。

MBR（Master Boot Record）分区表是早期的分区表格式，在存储分区信息的同时，还负责系统的启动。
MBR 信息存储在磁盘的第一个扇区[^sector]（512 字节[^sector-size]），其中用于引导的代码位于最开头，占据 440 字节（BIOS 在启动会加载代码，并且跳转）；
提供给分区信息的空间只有 64 个字节。由于每个分区需要 16 字节的信息，因此 MBR 分区表最多支持 4 个主分区。
为了让磁盘支持更多分区，出现了扩展分区的概念。
扩展分区是一个特殊的主分区，可以划分为多个逻辑分区。受到设计限制，MBR 仅支持最大 2 TiB 的磁盘。

而 GPT（GUID Partition Table）分区表是新一代的分区表格式，不再存储引导信息，并且支持更多的分区、更大的磁盘。
目前除非极其老旧的系统，都使用 GPT 分区表。GPT 分区表在最开头存储了一份「保护性 MBR」（Protective MBR），用于防止不认识 GPT 的旧系统和软件对磁盘误操作，
同时分区表信息在磁盘最后有一份备份，以减小损坏风险。

!!! note "那 GPT 的磁盘怎么开机呢？" {#gpt-boot}

    对于使用传统 BIOS 的机器，GPT 开头的保护性 MBR 仍然可以存储引导代码。不过，目前的主流是使用 UEFI，不再需要在扇区里存储引导代码，
    而是有一个专门的 EFI 系统分区（必须格式化为 FAT32），用来存储引导程序与其他信息。

    以下展示一个 EFI 系统分区的例子：

    ```console
    $ sudo mount /dev/disk/by-uuid/0E62-46C6 /efi
    $ mount | grep efi
    ...
    /dev/nvme0n1p1 on /efi type vfat (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro)
    $ sudo tree /efi
    /efi/
    ├── $RECYCLE.BIN
    │   └── desktop.ini
    ├── BOOT
    │   └── BOOT.SDI
    ├── EFI
    │   ├── arch
    │   │   ├── fw
    │   │   └── fwupdx64.efi
    │   ├── Boot
    │   │   ├── bootx64.efi
    │   │   ├── LenovoBT.EFI
    │   │   ├── License.txt
    │   │   └── ReadMe.txt
    │   ├── GRUB
    │   │   └── grubx64.efi
    │   └── Linux
    └── System Volume Information
        ├── IndexerVolumeGuid
        └── WPSettings.dat

    10 directories, 10 files
    ```

    这里 `efi` 后缀的文件就是 UEFI 会选择的启动引导程序，一般可以在启动时按下 F12 或者其他快捷键选择启动的设备或 EFI 文件。

!!! tip "/efi" {#efi}

    在 systemd 的[文件系统层次结构标准 (FHS) 扩展](https://www.freedesktop.org/software/systemd/man/latest/file-hierarchy.html) 中，
    如果 `/boot` 独立于 EFI 系统分区 (ESP)，则后者挂载点为 `/efi`。

    过去 EFI 分区挂载点通常为 `/boot/efi`，现在已不推荐使用[^esp-mountpoint]。

### 实验操作展示 {#partition-exp}

我们可以使用诸如 `fdisk`, `parted` 等工具对分区表进行操作。对于图形界面用户，`gparted` 是一个不错的选择。

首先创建一个空文件：

```shell
truncate -s 8G test.img
```

!!! note "稀疏文件" {#sparse-file}

    这里我们创建了「稀疏文件」（Sparse file）。尽管文件大小是 8G，但是实际上只占用了很少的磁盘空间。可以以此验证：

    ```console
    $ du -h test.img
    0	test.img
    $ du -h --apparent-size test.img
    8G	test.img
    ```

之后我们就可以直接操作这个文件，而不用担心破坏真实的磁盘。

```shell
fdisk test.img
# 或者
parted test.img
```

以下的例子会创建一个 256M 的 EFI 分区，一个 1G 的 swap 分区，剩下的空间作为根文件系统的分区。

/// tip | 什么是 swap？
    attrs: {id: swap}

Swap（交换）分区是 Linux 虚拟内存管理的一部分。当物理内存不足时，系统会将一部分内存「交换」到 swap 分区中，以腾出物理内存的空间。在系统休眠（hibernate）的时候，物理内存中的所有数据也都会写入到 swap 中。Swap 也可以实现为文件的形式。

需要注意的是，这一项功能在 Windows 下被称为「虚拟内存」，但是从操作系统的角度来说，这种用语是不正确的。「虚拟内存」实际上指代这样一种机制：程序看到的虚拟内存地址和实际的物理地址是不一样的，由操作系统和硬件的映射机制进行关联。程序看到的连续的地址可能在物理上不是连续的，甚至有可能不在物理内存，而是在外部存储（swap）中。这样的话，程序在使用内存时就不需要考虑可能访问到其他程序内存的问题，同时这也允许操作系统更加灵活地管理内存（因为不再需要严格保证内存的连续性要求）。

有关 Swap 的更多内容，可参考[问题调试中的「Swap、Zram 与 Zswap」部分](../debug.md#swap-zram-zswap)。
///

??? note "fdisk 操作示例" {#fdisk-partition-example}

    fdisk 默认使用 MBR 分区表，如果需要使用 GPT 分区表，需要使用 `g` 命令。
    在创建分区时，按回车使用默认参数。设置分区末尾位置时，可以使用 `+` 表示相对于当前位置的偏移量（即分区大小），或者使用 `-` 表示相对于磁盘末尾的偏移量（即在尾部留出多少空间）。

    最后使用 `w` 命令写入分区表。如果不想实际写入到磁盘，可以使用 `q` 退出而不保存。
    更多信息可以使用 `m` 命令查看帮助。

    ```console
    $ fdisk test.img
    Welcome to fdisk (util-linux 2.39.3).
    Changes will remain in memory only, until you decide to write them.
    Be careful before using the write command.

    Device does not contain a recognized partition table.
    Created a new DOS (MBR) disklabel with disk identifier 0xb7358160.

    Command (m for help): g
    Created a new GPT disklabel (GUID: E19C12C2-CAB9-4A9A-88D5-2F389F7B4452).

    Command (m for help): n
    Partition number (1-128, default 1): 
    First sector (2048-16777182, default 2048): 
    Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-16777182, default 16775167): +256M

    Created a new partition 1 of type 'Linux filesystem' and of size 256 MiB.

    Command (m for help): n
    Partition number (2-128, default 2): 
    First sector (526336-16777182, default 526336): 
    Last sector, +/-sectors or +/-size{K,M,G,T,P} (526336-16777182, default 16775167): +1G

    Created a new partition 2 of type 'Linux filesystem' and of size 1 GiB.

    Command (m for help): n
    Partition number (3-128, default 3): 
    First sector (2623488-16777182, default 2623488): 
    Last sector, +/-sectors or +/-size{K,M,G,T,P} (2623488-16777182, default 16775167): 

    Created a new partition 3 of type 'Linux filesystem' and of size 6.7 GiB.

    Command (m for help): t
    Partition number (1-3, default 3): 1
    Partition type or alias (type L to list all): L
    （省略）
    Partition type or alias (type L to list all): 1

    Changed type of partition 'Linux filesystem' to 'EFI System'.

    Command (m for help): t
    Partition number (1-3, default 3): 2
    Partition type or alias (type L to list all): 19

    Changed type of partition 'Linux filesystem' to 'Linux swap'.

    Command (m for help): p
    Disk test.img: 8 GiB, 8589934592 bytes, 16777216 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: gpt
    Disk identifier: E19C12C2-CAB9-4A9A-88D5-2F389F7B4452

    Device       Start      End  Sectors  Size Type
    test.img1     2048   526335   524288  256M EFI System
    test.img2   526336  2623487  2097152    1G Linux swap
    test.img3  2623488 16775167 14151680  6.7G Linux filesystem

    Command (m for help): w
    The partition table has been altered.
    Syncing disks.
    ```

??? note "parted 操作示例" {#parted-partition-example}

    这里不推荐交互式使用 `parted`，因为其交互不如 `fdisk` 直观，并且**所有操作均为立刻写入**。但是 `parted` 在脚本中使用更加方便。
    parted 脚本的例子可以参考 [101strap 脚本](https://github.com/ustclug/101strap/blob/4d27f3dc86d9201f139e605e6fdaa595c25fb1ea/101strap_img#L46)。

    ```console
    $ parted -a optimal test.img  # 使用 optimal 参数，在创建新分区时使用最佳对齐
    WARNING: You are not superuser.  Watch out for permissions.
    GNU Parted 3.6
    Using /home/taoky/tmp/201/test.img
    Welcome to GNU Parted! Type 'help' to view a list of commands.
    (parted) mklabel gpt
    (parted) mkpart efi 0% 256M
    (parted) mkpart swap 256M 1289M
    (parted) mkpart rootfs 1289M 100%
    (parted) set 1 esp
    New state?  [on]/off?
    (parted) set 2 swap
    New state?  [on]/off?
    (parted) print
    Model:  (file)
    Disk /home/taoky/tmp/201/test.img: 8590MB
    Sector size (logical/physical): 512B/512B
    Partition Table: gpt
    Disk Flags: 

    Number  Start   End     Size    File system  Name    Flags
    1      1049kB  256MB   255MB                efi     boot, esp
    2      256MB   1289MB  1033MB               swap    swap
    3      1289MB  8589MB  7300MB               rootfs

    (parted) quit
    ```

在创建后，我们可以使用 `file` 和 `fdisk` 工具验证分区表的类型：

```console
$ file test.img  # MBR 只有一个分区，并且分区 ID 为 0xee，代表该磁盘镜像使用 GPT
test.img: DOS/MBR boot sector; partition 1 : ID=0xee, start-CHS (0x0,0,2), end-CHS (0x3ff,255,63), startsector 1, 16777215 sectors, extended partition table (last)
$ fdisk -l test.img
Disk test.img: 8 GiB, 8589934592 bytes, 16777216 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: E19C12C2-CAB9-4A9A-88D5-2F389F7B4452

Device       Start      End  Sectors  Size Type
test.img1     2048   526335   524288  256M EFI System
test.img2   526336  2623487  2097152    1G Linux swap
test.img3  2623488 16775167 14151680  6.7G Linux filesystem
```

如果对 GPT 的细节感兴趣，可以使用十六进制编辑器查看镜像内容，并与 GPT 标准对照。

??? note "分区对齐" {#partition-alignment}

    观察 fdisk 的输出可以发现一些有趣的地方：查找资料可以知道，GPT 分区表本身只需要 34 个扇区，但是上文中首个分区却从第 2048 个扇区开始。
    这是基于将分区与物理设备的扇区/访问边界「对齐」的考虑。

    在实践中我们一般采取 4K（8 个扇区）对齐，因此起始位置需要为 4K（8 个扇区）的整数倍。
    2048 个扇区即 1M，是现代版本 fdisk 的默认对齐粒度，可以应对未来的对齐需求，因此是一个合理且被普遍使用的选择。

!!! tip "`/dev/disk`" {#dev-disk}

    在 Linux 中，硬盘设备的设备文件名不是固定的，如果机器有多个硬盘，就可能发生重启前名为 `sda` 的设备重启之后变成了 `sdb` 
    的事情。Linux 的用户态设备管理器 udev 会在 `/dev/disk` 下根据不同分类方式，提供硬盘/分区到实际设备的软链接。
    其命名不会在重启后变化。一个例子如下：

    ```console
    $ tree /dev/disk/
    /dev/disk/
    ├── by-diskseq
    │   ├── 1 -> ../../nvme0n1
    │   ├── 1-part1 -> ../../nvme0n1p1
    │   ├── 1-part2 -> ../../nvme0n1p2
    │   └── 1-part3 -> ../../nvme0n1p3
    ├── by-id
    │   ├── nvme-eui.0000000001000000e4d25c8003505301 -> ../../nvme0n1
    │   ├── nvme-eui.0000000001000000e4d25c8003505301-part1 -> ../../nvme0n1p1
    │   ├── nvme-eui.0000000001000000e4d25c8003505301-part2 -> ../../nvme0n1p2
    │   ├── nvme-eui.0000000001000000e4d25c8003505301-part3 -> ../../nvme0n1p3
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C -> ../../nvme0n1
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C_1 -> ../../nvme0n1
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C_1-part1 -> ../../nvme0n1p1
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C_1-part2 -> ../../nvme0n1p2
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C_1-part3 -> ../../nvme0n1p3
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C-part1 -> ../../nvme0n1p1
    │   ├── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C-part2 -> ../../nvme0n1p2
    │   └── nvme-INTEL_SSDPEKNU020TZ_PHKA119600MK2P0C-part3 -> ../../nvme0n1p3
    ├── by-label
    │   └── SYSTEM -> ../../nvme0n1p1
    ├── by-partlabel
    │   └── EFI\x20system\x20partition -> ../../nvme0n1p1
    ├── by-partuuid
    │   ├── 370b0fef-f3fc-4378-a083-c520fc25ccc4 -> ../../nvme0n1p1
    │   ├── 4f2efc48-47e2-f145-828d-af8b385073fc -> ../../nvme0n1p3
    │   └── dd06687c-6b2a-5847-ae83-5c30c21f26cf -> ../../nvme0n1p2
    ├── by-path
    │   ├── pci-0000:02:00.0-nvme-1 -> ../../nvme0n1
    │   ├── pci-0000:02:00.0-nvme-1-part1 -> ../../nvme0n1p1
    │   ├── pci-0000:02:00.0-nvme-1-part2 -> ../../nvme0n1p2
    │   └── pci-0000:02:00.0-nvme-1-part3 -> ../../nvme0n1p3
    └── by-uuid
        ├── 0E62-46C6 -> ../../nvme0n1p1
        ├── 6c80c677-34e3-4380-8a0e-667a3d7f29e7 -> ../../nvme0n1p2
        └── f744de26-960b-4f60-ba3c-818d5b38c926 -> ../../nvme0n1p3

    8 directories, 28 files
    ```

    其中常见的目录有以下几项：

    by-label

    :   绝大部分文件系统都允许用户为其设置「标签」。Windows 用户可能会很熟悉这个特性，
    因为在「此电脑」中显示、设置的分区名称就是这里的 label。

    by-partlabel

    :   这个「标签」存储在 GPT 分区表中（而非文件系统中），不随着文件系统的改变而变化。

    by-uuid

    :   由文件系统提供的唯一标识符信息。可以注意到，这里 EFI 分区由于是 FAT32，因此它的 UUID 相比其他的短得多。

    by-partuuid

    :   由 GPT 分区表提供的唯一标识符信息。

    by-id

    :   根据设备的序列号等信息提供的软链接，分区则以 -partN 的形式提供。

    by-path

    :   根据系统 sysfs 提供的信息创建的软链接，例如这里的 `pci-0000:02:00.0-nvme-1` 对应了：

        ```console
        $ pwd
        /sys/block
        $ ls -lha
        total 0
        drwxr-xr-x  2 root root 0 Feb 29 15:58 ./
        dr-xr-xr-x 13 root root 0 Feb 29 15:58 ../
        lrwxrwxrwx  1 root root 0 Feb 27 18:24 nvme0n1 -> ../devices/pci0000:00/0000:00:06.0/0000:02:00.0/nvme/nvme0/nvme0n1/
        ```

    即使对于单硬盘的用户，这些信息也可能会在一些地方使用到（例如配置 GRUB 启动器的时候）。
    并且有必要小心文件系统的 label/uuid 与 GPT 分区表的 label/uuid 的区别：
    例如格式化为新文件系统后，文件系统的信息会被重置；而在虚拟化场景进行分区扩容后，GPT 分区表中对应的分区信息可能会被重置。

## 文件系统 {#filesystem}

下表给出了常见的文件系统。在某些操作系统上，一部分文件系统可以通过安装第三方软件的方式实现支持，但是可能存在额外的性能或可靠性问题。其中「CoW 文件系统」指代一类使用写时复制（Copy-on-Write）机制设计的文件系统，这类文件系统在写入数据时不会覆盖内容，而是在新的位置写入数据，然后更新元数据指向新的位置，这类文件系统绝大部分都支持诸如快照等功能。

| 文件系统                                              | Linux                                                          | macOS                                    | Windows                                            | 特点与备注                                                                                                                                                                                                                                                       |
| ----------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FAT32 (VFAT)                                          | :fontawesome-solid-check:{: .limegreen }                       | :fontawesome-solid-check:{: .limegreen } | :fontawesome-solid-check:{: .limegreen }           | 仅适用于 EFI 分区和部分情况下的 `/boot`，或不同操作系统交换文件的场合。不支持大于 4 GiB 的文件。                                                                                                                                                                 |
| exFAT                                                 | :fontawesome-solid-check:{: .limegreen } (Linux 5.4+)          | :fontawesome-solid-check:{: .limegreen } | :fontawesome-solid-check:{: .limegreen }           | 应仅用于不同操作系统交换文件。不支持日志。                                                                                                                                                                                                                       |
| [ext4](https://wiki.archlinux.org/title/Ext4)         | :fontawesome-solid-check:{: .limegreen }                       | :fontawesome-solid-xmark:{: .orangered } | :fontawesome-solid-xmark:{: .orangered }           | Linux 上最常见的文件系统。                                                                                                                                                                                                                                       |
| [XFS](https://wiki.archlinux.org/title/XFS)           | :fontawesome-solid-check:{: .limegreen }                       | :fontawesome-solid-xmark:{: .orangered } | :fontawesome-solid-xmark:{: .orangered }           | 适用于大文件、大容量的场合。无法随意缩小[^xfs_growfs]。                                                                                                                                                                                                          |
| ReiserFS                                              | :fontawesome-solid-check:{: .orangered } (Linux 2.4.1 ~ 6.12)  | :fontawesome-solid-xmark:{: .orangered } | :fontawesome-solid-xmark:{: .orangered }           | 适用于存储大量小文件的场合。由于内核最新主线已经移除支持，如有存储大量小文件需求，可能需要使用其他方案替代。                                                                                                                                                     |
| [Btrfs](https://wiki.archlinux.org/title/Btrfs)       | :fontawesome-solid-check:{: .limegreen }                       | :fontawesome-solid-xmark:{: .orangered } | :fontawesome-solid-xmark:{: .orangered }           | 内置于 Linux 内核的新一代的 CoW 文件系统，支持快照、透明压缩等高级功能。RAID 5/6 支持不稳定，也有对整体稳定性的争议。                                                                                                                                            |
| [Bcachefs](https://wiki.archlinux.org/title/Bcachefs) | :fontawesome-solid-check:{: .orangered } (Linux 6.7 ~ 6.17)    | :fontawesome-solid-xmark:{: .orangered } | :fontawesome-solid-xmark:{: .orangered }           | 基于 [Bcache](https://wiki.archlinux.org/title/Bcache) 的新一代 CoW 文件系统，旨在用更简洁的代码实现 Btrfs 和 ZFS 的功能，采用与 GPL 兼容的许可证。由于与内核社区协作方式的冲突，Bcachefs 在 Linux 6.17 中被标记为「外部维护」，并从下一个版本开始被移除出内核。 |
| [ZFS](https://wiki.archlinux.org/title/ZFS)           | :fontawesome-solid-check:{: .limegreen }（需要 kernel module） | :fontawesome-solid-xmark:{: .orangered } | :fontawesome-solid-check:{: .limegreen }[^zfs-win] | 起源于 Solaris 的 CoW 文件系统，适用于存储大量文件、需要高级功能的场合。需要额外的内存和 CPU 资源。                                                                                                                                                              |
| NTFS                                                  | :fontawesome-solid-check:{: .limegreen } (Linux 5.15+)         | 只读                                     | :fontawesome-solid-check:{: .limegreen }           | Windows 上最常见的文件系统。                                                                                                                                                                                                                                     |
| HFS+                                                  | 只读                                                           | :fontawesome-solid-check:{: .limegreen } | 只读，Bootcamp                                     | macOS 较早期版本最常见的文件系统。                                                                                                                                                                                                                               |
| APFS                                                  | :fontawesome-solid-xmark:{: .orangered }                       | :fontawesome-solid-check:{: .limegreen } | :fontawesome-solid-xmark:{: .orangered }           | macOS 较新版本的 CoW 文件系统。                                                                                                                                                                                                                                  |

此外，Linux 还支持用户态文件系统（FUSE）。FUSE 允许在不编写内核代码的情况下支持新的文件系统。

!!! comment "@taoky: 关于 ReiserFS" {#reiserfs}

    ReiserFS 其实有一个其他文件系统不能有效替代的优势：它是目前主线中唯一一个能够只使用几个 GB 的空间就能存储上千万个文件元数据的文件系统。
    （例如，对于一百九十万个只有几个字节的文件，Reiserfs 只需要 325MB，而对比之下，即使是「针对小文件优化」的 Btrfs 也需要接近 1GB。）
    这个场景在镜像站使用 [rsync-huai](https://github.com/tuna/rsync) 的时候就非常有用。
    @shankerwangmiao 的 patch 使得 rsync 服务器可以分离元数据和文件实际的数据——此时元数据就可以存储在 SSD 或者内存盘上，
    实际的文件存储在 HDD 上。由于 rsync 总是需要扫一遍文件来构建同步列表，因此这么做可以大大提升性能。

    如果 Hans Reiser 没有犯下杀妻之罪的话，ReiserFS（或者后继者 Reiser4）很可能会成为 ext4 的强有力竞争者。但是很可惜，历史是不能做「如果」的。
    虽然我有时候会想，如果我在 LKML 中讨论是否应该移除 ReiserFS 的时候，回复这样一个 use case，会不会有不同的结果？
    即使 ReiserFS 目前还没有解决 2038 问题，之后也总能有办法解决——大不了重新格式化一次。

    只是，对过去的事情做假设是没有意义的。至于 rsync-huai，可能得做一个基于数据库的版本，不过什么时候能够完成就不知道了。

以下将关注在 Linux 服务器端常见的场景。表格中指向 ArchWiki 的链接也可能有所帮助。

### ext4

ext4 是包括 Debian 和 Ubuntu 在内的众多发行版为系统分区（根文件系统）默认采用的文件系统格式。
如果没有特殊的需求，ext4 是一个不错的选择；即使有其他需求，也建议对系统分区使用 ext4。
ext4 最常见的问题之一是 inode 的数量限制。

!!! note "inode" {#inode}

    inode 是 Unix 文件系统中的一个重要概念，其包含了文件（文件系统对象）的元数据（如权限、大小、时间等），每个文件对应一个 inode，有一个在文件系统上唯一的 inode 号码。
    可以使用 `stat` 或 `ls -i` 查看文件的 inode 信息。

    ```console
    $ stat test
      File: test
      Size: 0         	Blocks: 0          IO Block: 4096   regular empty file
    Device: 0,28	Inode: 54475724    Links: 1
    Access: (0644/-rw-r--r--)  Uid: ( 1000/   username)   Gid: ( 1000/   username)
    Access: 2024-02-11 00:23:27.743633975 +0800
    Modify: 2024-02-11 00:23:27.743633975 +0800
    Change: 2024-02-11 00:23:27.743633975 +0800
     Birth: 2024-02-11 00:23:27.743633975 +0800
    ```

    这里 test 文件的 inode 号码则为 54475724。

在创建 ext4 文件系统时，会固定名为 "bytes-per-inode" 的参数，用于控制总的 inode 数量。默认情况下，硬盘上每有 16KB 的空间，就会保留一个 inode。
该参数无法在文件系统创建后更改。
因此，如果创建了大量小文件，可能会发现磁盘空间并没有用完，但是已经无法再创建新文件了。
此时如果扩充了文件系统的容量，那么 inode 的数量也会按比例增加。

除此之外，ext4 默认的 5% 保留空间也是常会遇到的问题。这一部分保留空间仅允许 root 用户使用，以在磁盘空间不足时仍保证 root 权限的进程能够正常运行。
但是对于现代的大容量磁盘来说，这一部分空间可能会浪费很多。可以使用 `tune2fs` 命令调整这一参数：

```shell
sudo tune2fs -m 1 /dev/sda1  # 将保留空间调整为 1%
```

### XFS

> ArchWiki: XFS is a high-performance journaling file system created by Silicon Graphics, Inc. XFS is particularly proficient at parallel IO due to its allocation group based design. This enables extreme scalability of IO threads, filesystem bandwidth, file and filesystem size when spanning multiple storage devices.

对于镜像站场景，XFS 是一个不错的选项，至少不需要去担心 inode 会不会用完的问题。

以下介绍 XFS 的特色功能：基于项目（Project）的配额（Quota）。
该功能可以实现文件夹大小统计，一个使用场景是：了解每个文件夹占用了多少空间，而不需要缓慢地遍历整个文件系统。
ext4 在较新的版本中也添加了类似的功能（之前仅支持基于用户或组的配额）。

```console
$ sudo truncate -s 8G xfs.img
$ sudo mkfs.xfs xfs.img
meta-data=xfs.img                isize=512    agcount=4, agsize=524288 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=1
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=1
data     =                       bsize=4096   blocks=2097152, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
$ sudo mount -o prjquota xfs.img /media/xfs  # 需要在挂载时启用项目配额功能
$ sudo mkdir /media/xfs/a /media/xfs/b /media/xfs/c
```

XFS 的项目配额功能配置位于 `/etc/projects` 与 `/etc/projid` 文件中。
其中 `/etc/projects` 存储路径与项目 ID 的映射，而 `/etc/projid` 存储项目 ID 与项目名称的映射。

对于上面创建的三个文件夹，我们可以编辑上述两个文件，分别创建配额：

```console
$ cat /etc/projects
1:/media/xfs/a
2:/media/xfs/b
3:/media/xfs/c
$ cat /etc/projid
a:1
b:2
c:3
```

然后初始化项目（如果文件夹中已经有大量文件，那么需要一段时间初始化）：

```console
$ sudo xfs_quota -x -c 'project -s a'
Setting up project a (path /media/xfs/a)...
Processed 1 (/etc/projects and cmdline) paths for project a with recursion depth infinite (-1).
$ sudo xfs_quota -x -c 'project -s b'
Setting up project b (path /media/xfs/b)...
Processed 1 (/etc/projects and cmdline) paths for project b with recursion depth infinite (-1).
$ sudo xfs_quota -x -c 'project -s c'
Setting up project c (path /media/xfs/c)...
Processed 1 (/etc/projects and cmdline) paths for project c with recursion depth infinite (-1).
```

之后我们可以尝试向这些文件夹中写入文件，然后使用 `xfs_quota` 命令查看配额使用情况。

```console
$ sudo cp /etc/os-release /media/xfs/a/
$ sudo xfs_quota -c 'df -h'
Filesystem     Size   Used  Avail Use% Pathname
/dev/loop4     7.9G 187.9M   7.8G   2% /media/xfs
/dev/loop4     7.9G     4K   7.8G   0% /media/xfs/a
/dev/loop4     7.9G      0   7.8G   0% /media/xfs/b
/dev/loop4     7.9G      0   7.8G   0% /media/xfs/c
/dev/nvme0n1p3
               1.8T   1.4T 400.9G  78% /
/dev/nvme0n1p3
               1.8T   1.4T 400.9G  78% /home
/dev/nvme0n1p3
               1.8T   1.4T 400.9G  78% /opt
/dev/nvme0n1p3
               1.8T   1.4T 400.9G  78% /tmp
/dev/nvme0n1p3
               1.8T   1.4T 400.9G  78% /var
/dev/nvme0n1p3
               1.8T   1.4T 400.9G  78% /var/lib/docker/btrfs
```

`xfs_quota` 的 `df` 也会输出其他文件系统的空间使用情况，忽略即可。

!!! note "引用复制" {#xfs-reflink}

    尽管不是 CoW 文件系统，XFS 也支持引用复制（reflink）功能。使用方法详见 [Btrfs 的引用复制一节](#btrfs-reflink)。

### Btrfs

尽管最开始背负着不稳定与性能不佳的批评，在许多年的开发后，Btrfs 的稳定性与性能有了很大的提升，并且一部分特性（如快照、透明压缩等）在很多场合都很有用。目前，Btrfs 主要用于桌面环境、家用 NAS（例如群晖）、部分场景下的服务器（Meta 在服务器上即大量使用 Btrfs）等场景。

!!! warning "使用 Btrfs 的设备需要正确实现写屏障（write barrier）" {#btrfs-write-barrier}

    Btrfs 作为 CoW 文件系统，每次提交事务都需要先写入新的数据和元数据树，向硬件设备发出 flush，确认落盘之后，再写入 superblock 指向新的树根。如果硬件设备说谎（确认了落盘但是实际上没有），那么在断电等情况后，Btrfs 会发现 superblock 引用的树还是老的，就会拒绝挂载；也有可能会出现读取到某个目录时，才发现事务版本不一致等情况，并且难以处理，很可能无法恢复完整的数据。

    如果遇到这种情况，可以先尝试使用 `ro,rescue=nologreplay` 只读挂载，使用 `ro,rescue=nologreplay,rescue=usebackuproot` 使用备用树根只读挂载，或者 `ro,rescue=all` 尽可能开启内核所有的救援选项挂载。如果可以挂载的话，立刻备份数据到其他盘上。如果即使只读也无法挂载，可以参考[紧急救援](#btrfs-rescue)部分的建议。

#### Subvolume {#btrfs-subvolume}

Subvolume 是 Btrfs 的一个重要概念，可以看作是 Btrfs 的「子文件系统」，类似于 [ZFS](./zfs.md) 的 dataset。与目录不同，Subvolume 是独立的，可以有自己的挂载点。同时 subvolume 共享同一个 Btrfs 文件系统的空间，不需要手动分配空间。

Subvolume 在 Btrfs 中的层次结构类似一棵树，其中每个 Btrfs 文件系统都有一个顶层（top-level）subvolume 作为树根，**其 ID 永远是 5（`subvolid=5`）**。

!!! tip "约定俗成的 subvolume 名称" {#subvolume-names}

    几乎所有支持在安装时由发行版安装器选择 Btrfs 的 Linux 发行版都不会创建 Btrfs 文件系统后就直接开始使用，而是会创建名为 `@` 的 subvolume 作为根文件系统，`@home` 作为 `/home` subvolume 等等。这种起名不是强制要求，但是许多工具都会做这样的假设。

    更多信息可参考 [Why the @ in Btrfs subvolume names](https://askubuntu.com/a/987116)。

尽管 top-level subvolume 也可以正常存储数据，但是即使不将创建的 Btrfs 分区安装 Linux，我们仍然**建议始终创建一个新的 subvolume（例如 `@`）用于数据存储**，以方便诸如快照、数据传输等操作。

我们可以来试一试。首先创建一个 Btrfs 的文件系统：

```console
$ truncate -s 8G btrfs.img
$ mkfs.btrfs btrfs.img
（输出省略）
$ sudo mount btrfs.img /media/btrfs
$ sudo btrfs filesystem show /media/btrfs  # 可以使用 btrfs 工具管理 Btrfs 文件系统
Label: none  uuid: 5cdcf4bb-8020-45f9-8dfd-95e04a2a2bc1
	Total devices 1 FS bytes used 144.00KiB
	devid    1 size 8.00GiB used 536.00MiB path /dev/loop0
```

此时 `/media/btrfs` 挂载的就是 top-level subvolume。之后创建一些 subvolume：

```console
$ sudo btrfs subvolume create /media/btrfs/subvol1
Create subvolume '/media/btrfs/subvol1'
$ sudo btrfs subvolume create /media/btrfs/subvol2
Create subvolume '/media/btrfs/subvol2'
$ sudo btrfs subvolume create /media/btrfs/subvol3
Create subvolume '/media/btrfs/subvol3'
$ sudo btrfs subvolume list /media/btrfs
ID 256 gen 8 top level 5 path subvol1
ID 257 gen 8 top level 5 path subvol2
ID 258 gen 8 top level 5 path subvol3
$ ls -lh /media/btrfs  # 看起来和普通目录没什么区别
total 0
drwxr-xr-x 1 root root 0 Feb 11 14:50 subvol1/
drwxr-xr-x 1 root root 0 Feb 11 14:50 subvol2/
drwxr-xr-x 1 root root 0 Feb 11 14:50 subvol3/
```

这里分别以默认的 top-level subvolume 为父节点，创建了 subvol1、subvol2、subvol3 这三个 subvolume。从 `btrfs subvolume list` 的输出可以看到它们的 ID 分别为 256、257、258，父 ID（top level）都为 5。

!!! note "为什么 `btrfs subvolume list` 没有显示 top-level subvolume？" {#top-level-subvolume}

    顶层 subvolume 不会出现在 `btrfs subvolume list` 的输出中。

??? note "`gen` 的含义" {#gen}

    `btrfs subvolume list` 的输出中还包含了 `gen`，代表这个 subvolume 最近一次被修改时所处的事务编号。Btrfs 下事务默认是每 30 秒 commit 一次，或者在程序需要 sync 的时候 commit，所以这个数字增长其实比想象的慢。作为参考，一台使用了 4 年的笔记本电脑，其 `@home` subvolume 的 gen 大约为 1838000。

创建出来的 subvolume 在父 subvolume 上以目录的形式存在，不过这些 subvolume 的设备号是不同的，因此通过判断设备号，应用可以区分当前的文件操作是否还在相同的 subvolume 上（例如 `rsync` 的 `-x` 参数），避免跨过 subvolume 边界误操作：

```console
$ stat -c '%d %n' /media/btrfs/ /media/btrfs/subvol1/ /media/btrfs/subvol2/ /media/btrfs/subvol3/
221 /media/btrfs/
222 /media/btrfs/subvol1/
224 /media/btrfs/subvol2/
226 /media/btrfs/subvol3/
```

!!! tip "想改名/修改 subvolume 父节点？" {#subvolume-rename}

    直接 `mv` subvolume 对应目录即可！

挂载时添加 `subvol=<path>` 或 `subvolid=<id>` 参数可以挂载指定的 subvolume。如果两个参数都不指定，则会挂载默认 subvolume。多个 subvolume 可以同时挂载到不同的挂载点。

```console
$ sudo mount -o subvol=subvol1 btrfs.img /media/btrfs1  # 挂载 subvol1
$ sudo mount -o subvolid=257 btrfs.img /media/btrfs2  # 挂载 subvol2（ID 257）
$ mount | grep btrfs.img
/path/to/btrfs.img on /media/btrfs type btrfs (rw,relatime,ssd,discard=async,space_cache=v2,subvolid=5,subvol=/)
/path/to/btrfs.img on /media/btrfs1 type btrfs (rw,relatime,ssd,discard=async,space_cache=v2,subvolid=256,subvol=/subvol1)
/path/to/btrfs.img on /media/btrfs2 type btrfs (rw,relatime,ssd,discard=async,space_cache=v2,subvolid=257,subvol=/subvol2)
$ sudo umount /media/btrfs
$ sudo umount /media/btrfs1
$ sudo umount /media/btrfs2
```

!!! warning "全局挂载参数" {#global-mount-params}

    [大部分 Btrfs 的挂载参数（例如透明压缩）只适用于整个文件系统](https://btrfs.readthedocs.io/en/latest/Subvolumes.html#mount-options)，在首个 subvolume 上挂载时，这些参数会被应用到整个文件系统。
    后续挂载使用的参数会被忽略。

可以修改在不添加参数时默认挂载的 subvolume，以下在 subvol1 下又创建了 nestedvol1，然后将其作为默认的 subvolume：

```console
$ sudo mount btrfs.img /media/btrfs
$ sudo btrfs subvolume create /media/btrfs/subvol1/nestedvol1  # 创建嵌套的 subvolume
Create subvolume '/media/btrfs/subvol1/nestedvol1'
$ # 将 subvolume 设置为默认
$ sudo btrfs subvolume set-default /media/btrfs/subvol1/nestedvol1
$ sudo btrfs subvolume get-default /media/btrfs
ID 259 gen 11 top level 256 path subvol1/nestedvol1
```

重新挂载文件系统，可以看到挂载的 subvolume 已经改变：

```console
$ sudo umount /media/btrfs
$ sudo mount btrfs.img /media/btrfs
$ sudo btrfs subvolume show /media/btrfs
subvol1/nestedvol1
	Name: 			nestedvol1
（以下输出省略）
```

还记得 top-level subvolume 的 ID 永远是 5 吗？如果想看某个 btrfs 文件系统完整的 subvolume 的情况，直接挂载 top-level subvolume 即可，不用卸载当前的挂载：

```console
$ sudo mount -o subvolid=5 btrfs.img /media/btrfs1
$ sudo btrfs subvolume show /media/btrfs1
/
	Name: 			<FS_TREE>
（以下输出省略）
$ sudo umount /media/btrfs
$ sudo umount /media/btrfs1
```

#### 快照 {#btrfs-snapshot}

在 subvolume 的基础上，Btrfs 支持了快照功能。这里的快照可能与我们熟悉的「快照」（例如虚拟机软件的快照功能）有所不同，它本质上就是和其他 subvolume 以 CoW 形式共享数据的 subvolume。让我们用上文创建的 `btrfs.img` 试一试吧：

```console
$ sudo mount -o subvolid=5 btrfs.img /media/btrfs
$ echo "test1" > /media/btrfs/subvol1/test
$ sudo btrfs subvolume snapshot /media/btrfs/subvol1 /media/btrfs/snap1
Create a snapshot of '/media/btrfs/subvol1/' in '/media/btrfs/snap1'
```

此时 snap1 和 subvol1 都是 subvolume，它们共享数据——snap1 打下快照时，存储的是目前 subvol1 的内容。在快照创建后，snap1 和 subvol1 内部的修改不会影响到对方的数据内容：

```console
$ cat /media/btrfs/snap1/test
test1
$ echo "test2" > /media/btrfs/subvol1/test  # 修改 subvol1
$ cat /media/btrfs/snap1/test  # snap1 不受影响
test1
$ echo "test3" > /media/btrfs/snap1/test  # 修改 snap1
$ cat /media/btrfs/subvol1/test  # subvol1 不受影响
test2
$ sudo btrfs subvolume delete /media/btrfs/snap1  # 删除快照
Delete subvolume 259 (no-commit): '/media/btrfs/snap1'
$ sudo umount /media/btrfs
```

这里我们可以修改「快照」的内容，在 CoW 文件系统中，修改共享的内容会被复制，而未修改的内容会被共享。**不过很多时候我们不希望快照可写，在创建快照时可以加上 `-r` 参数**。可以使用 `btrfs property get` 命令验证某个 subvolume 是否是只读的。

和 `cp` 命令类似地，当快照的目标路径是一个目录时，Btrfs 工具将在该目录下一个创建同名的 subvolume，而不是将目录本身作为 subvolume 创建出来。以下展示了创建快照、从快照还原并设置为可读写的简要步骤：

```console
$ sudo mount -o subvolid=5 btrfs.img /media/btrfs
$ mkdir /media/btrfs/snapshots
$ sudo btrfs subvolume snapshot -r /media/btrfs/subvol1 /media/btrfs/snapshots  # 创建只读快照
Create a readonly snapshot of '/media/btrfs/subvol1/' in '/media/btrfs/snapshots/subvol1'
$ sudo btrfs property get /media/btrfs/snapshots/subvol1  # 验证只读属性
ro=true
$ sudo mkdir /media/btrfs/recovered
$ sudo btrfs subvolume snapshot /media/btrfs/snapshots/subvol1 /media/btrfs/recovered  # 还原快照
Create a snapshot of '/media/btrfs/snapshots/subvol1' in '/media/btrfs/recovered/subvol1'
$ sudo btrfs property set /media/btrfs/recovered/subvol1 ro false  # 将还原的 subvolume 设置为可写
$ touch /media/btrfs/recovered/subvol1/test  # 向还原的 subvol1 添加文件
$ sudo umount /media/btrfs
```

!!! note "嵌套 subvolume" {#nested-subvolume}

    虽然嵌套 subvolume 在目录树中看上去是上级 subvolume 的一部分，但它并不是上级 subvolume 的文件，因此不会被包括在快照中，只会保留作为挂载点的空目录。

我们可以定时执行快照，以便在文件被误操作时能够恢复。例如 [snapper](./backup.md#snapper-snapshots) 等软件可以在后台自动执行快照任务。

!!! tip "使用快照将 top-level subvolume 的文件迁移到 `@` 或其他 subvolume" {#migrate-top-level-subvolume}

    如果你在配置系统时直接在 top-level subvolume 下安装了系统，或者需要处理使用 [`btrfs-convert`](#btrfs-convert) 转换得到的 Btrfs，那么根据上面所描述的快照的原理，可以比较方便地迁移，而不需要再手动复制或移动：

    ```shell
    # 假设 top-level subvolume 在 /mnt
    mount -o subvolid=5 /dev/your-device /mnt
    btrfs subvolume snapshot /mnt /mnt/@
    # 如果有其他的 subvolume，删除空目录
    rmdir /mnt/@/@example
    # 删除 top-level subvolume 的文件
    rm -rf /mnt/example_file /mnt/example_dir
    ```

    当然，如果是根分区要这么处理，那么可能无法在线处理（不能现场更换某个挂载点对应的 subvolume），需要引导到其他环境再挂载操作。

#### 传输 {#btrfs-send}

Btrfs 支持文件系统层面的流式发送和接收，允许以字节流的形式将一个**只读** subvolume（以下简称快照）的内容拷贝到另一个文件系统上，与 [ZFS 的 send/receive 功能](./zfs.md#send-receive)类似。比如下面这个在本地两个 btrfs 分区之间传输的例子：

```console
$ sudo mount -o subvolid=5 btrfs.img /media/btrfs  # 挂载整个文件系统
$ sudo btrfs subvolume snapshot -r /media/btrfs/subvol1 /media/btrfs/snap2  # 创建只读快照
Create a readonly snapshot of '/media/btrfs/subvol1' in '/media/btrfs/snap2'
$ # 创建并挂载新文件系统
$ truncate -s 8G btrfs-alt.img
$ mkfs.btrfs btrfs-alt.img
（输出省略）
$ sudo mount btrfs-alt.img /media/btrfs-alt
$ # 将 snap2 发送到新的文件系统
$ sudo btrfs send /media/btrfs/snap2 | sudo btrfs receive /media/btrfs-alt/
At subvol /media/btrfs/snap2
At subvol snap2
$ sudo btrfs subvolume list /media/btrfs-alt
ID 256 gen 10 top level 5 path snap2
$ sudo umount /media/btrfs
$ sudo umount /media/btrfs-alt
```

通过管道传输，Btrfs 的流式传输功能大大简化了不同磁盘、文件系统甚至服务器之间的文件系统备份和迁移。假设发送端的只读 subvolume 为 `/media/btrfs/snap3`，接收端希望在 `/media/btrfs/` 里面接收（send/receive 时会保持 subvolume 的名字不变，可以在 `btrfs receive` 完成后改名）。

```console title="导出到文件，通过 NFS 跨服务器传输数据"
$ sudo btrfs send /media/btrfs/snap3 -f /mnt/nfs/btrfs/subvol1  # 将快照导出为文件
At subvol /media/btrfs/snap3
$ sudo btrfs receive /media/btrfs/ -f /mnt/nfs/btrfs/subvol1  # 在另一台共享存储的服务器上还原
At subvol snap3
```

```console title="通过 SSH 压缩传输到另一台服务器，需要安装 lz4"
$ sudo btrfs send /media/btrfs/snap3 | lz4 | ssh another-server "lz4 -d | sudo btrfs receive /media/btrfs/"
At subvol /media/btrfs/snap3
At subvol snap3
```

```console title="通过 TCP 传输数据，并用 pv 查看传输带宽"
(receiver) $ nc -l -p 12345 | sudo btrfs receive /media/btrfs/
(sender) $ sudo btrfs send /media/btrfs/snap3 | pv > /dev/tcp/receiver/12345
```

!!! note "Btrfs 传输限制" {#btrfs-send-limit}

    与 ZFS 不同，`btrfs-send` 不支持断点续传。

!!! tip "传输压缩后的数据" {#btrfs-send-compressed}

    默认情况下，与 `zfs send` 类似，`btrfs send` 会解压本地透明压缩过的数据再传输，很多时候这是在浪费带宽与 CPU。因此建议如果开启了透明压缩，`btrfs send` 总是添加 `--compressed-data` 参数，除非发送方或接收方的内核版本过低。

Btrfs 还支持增量备份/传输。增量传输需要保证在目标路径下存在此前收到，且内容未被修改的快照，Btrfs 可以自动计算并传输两个快照的差异部分。这里依然以本地为示例，首先进行第一次传输：

```console
$ sudo mount -o subvolid=5 btrfs.img /media/btrfs  # 挂载整个文件系统
$ sudo mount btrfs-alt.img /media/btrfs-alt  # 挂载另一个文件系统
$ sudo btrfs subvolume snapshot -r /media/btrfs/subvol1 /media/btrfs/snap4  # 创建只读快照
$ # 将 snap4 发送到另一个文件系统
$ sudo btrfs send /media/btrfs/snap4 | sudo btrfs receive /media/btrfs-alt
At subvol /media/btrfs/snap4
At subvol snap4
```

之后修改内容，创建新快照，并为 `btrfs send` 添加 `-p` 参数指定双方进行增量传输的基础快照：

```console
$ touch /media/btrfs/subvol1/test5  # 修改 subvol1
$ sudo btrfs subvolume snapshot -r /media/btrfs/subvol1 /media/btrfs/snap5  # 创建新的只读快照
$ # 查看 snap5 相对于 snap4 的变化
$ sudo btrfs send /media/btrfs/snap5 -p /media/btrfs/snap4 | sudo btrfs receive --dump
$ # 将 snap5 增量发送到另一个文件系统
$ sudo btrfs send /media/btrfs/snap5 -p /media/btrfs/snap4 | sudo btrfs receive /media/btrfs-alt
At subvol /media/btrfs/snap5
At subvol snap5
$ sudo umount /media/btrfs
$ sudo umount /media/btrfs-alt
```

!!! tip "增量传输与只读 subvolume" {#btrfs-send-incremental}

    为了确保增量传输正常，默认情况下 btrfs 会对接收到的 subvolume 设置为只读。如果使用 `btrfs property set` 参数修改的话，需要添加 `-f` 参数（当然，操作之后也就不能再做增量传输了）。

!!! warning "网络安全风险" {#btrfs-send-security}

    Btrfs 工具目前不会充分验证增量传输流的可靠性，攻击者可以通过精心构造 Btrfs 流使得创建的快照中包括目标文件系统中的任意文件。在通过网络接收 Btrfs 流时，应该首先确保传输来源和传输链路的安全性、可靠性，防范潜在的网络安全攻击风险。

#### 透明压缩与碎片整理 {#btrfs-compression}

Btrfs 支持透明压缩，文件系统会自动压缩文件，而上层的应用程序不需要关心这一过程。
这也是许多 Btrfs 用户会开启的挂载选项。
Zstd 压缩算法兼顾了性能与压缩效率，是许多用户的选择。

以下是一个启用了 Btrfs 透明压缩（`compress=zstd:3`）的桌面用户，在 `/home` 这个 subvolume 下的例子：

```console
$ sudo compsize /home
Processed 4429337 files, 5827189 regular extents (6428918 refs), 2327200 inline.
Type       Perc     Disk Usage   Uncompressed Referenced  
TOTAL       78%     1017G         1.2T         1.3T       
none       100%      911G         911G         918G       
zstd        27%      105G         384G         413G       
prealloc   100%      643M         643M         1.0G
```

可以看到，透明压缩特性为该用户节省了 200G 的磁盘空间。如果需要给已有的 Btrfs 文件系统上的文件全部重新压缩（例如设置了新的压缩等级，或者给从 ext4 转换到 Btrfs 后的文件系统中的文件做压缩），可以使用**碎片整理**功能：

```shell
# 以 zstd:3 重新压缩（设置等级需要 6.15 及以上内核）
# 如果不设置 -L，在新内核下压缩等级为 0，在老内核下压缩等级为挂载时的等级
# https://github.com/torvalds/linux/commit/fc5c0c5825874859069ac44c367c724acd7190fb
btrfs filesystem defrag -v -r -czstd -L3 /path/to/btrfs
# 以 zstd 重新压缩（较老的内核）
btrfs filesystem defrag -v -r -czstd /path/to/btrfs
```

注意 defrag 会破坏 reflink 关系——这可能会反而导致占用空间提升。

!!! note "使用分层存储管理（Hierarchical Storage Management，HSM）的软件可能会阻止 Btrfs 碎片整理运行" {#hsm-btrfs-defrag}

    [fanotify 的 HSM](https://lwn.net/Articles/932415/) 允许应用程序拦截对某个文件路径的访问，由 HSM daemon 最终提供对应的文件内容。一些安全软件可能会使用这一特性，但这会导致在进行 `btrfs filesystem defrag` 的时候，尝试碎片整理对应文件时[内核返回 `EINVAL`](https://github.com/torvalds/linux/blob/986c24e0fe44f844b44d365b71ce831947f50298/fs/btrfs/ioctl.c#L2470)。

除了在挂载时添加 `compress` 参数以启用透明压缩之外，Btrfs 还允许为特定的 subvolume 或目录指定压缩算法：

```shell
btrfs property set /path/to/btrfs/dir compression zstd
```

以这种方式设置的压缩算法优先级高于挂载参数，并且会被继承到该目录下的子目录和文件中，但这种方式不能够指定压缩等级（使用算法对应的默认等级或挂载参数中的等级）[^btrfs:compress_file_range]。

  [^btrfs:compress_file_range]: `fs/btrfs/inode.c`: [`compress_file_range`](https://elixir.bootlin.com/linux/v7.1/source/fs/btrfs/inode.c#L896-L969)

!!! question "Rsync 对于 btrfs property 的影响" {#rsync-btrfs-property}

    如果你使用 `btrfs property set` 为一个新目录设置了压缩算法，然后以 root 使用 `rsync -aHAXx` 将外部文件复制进这个目录，那么复制后的文件会使用指定的压缩算法吗？

    动手实验及查阅资料，尝试找出答案并解释原因。

    <!-- Answer: `rsync -x` overwrites `btrfs.compression` -->

#### 引用复制 {#btrfs-reflink}

Btrfs 支持引用复制（reflink）功能，在复制文件时可以共享数据块。与硬链接不同的是，修改（写入）复制后的文件不会影响被复制文件的内容，文件系统会自动复制对应的数据块并修改。目前，`cp` 工具支持此功能：

```shell
cp -a --reflink=always /path/to/source /path/to/destination
```

#### 从其他文件系统转换到 Btrfs {#btrfs-convert}

[btrfs-convert.8][btrfs-convert.8] 提供了从 ext2/3/4 和 ReiserFS 文件系统离线原地转换为 Btrfs 的功能。在备份数据、解除挂载、使用 fsck 确认文件系统无问题后，即可开始转换：

```shell
btrfs-convert /path/to/device
```

如果文件数量较多，或者文件大小较大的话，需要耐心等待。在转换后，数据会在 top-level subvolume 中。

!!! warning "计算 checksum 的时间开销" {#checksum-compute-overhead}

    `btrfs-convert` 在运行时会将原来的文件系统的 image 放在单独的 subvolume 里面（例如 ext 系列是 `ext2_saved`，用来之后提供恢复到旧文件系统的功能），并在 Btrfs 文件系统元数据中为每个文件添加对应的 inode。由于 Btrfs 支持数据 checksum，`btrfs-convert` 会花大量的时间计算哈希，而且很不幸的是，这个过程目前不是并行的。这可能会导致转换的大部分时间都卡在 `Create ext2 image file`，给 `ext2_saved` 计算哈希（而可能你之后完全不会使用它）。

    尽管 `btrfs-convert` 提供了 `--no-datasum` 参数，但是这个参数也会把普通文件的数据 checksum 关闭，只有在创建了新 inode 之后才能恢复，会影响到透明压缩特性（透明压缩要求必须启用 checksum 和 CoW）。因此对规模较大的场景，如果想节约转换的时间，可能直接格式化然后从备份复制过来会更快一些。

在确定不需要回滚之后，可以删除 `ext2_saved` subvolume，并进行碎片整理（defrag）和对元数据 balance 操作来优化数据排布。详情可参考 btrfs-convert 手册。另外别忘了修改 `/etc/fstab` 哦！

#### 去重 {#btrfs-dedup}

相比于 [ZFS](./zfs.md) 的去重，Btrfs 需要依赖第三方工具扫描重复项，并将相关信息提交到内核处理。最常用的工具是 [duperemove](https://github.com/markfasheh/duperemove) 和 [bees](https://github.com/Zygo/bees)。前者适用于定时或者手动对 Btrfs（也支持 XFS）执行，而后者是专为 Btrfs 编写的 daemon，会在后台执行自动去重。可以根据实际工作负载的需求选择合适的方案。以 duperemove 为例：

```shell
duperemove --hashfile=example.hashfile -dhr /path/to/btrfs
```

即可扫描 `/path/to/btrfs` 下的文件，搜索重复的块并去重，并将相关文件的哈希存储到 `example.hashfile` 中，在下次去重的时候加速。

!!! note "其他文件系统的去重" {#other-filesystem-dedup}

    除了 ZFS 自带去重功能，duperemove 支持 XFS 文件系统（因为 XFS 也提供了 `FIDEDUPRANGE` 的内核接口）以外，其他文件系统可以使用 [jdupes](https://codeberg.org/jbruchon/jdupes)，搜索相同的文件，并且做 reflink 或者 hardlink。

#### 紧急救援 {#btrfs-rescue}

!!! danger "数据无价，谨慎操作！" {#data-loss-warning}

    如果你的数据很重要，请咨询专业的数据恢复公司，不要轻易尝试自行操作。

!!! warning "以下内容不是完整的救援指南" {#not-full-rescue-guide}

    请注意，以下仅记录我们在实际故障中恢复的 Btrfs 分区的例子，可能不能涵盖需要帮助的读者所遇到的所有情况。

我们遇到的情况是，在某虚拟化集群中，有一些容器使用了 Btrfs，在机房突然断电并恢复后，一些使用 Btrfs 的容器出现了无法挂载 Btrfs 块设备的情况：

```console
# mount /dev/user-data/vm-12345-disk-0 /mnt/rescue/
mount: /mnt/rescue: can't read superblock on /dev/mapper/user--data-vm--12345--disk--0.
       dmesg(1) may have more information after failed mount system call.
# dmesg
[78647.327079] BTRFS: device fsid 9006deb6-959a-489b-80d8-8120dc1472ee devid 1 transid 201077 /dev/mapper/user--data-vm--12345--disk--0 (252:26) scanned by mount (2439652)
[78647.330802] BTRFS info (device dm-26): first mount of filesystem 9006deb6-959a-489b-80d8-8120dc1472ee
[78647.331154] BTRFS info (device dm-26): using crc32c checksum algorithm
[78647.384477] BTRFS error (device dm-26): level verify failed on logical 71057408 mirror 1 wanted 1 found 0
[78647.406122] BTRFS error (device dm-26): level verify failed on logical 71057408 mirror 2 wanted 1 found 0
[78647.406481] BTRFS error (device dm-26): failed to load root free space
[78647.407316] BTRFS error (device dm-26): open_ctree failed: -5
```

也有一些块设备出现类似下面的错误：

```log
[78732.297357] BTRFS error (device dm-19): parent transid verify failed on logical 4625580032 mirror 2 wanted 206133 found 169439
```

经过分析，怀疑是该虚拟化集群使用的某 SAN 没有正确实现 write barrier，并且机房没有配置 UPS，导致突然断电后，SAN 内存中的数据丢失，Btrfs 结构出现非预期的问题。其中一些分区可以使用只读方式挂载（`ro,rescue=nologreplay`、`ro,rescue=nologreplay,rescue=usebackuproot`、`ro,rescue=all`），但是有一些无论如何都无法 mount：

```console
# mount -o ro,rescue=nologreplay,rescue=all /dev/user-data/vm-12345-disk-0 /mnt/rescue/
mount: /mnt/rescue: can't read superblock on /dev/mapper/user--data-vm--12345--disk--0.
       dmesg(1) may have more information after failed mount system call.
```

!!! note "`rescue=all` 会开启哪些选项？" {#btrfs-rescue-all-options}

    可以在 `/sys/fs/btrfs/features/supported_rescue_options` 查看所有的选项：

    ```txt title="/sys/fs/btrfs/features/supported_rescue_options"
    usebackuproot nologreplay ignorebadroots ignoredatacsums ignoremetacsums ignoresuperflags all
    ```

    - `usebackuproot` 会尝试使用备用的树根读取数据
    - `nologreplay` 会禁止挂载时重放日志，避免进一步写入损坏磁盘数据
    - `ignorebadroots` 会忽略损坏的树根完成挂载
    - `ignoredatacsums` 和 `ignoremetacsums` 分别会忽略数据和元数据的校验错误
    - `ignoresuperflags` 会忽略 superblock 中不认识的 flag

即使可以 mount，要恢复成 rw 的状态也仍然很困难。因此以下只给出从损坏的 Btrfs 分区中提取文件的步骤。

为了更好地实验与恢复，**你需要先使用 `dd` 或 `ddrescue`（如果硬件有问题，出现 IO Error）dump 对应的块设备出来**。完成 dump 后，可以首先尝试使用 `btrfs restore -l` 列出 subvolume 的根：

```console
$ btrfs restore -l disk.img
 tree key (EXTENT_TREE ROOT_ITEM 0) 4610768896 level 2
 tree key (DEV_TREE ROOT_ITEM 0) 88227840 level 0
 tree key (FS_TREE ROOT_ITEM 0) 30654464 level 0
 tree key (CSUM_TREE ROOT_ITEM 0) 4607557632 level 2
 tree key (UUID_TREE ROOT_ITEM 0) 30588928 level 0
 tree key (FREE_SPACE_TREE ROOT_ITEM 0) 4610850816 level 1
 tree key (256 ROOT_ITEM 0) 4608983040 level 2
 tree key (DATA_RELOC_TREE ROOT_ITEM 0) 30523392 level 0
```

这里存储数据的 subvolume ID 是 256。然后尝试用 `btrfs restore` 导出。错误信息可能会比较多，所以建议将标准错误导出到文件：

```sh
mkdir current
btrfs restore -iS --root 256 disk.img current 2>current.log
```

其中 `-i` 可以让 restore 即使遇到失败也还继续尝试恢复其他的文件，`-S` 则恢复符号链接。如果需要保留权限信息，考虑添加 `-m` 和 `-x`（xattrs）。此外在实际恢复前，需要手工创建目录，否则 `btrfs restore` 会直接跳过恢复过程返回成功。

如果你的运气不是很好：

```console
$ btrfs restore -l disk.img
parent transid verify failed on 4721164288 wanted 285516 found 285512
parent transid verify failed on 4721164288 wanted 285516 found 285512
parent transid verify failed on 4721164288 wanted 285516 found 285512
Ignoring transid failure
ERROR: root [7 0] level 0 does not match 1

WARNING: could not setup csum tree, skipping (partial open)
parent transid verify failed on 4793466880 wanted 285516 found 285502
parent transid verify failed on 4793466880 wanted 285516 found 285502
parent transid verify failed on 4793466880 wanted 285516 found 285502
Ignoring transid failure
 tree key (EXTENT_TREE ROOT_ITEM 0) 4722311168 level 2
 tree key (DEV_TREE ROOT_ITEM 0) 157646848 level 0
 tree key (FS_TREE ROOT_ITEM 0) 30654464 level 0
 tree key (CSUM_TREE ROOT_ITEM 0) 4721164288 level 1
 tree key (UUID_TREE ROOT_ITEM 0) 30588928 level 0
 tree key (FREE_SPACE_TREE ROOT_ITEM 0) 4793466880 level 1
 tree key (256 ROOT_ITEM 0) 4683628544 level 2
 tree key (DATA_RELOC_TREE ROOT_ITEM 0) 30523392 level 0
$ btrfs restore -iS -r 256 disk.img current
parent transid verify failed on 4721164288 wanted 285516 found 285512
parent transid verify failed on 4721164288 wanted 285516 found 285512
parent transid verify failed on 4721164288 wanted 285516 found 285512
Ignoring transid failure
ERROR: root [7 0] level 0 does not match 1

WARNING: could not setup csum tree, skipping (partial open)
parent transid verify failed on 4793466880 wanted 285516 found 285502
parent transid verify failed on 4793466880 wanted 285516 found 285502
parent transid verify failed on 4793466880 wanted 285516 found 285502
Ignoring transid failure
parent transid verify failed on 4683628544 wanted 285516 found 285512
parent transid verify failed on 4683628544 wanted 285516 found 285512
parent transid verify failed on 4683628544 wanted 285516 found 285512
Ignoring transid failure
ERROR: root [256 0] level 0 does not match 2

ERROR: failed to read root 256: Input/output error
```

那么可以尝试使用备用的 superblock（`--super`）：

```console
$ btrfs restore --super 1 -l disk.img
parent transid verify failed on 4651270144 wanted 285515 found 285512
 tree key (EXTENT_TREE ROOT_ITEM 0) 4640227328 level 2
 tree key (DEV_TREE ROOT_ITEM 0) 157646848 level 0
 tree key (FS_TREE ROOT_ITEM 0) 30654464 level 0
 tree key (CSUM_TREE ROOT_ITEM 0) 4641259520 level 1
 tree key (UUID_TREE ROOT_ITEM 0) 30588928 level 0
 tree key (FREE_SPACE_TREE ROOT_ITEM 0) 4640325632 level 1
 tree key (256 ROOT_ITEM 0) 4639932416 level 2
 tree key (DATA_RELOC_TREE ROOT_ITEM 0) 30523392 level 0
$ mkdir current-super1
$ btrfs restore --super 1 -iS --root 256 disk.img current-super1 2>current-super1.log
（省略）
```

不过也有可能你看到的会是像下面这么绝望的画面：

```console
$ btrfs restore --super 0 -l disk.img
parent transid verify failed on 136495104 wanted 101882 found 101859
parent transid verify failed on 136495104 wanted 101882 found 101859
parent transid verify failed on 136495104 wanted 101882 found 101859
Ignoring transid failure
WARNING: could not setup extent tree, skipping (partial open)
WARNING: could not setup csum tree, skipping (partial open)
WARNING: could not setup free space tree, skipping (partial open)
Couldn't setup device tree
Could not open root, trying backup super
parent transid verify failed on 75497472 wanted 101881 found 101870
parent transid verify failed on 75497472 wanted 101881 found 101870
parent transid verify failed on 75497472 wanted 101881 found 101870
Ignoring transid failure
ERROR: root [1 0] level 1 does not match 0

Couldn't read tree root
Could not open root, trying backup super
ERROR: superblock bytenr 274877906944 is larger than device size 17179869184
Could not open root, trying backup super
$ btrfs restore --super 1 -l disk.img
parent transid verify failed on 75497472 wanted 101881 found 101870
parent transid verify failed on 75497472 wanted 101881 found 101870
parent transid verify failed on 75497472 wanted 101881 found 101870
Ignoring transid failure
ERROR: root [1 0] level 1 does not match 0

Couldn't read tree root
Could not open root, trying backup super
ERROR: superblock bytenr 274877906944 is larger than device size 17179869184
Could not open root, trying backup super
```

此时可以考虑找一下历史根：

```console
$ btrfs inspect-internal dump-super -a -f disk.img
superblock: bytenr=65536, device=disk.img
---------------------------------------------------------
（省略）
backup_roots[4]:
	backup 0:
		backup_tree_root:	75497472	gen: 101881	level: 0
		backup_chunk_root:	22102016	gen: 60207	level: 0
		backup_extent_root:	74153984	gen: 101881	level: 2
		backup_fs_root:		30654464	gen: 9	level: 0
		backup_dev_root:	66502656	gen: 101711	level: 0
		csum_root:	66125824	gen: 101880	level: 1
		backup_total_bytes:	17179869184
		backup_bytes_used:	2120040448
		backup_num_devices:	1

	backup 1:
		backup_tree_root:	136495104	gen: 101882	level: 0
		backup_chunk_root:	22102016	gen: 60207	level: 0
		backup_extent_root:	84967424	gen: 101882	level: 2
		backup_fs_root:		30654464	gen: 9	level: 0
		backup_dev_root:	66502656	gen: 101711	level: 0
		csum_root:	75677696	gen: 101882	level: 1
		backup_total_bytes:	17179869184
		backup_bytes_used:	2120040448
		backup_num_devices:	1

	backup 2:
		backup_tree_root:	65126400	gen: 101879	level: 0
		backup_chunk_root:	22102016	gen: 60207	level: 0
		backup_extent_root:	63684608	gen: 101879	level: 2
		backup_fs_root:		30654464	gen: 9	level: 0
		backup_dev_root:	66502656	gen: 101711	level: 0
		csum_root:	58818560	gen: 101878	level: 1
		backup_total_bytes:	17179869184
		backup_bytes_used:	2120040448
		backup_num_devices:	1

	backup 3:
		backup_tree_root:	69828608	gen: 101880	level: 0
		backup_chunk_root:	22102016	gen: 60207	level: 0
		backup_extent_root:	65699840	gen: 101880	level: 2
		backup_fs_root:		30654464	gen: 9	level: 0
		backup_dev_root:	66502656	gen: 101711	level: 0
		csum_root:	66125824	gen: 101880	level: 1
		backup_total_bytes:	17179869184
		backup_bytes_used:	2120040448
		backup_num_devices:	1
superblock: bytenr=67108864, device=disk.img
---------------------------------------------------------
（省略）
backup_roots[4]:
（省略）
```

我们还可以尝试知道 subvolume 的 root 地址：

```console
$ btrfs-find-root -o 256 disk.img
parent transid verify failed on 136495104 wanted 101882 found 101859
parent transid verify failed on 136495104 wanted 101882 found 101859
Couldn't read tree root
Superblock doesn't contain generation info for root 256
Superblock doesn't contain the level info for root 256
Well block 75513856(gen: 101882 level: 2) seems good, but we are unsure about the correct generation/level
Well block 73318400(gen: 101881 level: 2) seems good, but we are unsure about the correct generation/level
Well block 65650688(gen: 101880 level: 2) seems good, but we are unsure about the correct generation/level
Well block 65142784(gen: 101880 level: 2) seems good, but we are unsure about the correct generation/level
Well block 65110016(gen: 101879 level: 0) seems good, but we are unsure about the correct generation/level
Well block 64782336(gen: 101879 level: 0) seems good, but we are unsure about the correct generation/level
Well block 57835520(gen: 101878 level: 2) seems good, but we are unsure about the correct generation/level
（省略）
```

`btrfs restore` 可以用 `-t` 指定 `backup_tree_root`，用 `-f` 指定 subvolume 根地址，例如这样：

```sh
mkdir backup-root
btrfs restore -iS -t 69828608 -r 256 disk.img backup-root
mkdir subvol-root
btrfs restore -iS -t 69828608 -f 73318400 disk.img subvol-root
```

需要注意的是，恢复出的文件可能会存在部分损坏的情况，对重要文件请务必核验内容正确。

#### 常见问题 {#btrfs-faq}

Balance

:   一个常见的问题是：明明还有剩余空间，但是已经无法写入数据了。简单来说，这是因为 Btrfs 内部存储分为数据（Data）和元数据（Metadata）等部分，当两者任一已满，并且没有未分配（Unallocated）的空间，那么就无法再写入数据了。这可以通过执行 `btrfs filesystem usage` 判断：

    ```console
    $ sudo btrfs filesystem usage /
    Overall:
        Device size:		   1.81TiB
        Device allocated:		   1.66TiB
        Device unallocated:		 156.45GiB
        Device missing:		     0.00B
        Device slack:		     0.00B
        Used:			   1.39TiB
        Free (estimated):		 414.79GiB	(min: 336.57GiB)
        Free (statfs, df):		 414.79GiB
        Data ratio:			      1.00
        Metadata ratio:		      2.00
        Global reserve:		 512.00MiB	(used: 0.00B)
        Multiple profiles:		        no

    Data,single: Size:1.62TiB, Used:1.37TiB (84.43%)
    /dev/nvme0n1p3	   1.62TiB

    Metadata,DUP: Size:18.00GiB, Used:11.54GiB (64.13%)
    /dev/nvme0n1p3	  36.00GiB

    System,DUP: Size:8.00MiB, Used:208.00KiB (2.54%)
    /dev/nvme0n1p3	  16.00MiB

    Unallocated:
    /dev/nvme0n1p3	 156.45GiB
    ```

    除了直接删除文件以外，使用 `truncate` 将大文件的大小截断为 0 可以在不添加 metadata 信息的情况下释放空间。
    如果 metadata 已满，但是 data 仍有空间，可以使用 balance 功能重新分配空间：

    ```console
    $ sudo btrfs balance start /mountpoint -dusage=0
    ```

    `-dusage=0` 代表将 data 中没有使用（使用率为 0%）的空间释放。视情况，有可能需要增大 `-dusage` 参数的值。
    如果在 balance 时提示没有足够的空间，那么可能不得不需要临时添加一个新的磁盘（比如一个 U 盘，或者如果能够承担
    数据丢失的风险，一个内存盘），添加设备后再执行 balance，然后再移除设备。

Check

:   Btrfs 的文件系统检查工具 `btrfs-check` **不是传统文件系统 fsck 的平替**。
    对出现问题的 Btrfs 分区使用 `btrfs-check` 的 `--repair` 选项很可能导致数据丢失。

    一般来讲，建议设置定时 scrub 任务，以检查 checksum 与实际内容是否一致。Scrub 可以在运行时执行，但是不检查结构是否正确。

关闭 CoW

:   对于部分应用场景（例如数据库、虚拟机镜像），Btrfs 的 CoW 特性可能会带来性能问题。可以对未写入数据的文件使用 `chattr +C` 命令关闭 CoW 特性。如果对目录使用 `chattr +C`，那么其内部创建的新文件则会关闭 CoW。

### ZFS

参见 [ZFS](./zfs.md)。

### FUSE

FUSE 是在用户态实现的文件系统，依赖于用户态的 `libfuse` 库与内核的 `fuse` 模块（对应 `/dev/fuse` 设备）。目前在常见的发行版中你可能会注意到用户态的 FUSE 库有两个版本：`fuse2`（`fuse`）和 `fuse3`。一部分旧程序仍然依赖于 `fuse2`，但是其已经多年未维护，因此新的程序应当尽量使用 `fuse3`。

常见的 FUSE 文件系统包括[用户态的 NTFS 实现（NTFS-3G）](https://github.com/tuxera/ntfs-3g)、网盘/对象存储的挂载（例如 [Rclone](https://rclone.org/commands/rclone_mount/) 和 [S3FS](https://github.com/s3fs-fuse/s3fs-fuse)）、[SSHFS](https://github.com/libfuse/sshfs) 等。

可以使用你喜欢的编程语言编写 FUSE 文件系统，下面以 C 为例，在官方的 [example/hello.c](https://github.com/libfuse/libfuse/blob/c37518ff0bfff308e747a6989fe1a86857629e61/example/hello.c) 的基础上简化。在安装 `libfuse3-dev` 之后编写以下代码：

```c
#define FUSE_USE_VERSION 31

#include <errno.h>
#include <fuse.h>
#include <string.h>

static const char *filename = "hello";
static const char *contents = "Hello, world!\n";

static int hello_getattr(const char *path, struct stat *stbuf,
                         struct fuse_file_info *fi) {
  int res = 0;

  memset(stbuf, 0, sizeof(struct stat));
  if (strcmp(path, "/") == 0) {
    stbuf->st_mode = S_IFDIR | 0755;
    stbuf->st_nlink = 2;
  } else if (strcmp(path + 1, filename) == 0) {
    stbuf->st_mode = S_IFREG | 0444;
    stbuf->st_nlink = 1;
    stbuf->st_size = strlen(contents);
  } else {
    res = -ENOENT;
  }
  return res;
}

static int hello_readdir(const char *path, void *buf, fuse_fill_dir_t filler,
                         off_t offset, struct fuse_file_info *fi,
                         enum fuse_readdir_flags flags) {
  if (strcmp(path, "/") != 0)
    return -ENOENT;

  filler(buf, ".", NULL, 0, 0);
  filler(buf, "..", NULL, 0, 0);
  filler(buf, filename, NULL, 0, 0);

  return 0;
}

static int hello_open(const char *path, struct fuse_file_info *fi) {
  if (strcmp(path + 1, filename) != 0)
    return -ENOENT;

  if ((fi->flags & O_ACCMODE) != O_RDONLY)
    return -EACCES;

  return 0;
}

static int hello_read(const char *path, char *buf, size_t size, off_t offset,
                      struct fuse_file_info *fi) {
  size_t len;
  if (strcmp(path + 1, filename) != 0)
    return -ENOENT;

  len = strlen(contents);
  if (offset < len) {
    if (offset + size > len) {
      size = len - offset;
    }
    memcpy(buf, contents + offset, size);
  } else {
    size = 0;
  }

  return size;
}

static const struct fuse_operations hello_oper = {
    .getattr = hello_getattr,
    .readdir = hello_readdir,
    .open = hello_open,
    .read = hello_read,
};

int main(int argc, char *argv[]) {
  return fuse_main(argc, argv, &hello_oper, NULL);
}
```

可以看到，我们为自己的这个自制「文件系统」定义了四个方法：`getattr`（获取文件属性）、`readdir`（读取目录）、`open`（打开文件）和 `read`（读取文件），在方法中虚拟出了一个 `hello` 文件。

使用以下命令编译执行：

```shell
gcc fuse.c -Wall $(pkg-config fuse3 --cflags --libs) -o fuse
mkdir -p mountpoint
./fuse mountpoint
```

然后就可以看到 `mountpoint` 目录下多出了我们自定义的文件：

```console
$ ls mountpoint/
hello
$ cat mountpoint/hello 
Hello, world!
```

完成之后，记得解除挂载：

```shell
# fusermount 不需要 root 权限
fusermount -u mountpoint/
# 或者 umount，旧版本可能需要 root 权限
# umount mountpoint/
```

!!! tip "FUSE 的代价" {#fuse-overhead}

    用户态文件系统虽然方便，但是其代价之一是性能。FAST '17 的论文 [To FUSE or Not to FUSE: Performance of User-Space File Systems](https://www.usenix.org/conference/fast17/technical-sessions/presentation/vangoor) 对此做了详细的量化分析。

    此外，FUSE 在允许任意用户访问挂载点，并且需要应用定义 ACL 的情况下，[存在潜在的安全问题](https://github.com/libfuse/libfuse?tab=readme-ov-file#security-implications)，在生产环境使用时需要注意。

!!! tip "解决 FUSE 死锁问题" {#fuse-deadlock-solution}

    一些实现不佳的 FUSE 文件系统可能会出现死锁，此时文件系统进程和访问该文件系统的进程都会陷入内核中，无法用常用的 SIGKILL 信号终止。

    ??? note "一个死锁的代码例子：FUSE 文件系统实现访问自身的路径" {#fuse-self-access-deadlock}

        ```c
        #define FUSE_USE_VERSION 31

        #include <assert.h>
        #include <stdio.h>
        #include <stdlib.h>
        #include <fuse.h>
        #include <string.h>
        #include <dirent.h>

        static char *real_path = NULL;

        static int hello_getattr(const char *path, struct stat *stbuf,
                                struct fuse_file_info *fi) {
          int res = 0;

          memset(stbuf, 0, sizeof(struct stat));
          // DEADLOCK!
          // Accessing myself in the getattr function
          DIR *d = opendir(real_path);
          struct dirent *entry = readdir(d);
          // OK, impossible to reach here
          assert(0);
          return res;
        }

        static const struct fuse_operations hello_oper = {
          .getattr = hello_getattr,
        };

        int main(int argc, char *argv[]) {
          if (argc < 2) {
            fprintf(stderr, "Usage: %s <mountpoint>\n", argv[0]);
            return 1;
          }
          real_path = realpath(argv[1], NULL);
          return fuse_main(argc, argv, &hello_oper, NULL);
        }
        ```

    上述程序在运行后，访问路径会卡死，该进程也无法正常被 wait 回收，挂载点也无法 umount：

    ```shell
    $ ./deadlock mountpoint/
    $ ls mountpoint/
    （卡住）
    ```

    ```shell
    $ ps aux | grep deadlock
    username     150911  0.0  0.0 748452  1584 ?        Ssl  16:09   0:00 ./deadlock mountpoint/
    username     151414  0.0  0.0   9556  5960 pts/3    S+   16:10   0:00 grep --color=auto deadlock
    $ kill -9 150911
    $ ps aux | grep deadlock
    username     150911  0.0  0.0      0     0 ?        Zsl  16:09   0:00 [deadlock] <defunct>
    username     151555  0.0  0.0   9556  5804 pts/3    S+   16:12   0:00 grep --color=auto deadlock
    $ fusermount -u mountpoint/
    fusermount: failed to unmount /path/to/mountpoint: Device or resource busy
    ```

    此时需要使用内核 FUSE 暴露的控制接口强制关闭连接，详情参见[内核文档中 FUSE 的介绍](https://docs.kernel.org/filesystems/fuse.html)：

    ```shell
    $ ls /sys/fs/fuse/connections/
    1292/  1327/  1381/
    $ cat /sys/fs/fuse/connections/1381/waiting
    21
    $ # waiting 的值非 0，表明现在 1381 连接有进程在等待
    $ # 正常情况下 waiting 的值应该是 0，如果持续为非 0，那么就可能出现了连接卡死的问题
    $ echo 1 | sudo tee /sys/fs/fuse/connections/1381/abort
    1
    $ fusermount -u mountpoint/
    ```

[^sector]: 当然了，「扇区」的概念在现代磁盘，特别是固态硬盘上已经不再准确，但是这里仍然使用这个习惯性的术语。
[^sector-size]: 扇区的大小（特别是现代磁盘在实际物理上）不一定是 512 字节，但在实际创建分区时，一般都是以 512 字节为单位。
[^esp-mountpoint]: [The Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/#mount-points)
[^xfs_growfs]: [xfs_growfs(8)][xfs_growfs.8]: A filesystem with only 1 AG cannot be shrunk further, and a filesystem cannot be shrunk to the point where it would only have 1 AG.
[^zfs-win]: [OpenZFS on Windows](https://github.com/openzfsonwindows/openzfs) 项目已经有些年头了，但其仍然为 Beta 状态，虽然一般不会发生导致数据丢失的问题，但仍然存在系统崩溃问题，因此不推荐在生产环境使用。

## 引用来源 {#references .no-underline}

- [Device file (Arch Wiki)](https://wiki.archlinux.org/title/Device_file)
- [Device file (Wikipedia)](https://en.wikipedia.org/wiki/Device_file#Block_devices)
