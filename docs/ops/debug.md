---
icon: material/bug
---

# 问题调试

!!! note "主要作者"

    [@taoky][taoky]

!!! success "本文已完成"

本部分介绍调试问题时的一般思路和方法。
请注意本部分无法面面俱到，因此只能够提供一些在运维上常用的方法，具体问题需要具体分析。

本文的部分内容可能会与其他部分的内容存在一定重复。

## 快速检查单 {#quick-checklist}

以下提供在系统遇到异常情况时，可以快速检查的一些项目：

- 系统负载
    - `uptime` 可以查看系统在过去 1 分钟、5 分钟、15 分钟的平均负载——这里的「负载」指的是正在等待 CPU 的进程数量（包括陷入不可中断睡眠的进程，大多数情况下处于这种状态的进程都在等待磁盘 I/O）。
    - [PSI（Pressure Stall Information）信息](https://docs.kernel.org/accounting/psi.html)可以确认系统的具体的压力情况。在 `/proc/pressure` 目录下可以看到 CPU、I/O、IRQ 以及内存的压力情况。只要有一个或多个进程需要缺少某种资源而等待，那么对应的时间就会被计入 `some` 行中；如果所有的进程都因为缺少某种资源而等待，那么对应的时间就会被计入 `full` 行中。`some` 和 `full` 中的 `avg10`、`avg60`、`avg300` 分别表示过去 10 秒、60 秒、300 秒的等待时间百分比（0 到 100）。
        - PSI 可以精确到 [cgroup](./virtualization/container.md#cgroups)——每个 cgroup 下的 `*.pressure` 就是对应的压力信息。
    - `htop` 可以快速查看系统的 CPU、内存（包括 swap）以及进程情况。在进程数量很多的时候，`top` 的性能会更好一些（虽然易用性不如 `htop`）。
    - `iostat -x 1` 可以每隔 1 秒输出一次磁盘 I/O 情况。
- 系统日志
    - `journalctl -f`
    - `dmesg -w`
    - 检查硬件是否发生错误：`ras-mc-ctl --summary`，需要提前安装 `rasdaemon` 包。
- 资源使用情况
    - `df -h` 可以查看磁盘空间使用情况。
    - `iotop` 可以按进程查看磁盘 I/O 情况。
        - iotop 有两个不同的版本，在各个发行版中一般分为 `iotop` 和 `iotop-c`。前者已经停止维护，因此**推荐安装 `iotop-c`**。
    - `iftop` 可以查看对应接口到每个远端 IP 的网络流量情况。
        - 如果需要按进程查看网络流量情况，可以使用 `nethogs`。
        - 如果只需要接口的总数据，可以使用 `bmon`。

### 部分常见问题处理 {#faq}

#### 使用 SysRq 快捷键应对几乎/完全无法操作的系统 {#sysrq}

不幸的是，有些时候出现问题的系统会卡在那里，无法操作，这可能是因为内存几乎已满（OOM），出现了大量 I/O 操作，也有可能是内核崩溃或是硬件问题。如果内核仍然在运行，可以尝试使用 SysRq 快捷键做一些操作。如果机器没有 SysRq 按键（例如笔记本电脑），可以使用 PrintScreen 键代替。

根据发行版配置的不同，默认情况下仅允许有限的 SysRq 操作，可以向 `/proc/sys/kernel/sysrq` 写入 1 来运行全部操作，或者自行计算允许的操作，详情见 [Linux 内核文档的「Linux Magic System Request Key Hacks」部分](https://docs.kernel.org/admin-guide/sysrq.html#how-do-i-enable-the-magic-sysrq-key)。需要在 sysctl 配置中设置 `kernel.sysrq=1` 以持久化相应设置。

!!! note "sysctl 持久化路径" {#sysctl-path}

    在使用 systemd 的系统上，`systemd-sysctl.service` 会在启动时加载 sysctl 配置。[从 Debian 13 开始，它不会再读取 `/etc/sysctl.conf`](https://www.debian.org/releases/trixie/release-notes/issues.html#etc-sysctl-conf-is-no-longer-honored)。因此，相关的持久化配置需要写入到 `/etc/sysctl.d/` 目录下。

最常见的 SysRq 系列指令为 REISUB（即 busy 的比较级 busier 反过来），即按顺序按下 Alt+SysRq+R、E、I、S、U、B，分别对应的操作为：

- (un)R(aw)：修改键盘模式到 ASCII（XLATE），一般用于从 X 桌面环境夺取键盘控制。
- t(E)rm：发送 SIGTERM 信号给所有进程。
- k(I)ll：发送 SIGKILL 信号给所有进程。
- (S)ync：将所有已挂载文件系统的缓冲区数据写入磁盘。
- (U)nmount：重新挂载所有文件系统为只读模式。
- re(B)oot：重启系统。

如果确信问题是由于某些进程占用大量内存导致的，可以使用 Alt+SysRq+F 来触发内核的 OOM Killer。

另外，向 `/proc/sysrq-trigger` 写入字符也可以触发对应的操作。其他内容可以参考以上内核文档链接。

!!! lab "测试 kdump" {#test-kdump}

    Debian 的 `kdump-tools` 包可以帮助配置在内核崩溃（kernel panic）时自动进入 kdump 的备用内核，以便在硬盘上存储内核的 coredump 等调试信息。尝试在测试环境安装 `kdump-tools`，并使用 SysRq 触发内核崩溃，验证配置的有效性。

#### 缓解内存压力 {#memory-pressure}

通过配置用户态 OOM Killer，以及配置好 swap 与内存压缩，可以有效缓解内存满时系统卡顿、几乎无法操作的问题。

##### 用户态 OOM Killer {#userspace-oom-killer}

Linux kernel 包含一个 OOM Killer 机制，当内存不足时，OOM Killer 会给程序打分，选择分数最高的进程杀死。但是，在 OOM Killer 介入之前，内核会尽可能尝试通过回收缓存等方式满足内存需求，而如果缓存数据是非常频繁使用的，那么就会频繁出现在回收缓存之后又读取回来的情况，会极大地占用 IO 资源，导致系统变得几乎不可用，但是又由于回收操作确实释放了内存，所以 OOM Killer 不会介入。

用户态 OOM Killer 可以很大程度缓解这个问题，最常用的两个实现如下：

systemd-oomd

:   systemd-oomd 的思想源于 Meta 的 [oomd](https://github.com/facebookincubator/oomd)，可以看作是 oomd 的简化版本。其在最近的发行版中一般预装。它以 cgroup 为单位，根据内存的 PSI 信息与物理内存和 swap 占用比例判断，如果 PSI 在一段时间内超过设置的阈值，或者物理内存和 swap 的占用比例都超过阈值，就会将对应的 cgroup 杀死。如果使用 systemd-oomd，建议开启 swap，以便为 systemd-oomd 提供足够的响应时间处理。

    由于 systemd-oomd 以 cgroup 为单位处理，因此在桌面环境下需要确定桌面环境可以正确将每个应用放在独立的 cgroup 中（GNOME、KDE 等现代桌面环境是没有问题的）；在服务器场景下，如果你有使用 tmux 等工具的习惯，那么可能需要配置让它们的每个窗口都在不同的 cgroup 中（例如配置 tmux 的 `default-command` 为 `systemd-run --user --scope bash`），否则在运行了过分占用内存的程序后，oomd 会将整个 tmux cgroup 杀死。

    systemd-oomd 是 opt-in 的——需要主动在 systemd 相关 unit 中添加相关配置，systemd-oomd 才会处理。可以使用 `oomctl` 命令获取当前 systemd-oomd 状态，检查 "Swap Monitored CGroups" 与 "Memory Pressure Monitored CGroups" 是否包含需要监控的 systemd unit。诸如 Debian、Fedora 等发行版均做了相关的预配置。

    在 unit 文件中配置 [`ManagedOOMSwap` 和 `ManagedOOMMemoryPressure`][systemd.resource-control.5#ManagedOOMSwap] 可以控制 systemd-oomd 是否监控对应 unit（cgroup）的 Swap 使用与内存压力。`/etc/systemd/oomd.conf` 文件可以调整 systemd-oomd 的全局行为。其中 `SwapUsedLimit` 参数（默认为 90%）虽然名称中包含 "Swap"，但它**同时适用于物理内存和 Swap 空间**。
    
    systemd-oomd **触发**的条件是：内存压力（PSI）超过 `DefaultMemoryPressureLimit` **或** (物理内存使用率 > `SwapUsedLimit` **且** Swap 空间使用率 > `SwapUsedLimit`)。

    !!! note "为什么设置 `ManagedOOMSwap=kill` 之后，`oomctl` 显示的 cgroup swap 使用量和实际不相符？" {#oomctl-cgroup-swap-mismatch}

        `oomctl` 显示的 cgroup 统计信息是从 systemd-oomd 内部读取的（不是实时从 cgroup 读取的），而 ["Swap Monitored CGroups" 中的 cgroup 只会在**加入 systemd-oomd 监控的时候**读取 swap 使用情况](https://github.com/systemd/systemd/blob/0b2d1203cbcc9a1ce5ec4c26d86070eaac0ccba5/src/oom/oomd-manager.c#L472-L475)，因此大概率和 `oomctl` 执行时候的情况是不同的。"System Context" 下显示的内存使用情况是最新的。

    触发后，systemd-oomd 需要**选择**一个 cgroup 来杀死。当触发条件为 `SwapUsedLimit` 时，systemd-oomd 会杀死占用 swap 最高且占用量超过 5% swap 的 cgroup；当触发条件为内存 PSI 达到设置阈值时，systemd-oomd 首先会根据 `pgscan` 值的增长率（两次采样之间的差值）选择，如果相同，则选择内存使用最大的一项。

    !!! note "为什么不选择 PSI 最大的 cgroup 杀死？" {#why-not-kill-cgroup-with-highest-psi}

        PSI 是一个很好的衡量压力的参数，但是在整个系统内存极度紧张的情况下，所有 cgroup 的内存 PSI 都会很高，此时 PSI 最大的 cgroup 不一定就是资源占用最大的罪魁祸首。

        `pgscan` 是 cgroup 的 `memory.stat` 中的一个计数器，记录着对该 cgroup，内核回收内存页面时扫描过的页的数量，如果这个值快速增长，那么就代表内核为了给这个 cgroup 找内存空间，进行了大量的扫描操作，把对应的 cgroup 杀掉就能够缓解这一项压力。

    在物理内存较大的服务器上，默认的 90% `SwapUsedLimit` 可能过早触发 OOM Killer，影响正常使用。此时可以考虑将其调整至更高的值，例如 95% 或 98%，根据实际物理内存大小预留一部分即可。另外，可能有一点不符合预期的是，在设置 `SwapUsedLimit` 的时候，会首先 kill 占用 swap 最多的 cgroup，而不是占用内存最多的 cgroup，因此可能会出现占用了最多的内存的 cgroup 并没有被 kill，而是占用比较少内存的 cgroup 被 kill 了。

    ??? example "Debian 13 中的 systemd-oomd 配置" {#debian-13-systemd-oomd-configuration}

        Debian 13 的默认配置为：在用户 service 下，如果内存压力超过 50%，则杀死压力最大的 cgroup；默认不监控 swap 使用量（与 Debian 12 的行为不同）。这里 `ManagedOOMSwap` 的 `auto` 代表默认不监控，除非在其上层有 cgroup 将这个属性设置为了 `kill`。

        ```ini title="/usr/lib/systemd/system/-.slice.d/10-oomd-root-slice-defaults.conf"
        [Slice]
        ManagedOOMSwap=auto
        ```

        ```ini title="/usr/lib/systemd/system/user@.service.d/10-oomd-user-service-defaults.conf"
        [Service]
        ManagedOOMMemoryPressure=kill
        ManagedOOMMemoryPressureLimit=50%
        ```

        内存压力超过阈值时，采取措施的时间从默认的 30s 降低到了 20s：

        ```ini title="/usr/lib/systemd/oomd.conf.d/10-oomd-defaults.conf"
        [OOM]
        DefaultMemoryPressureDurationSec=20s
        ```

    ??? example "Fedora 44 中的 systemd-oomd 配置" {#fedora-44-systemd-oomd-configuration}

        Fedora 44 由 `systemd-oomd-defaults` 包提供的的默认配置为：在系统和用户 slice 下，如果内存压力超过 80%，则杀死压力最大的 cgroup。

        ```ini title="/usr/lib/systemd/system/system.slice.d/10-oomd-per-slice-defaults.conf"
        [Slice]
        ManagedOOMMemoryPressure=kill
        ManagedOOMMemoryPressureLimit=80%
        ```

        ```ini title="/usr/lib/systemd/user/slice.d/10-oomd-per-slice-defaults.conf"
        [Slice]
        ManagedOOMMemoryPressure=kill
        ManagedOOMMemoryPressureLimit=80%
        ```

        内存压力超过阈值时，采取措施的时间也从默认的 30s 降低到了 20s：

        ```ini title="/usr/lib/systemd/oomd.conf.d/10-oomd-defaults.conf"
        [OOM]
        DefaultMemoryPressureDurationSec=20s
        ```

[earlyoom](https://github.com/rfjakob/earlyoom)

:   earlyoom 使用 [mlock(2)][mlock.2] 来保证在内存不足时其本身仍然可以响应。它会定时检查内存使用情况，如果内存不足，则杀死内核评估 oom 分数最高的进程。

    earlyoom 可以配置在杀死进程后执行命令（例如提示用户有进程被杀死）。Vlab 项目即做了相关的配置，通过结合 zenity 弹出对话框，效果如下：

    ![earlyoom in Vlab](../images/vlab-earlyoom.png)

!!! question "tmpfs?" {#tmpfs}

    思考这个问题：如果某个在容器中的进程错误地向 tmpfs 写入了大量数据导致内存不足，systemd-oomd 可以解决这个问题吗？earlyoom 呢？

还有很多其他的实现，在 [nohang 的 README](https://github.com/hakavlad/nohang?tab=readme-ov-file#solution) 中有相关整理，可以作为参考。

!!! note "应用开发者怎么知道当前内存等资源使用是否紧张呢？" {#how-app-developers-know-resource-tightness}

    以下以 GLib 和 systemd 为例介绍，不使用 glib 与 systemd 用户库的程序也可以自行实现相关的方式。[GLib](https://gitlab.gnome.org/GNOME/glib) 是 Linux 下大量 C 与 C++ 应用使用的基础库，特别是在 GNOME/GTK 生态中随处可见。它的 [GMemoryMonitor](https://docs.gtk.org/gio/iface.MemoryMonitor.html) 结构体实现了检测系统内存是否紧张的功能，并允许通过 GLib 的信号机制在内存紧张时执行自定义的函数（需要应用开发者主动使用）。除了传统的定时轮询以外，它也支持其他获取内存使用情况的接口。

    在 Linux 支持 PSI 之前，[`low-memory-monitor`](https://gitlab.freedesktop.org/hadess/low-memory-monitor) 包会在 [DBus](../advanced/desktop.md#dbus) 上暴露 `org.freedesktop.LowMemoryMonitor` 接口，在内存不足时发送信号。不过目前的系统已经基本不再采用这个方案。内核暴露的 PSI 文件允许应用通过打开对应文件的方式[写入来注册 trigger](https://docs.kernel.org/accounting/psi.html#monitoring-for-pressure-thresholds)，在满足条件的情况下，应用在 PSI 文件上的 `poll()` 会被触发。针对不能获取到 PSI 文件的沙盒场景，[Portal](../advanced/desktop.md#portal) 也提供了 [`org.freedesktop.portal.MemoryMonitor`](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.MemoryMonitor.html) 接口。

    [Systemd 也提供了对应的支持](https://systemd.io/PRESSURE/)，会在程序启动时设置相关的环境变量，以此在内存、CPU、IO 资源不足的情况下让应用知晓。其中 CPU 与 IO 的支持需要在 systemd 261 版本后，Debian 13 的 systemd 不支持。对目前大部分发行版的默认配置来说，相关的 `PressureWatch` 配置都是 `auto`，因此：

    - 默认内存统计（`MemoryAccounting`）是启用的，相关环境变量会设置。
    - CPU 统计在 cgroup 中总是启用的，因此在 unit 配置了 CPU 限制时，相关环境变量才会设置。
    - 默认 IO 统计（`IOAccounting`）是关闭的，不会设置对应的环境变量。

    效果类似如下，对 systemd 启动的 unit，可以看到有 `MEMORY_PRESSURE_WRITE` 和 `MEMORY_PRESSURE_WATCH` 两个环境变量设置。

    ```console
    $ run0
    # env | grep PRESSURE
    MEMORY_PRESSURE_WRITE=c29tZSAyMDAwMDAgMjAwMDAwMAA=
    MEMORY_PRESSURE_WATCH=/sys/fs/cgroup/user.slice/run-p1162-i4807.service/memory.pressure
    ```

    之后应用内部使用 [`sd_event_add_memory_pressure`][sd_event_add_memory_pressure.3] 等函数即可注册对应的 handler。有一些通用的方式可以释放内存，例如对使用 glibc 的程序来说，[`malloc_trim`][malloc_trim.3] 可以释放堆中已经 `free` 但是还没有归还给系统的内存空间；对诸如 Python、Go 这类利用垃圾回收的语言则可以触发 GC 来释放内存。不过很不幸的是，以上介绍的所有内容几乎都需要应用开发者主动调用，而不是相关库或 runtime 的默认行为。

##### Swap、Zram 与 Zswap {#swap-zram-zswap}

此外，配置 swap 与内存压缩也会对内存不足（高内存压力）的场景有很大帮助，有关 swap 的简单介绍可参考[分区与文件系统](./storage/filesystem.md#swap)的有关部分。

传统上，Linux 系统管理员可能会倾向于禁用 swap，因为过去的经验认为，因为磁盘性能远低于内存，使用 swap 会导致系统变慢，并且在内存不足时会让内核的 OOM Killer 更慢介入。但是这种观点目前被认为是过时的，详情可阅读 [In defense of swap: common misconceptions](https://chrisdown.name/2018/01/02/in-defence-of-swap.html)（中文版：[替 swap 辩护：常见的误解](https://farseerfc.me/zhs/in-defence-of-swap.html)）。

!!! note "tl;dr：为什么 swap 是有必要的？" {#tl-dr-why-swap-is-necessary}

    上述文章中一个重要的观点是：swap 对高效的内存管理来说是有必要的。

    系统中的内存可以大致分成两种：文件页内存（干净的文件页丢了还可以从磁盘再读取，脏的文件页丢弃之前需要先写回到磁盘上）和匿名内存（磁盘上没有对应的文件，不能直接丢掉）。在 swap 存在的情况下，内核可以将很少被访问的匿名内存换页到磁盘上：

    - 在内存没什么压力的情况下，空闲的内存可以更多存储诸如文件缓存等内容。
    - 如果内存压力增大，在有 swap 的情况下，文件页内存和匿名内存都可以被回收，这允许系统将访问最不频繁的内存页回收掉，留出更多的内存空间给新增的需求；而在没有 swap 的情况下，只有文件页内存可以被回收——如果不得不回收脏页的话，就必须等待脏页写入到磁盘上；如果丢掉的是包括代码文件页在内的热文件页，那么很快就要再读回来，导致频繁的磁盘 I/O 读写（换句话说，内存的速度在这种情况下，就更容易退化成磁盘的速度）。只有在实在找不到能够回收的内存页的时候，内核的 OOM Killer 才会被激活，此时系统已经卡住很长时间了。

!!! note "kswapd" {#kswapd}

    kswapd 是 Linux 中负责内存回收的内核线程。简单来说，内核为系统内存设置了高（high）、低（low）和最小（min）水位线。当系统剩余可用（free）内存小于 low 时，kswapd 就会在后台工作回收内存，直到 free 达到 high 为止。如果情况更糟糕，小于 min 的话，就会进入直接回收（direct reclaim），此时所有程序的内存分配请求都需要先进行内存回收操作，可以发现大多数程序的运行速度会很明显变慢。如果仍然没有改善，那就只能内核 OOM Killer 出场了。

    实际情况下由于 NUMA、硬件设备 DMA 等的存在，内存空间会分成多个不同的 zone，每个 zone 有不同的水位线。可以阅读 farseerfc（上文《替 swap 辩护》一文的翻译者）的[关于 swap 的一些补充](https://farseerfc.me/zhs/followup-about-swap.html) 了解。

此外，内核的 zram 与 zswap 功能以不同的方式在 swap 系统基础上实现了内存压缩的功能，在内存紧缺的情况下很有帮助。其中 zram 是一个虚拟的可以当作 swap 使用的设备（`/dev/zramX`），而 zswap 是 Linux 内存管理子系统的一部分，在磁盘 swap 前面作为一层压缩缓存。两者都是在系统尝试将内存页换页到 swap 的过程中介入，压缩并存储到物理内存上。

在配置前，请先阅读 [Debunking zswap and zram myths](https://chrisdown.name/2026/03/24/zswap-vs-zram-when-to-use-what.html) 了解适合自己的环境的方案。简单来说：

- 如果已经有在磁盘上的 swap 了，那么除非你很熟悉 zram，否则**不要使用 zram**，总是使用 zswap。可以查看 `/sys/module/zswap/parameters/enabled` 确认是否开启了 zswap（写入 1 可以开启，0 可以关闭）。对没有默认启用 zswap 的内核，需要在内核命令行参数中添加 `zswap.enabled=1` 等参数配置。
    - zswap 能够压缩的内存受到磁盘 swap 大小和物理内存大小限制。前者决定了能够处理多少压缩前的内存大小，后者决定了 zswap 的 pool 的大小，即多少压缩后的内容可以存储在内存里面（默认 20%）。针对前者的限制，内核社区有设计出[「虚拟 swap 空间」](https://lwn.net/Articles/1059201/)的想法，但是距离进入主线内核仍然有距离。
    - cgroup 的 `memory.zswap.writeback` 可以控制 zswap 是否写回到 swap。有关 systemd 与 zswap writeback 有关的设置，可参考 [Arch Wiki](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Disable_zswap_writeback_to_use_the_swap_space_only_for_hibernation)。
- 如果真的不想在磁盘上开 swap（例如嵌入式环境，或者由于隐私考虑不希望内存数据落盘的场景），那么使用 zram 的同时，需要设置好用户态 OOM Killer，根据 PSI 压力来避免系统锁死。可以使用 `systemd-zram-generator` 包帮助配置 zram。
    - 和 zswap 不同，zram 的空间可以说是「虚空」创建出来的，并且内存管理子系统对此不知情。如果压缩率不达预期，或者 zram 大得离谱，有可能会出现在内存紧张时内核以为 swap 还有很多空间，结果一直在尝试塞数据到实际已经满了的 zram 里面的场景。作为参考，Fedora 默认配置下限制 zram size 为 min(ram / 2, 4096) MB，并且启用了 systemd-oomd。在 zram 大小限制和用户态 OOM Killer 两道防线下，即使内存数据完全无法压缩，也不至于出现灾难性的卡死。

!!! note "为什么 zram + swap 不是合理的选择？" {#why-zram-plus-swap-is-not-recommended}

    如果配置过 zram 的话，会注意到系统使用的 swap 有优先级的顺序：

    ```console
    $ swapon --show
    NAME           TYPE        SIZE USED PRIO
    /dev/nvme0n1p2 partition   4.1G   0B   -1
    /dev/zram0     partition 984.5M 3.5M  100
    ```

    看起来一切都很合理，但是其下隐藏着致命的问题：如果 `/dev/zram0` 满了之后会怎么样？此时所有的换页请求都会涌入磁盘的 swap，**即使 zram 中可能有很多页已经冷了**，这些冷页也不会被主动换出到磁盘，让出空间出来！因为对内核的内存管理子系统来说，zram 和磁盘 swap 唯一的区别就是优先级不同，它没有在不同优先级的 swap 之间维护好冷热页的义务。而 zswap 不同的地方在于，作为内存管理子系统的一部分，它内部维护好了 LRU，当 zswap 满了的时候，它能将冷掉的页放在实际的磁盘 swap 上面，把空间让给更热、更值得被压缩的内容。

    Zram 虽然支持设置 writeback 设备，允许写回长时间没有访问的页面到指定的块设备文件，但是与 zswap 不同，zram 的 writeback 不会自动触发。作为 zram 最著名的用户，[AOSP 的内存管理 daemon 会定时进行 zram writeback](https://source.android.com/docs/core/perf/mmd#zram-writeback-policy)。但是 Android 移动设备和桌面、服务器的 workload 有很大差异，因此在这种情况下，仍然建议选择 zswap 方案，除非你愿意花时间自己写 daemon 定时触发 writeback，并且花上更多的时间调优。

!!! note "查看内存压缩情况" {#check-memory-compression}

    针对系统全局来说，zram 可以用 `zramctl` 查看每个 zram 设备压缩了多少内容，zswap 则可以在 `/sys/kernel/debug/zswap/` 查看整体的指标。不过它们都查看不了某个进程的情况——进程显示的 swap 占用空间是压缩之前的空间。

    zram 没有方式查看非全局的内存压缩信息。而 cgroup 提供了对 zswap 的支持，`memory.zswap.current` 记录了对应 cgroup 在 zswap 的 pool 里面使用了多少压缩后的内存。

#### 系统无法启动 {#unbootable-system}

系统启动失败可能会有各种各样的原因，因此以下只能够提供对一部分情况有帮助的信息。

如果你无法看到 GRUB 界面，或者确定已经无法从硬盘引导到可以收拾残局的状态，那么建议使用 LiveCD/USB 启动系统（和安装系统的方式类似）进行救援操作。这里建议使用 Arch Linux 的安装镜像（又称为 archiso），因为：

- 内核较新，对较新的硬件支持较好
- 占用空间小
- `arch-chroot` 工具可以方便地 chroot 到安装的系统中，以便执行操作
    - 如果不使用 `arch-chroot`，在 chroot 进入系统前就需要手动挂载 `/proc`、`/sys`、`/dev` 等文件系统、配置 `/etc/resolv.conf` 等等，比较麻烦。

如果 archiso 还是太大（例如在某些 IPMI 环境下，无法使用太大的 ISO 文件），在有有线网络的情况下可以考虑使用 PXE 环境（直接使用 iPXE 的 ISO，或是集成的诸如 [netboot.xyz](https://netboot.xyz/) 等服务）。[科大亦提供了公开的 PXE 启动服务](https://pxe.ustc.edu.cn)。

如果可以看到 GRUB 界面，但是发现进入系统时卡死且没有详细的错误信息，那么需要在 GRUB 界面中按下 `e` 键，编辑对应的启动项，删除 `linux` 这一行的 `quiet` 和 `splash` 选项。发行版可能会默认包含这些选项，以减小启动时的输出信息，以及显示漂亮的启动动画（如果有），但是这会影响到问题调试。

此外一些常见的调试用参数可以参考[系统启动程序](booting.md#kernel-cmdline-example)中对于常见内核命令行参数的介绍。

诸如 Debian 等发行版会额外生成 recovery 的启动项，会配置进入单用户模式（single user mode），可以尝试使用这个选项进入系统。或者编辑启动项，添加 `init=/bin/bash` 也可以。

## 服务状态与日志 {#status-and-logs}

### 日志简介 {#logs-intro}

当出现异常，登录系统后，第一件事情可能是检查当前系统的服务状态。
`systemctl --failed` 可以列出当前失败的服务。
如果显示大量服务失败，那么说明可能遇到了比较严重的问题，例如磁盘已满等。
可以先尝试将失败的服务恢复。`systemctl status` 可以列出当前系统中的 cgroup 情况（约等于所有正在运行的服务以及进程的树）。

检查日志内容也是检查、排除问题的重要步骤。
现代基于 systemd 的 Linux 系统的日志通常由 systemd-journald 负责管理。
以下是常用的命令：

- `journalctl -b`: 查看本次开机的日志。在 `-b` 后加上 `-1`/`-2` 等可以查看上次/上上次等的开机日志。
- `journalctl --since "1 hour ago"`: 查看最近一小时的日志。
- `journalctl -u xxx.service`: 查看某个服务的日志。
- `journalctl -f`: 实时查看日志。
- `journalctl -b -k`: 查看本次启动的内核态日志。
  `dmesg` 的命令虽然也可以查看，但是因为内核内存有限，所以可能看不到较早的内核态日志信息。
  journald 会帮我们持久化内核态日志信息。

journalctl 默认会使用 pager（换句话说，`less`）显示日志，当然也可以后面接个 `| grep ...` 来过滤日志。
此外，如果使用了用户服务（user service），那么检查用户服务的状态或者日志时，需要加上 `--user` 参数。

!!! comment "@taoky: journald 的一点吐槽" {#journald-complaint}

    首先……journald 看日志太慢了，日志很多的话实在是慢。而且 `systemctl status xxx.service` 因为要显示最近几条日志，也跟着慢——在 mirrors 服务器上甚至要一分多钟才能显示出服务状态。关于这个问题，可以阅读以下讨论:

    - <https://github.com/systemd/systemd/issues/2460>
    - <https://github.com/systemd/systemd/pull/29261>
    - <https://github.com/systemd/systemd/pull/30209>

    如果你发现自己的环境有类似的问题，可以添加 `-n 0` 参数，让 `systemctl` 不再输出日志来绕过。

    然后，journald 设置按照时间的 retention 也不太方便。比如说，如果想保留 180 天的日志的话，怎么设置 journald 呢？`MaxRetentionSec` 似乎不够……

    最后一点是，如果要实时看内核态日志，我更推荐用 `dmesg -w`，因为颜色更好看一些。

大部分的 Debian 系统会预装 rsyslog，它会将 journald 的日志转发到 `/var/log/syslog`，可以直接使用常规的命令行文本处理工具分析。
其他一些软件可能也不会使用 journald，而是直接将日志写入到 `/var/log/` 目录下的文件中，例如 nginx。

logrotate 会定期（一般是每天，或者文件足够大的时候，请参考 `/etc/logrotate*` 对应的配置）「轮转」（rotate）日志文件：
这是一个将旧日志压缩，更旧的日志删除的过程。为了分析被压缩过的历史日志，可以使用对应压缩软件提供的工具，例如 `gz` 格式对应 `zcat`/`zgrep`，`xz` 格式对应 `xzcat`/`xzgrep`，`zst` 格式对应 `zstdcat`/`zstdgrep` 等等。

!!! tip "某段日志/错误信息是从哪个程序的源代码中的哪里输出的？" {#find-source-of-log-message}

    在排查问题时，有时候会需要去搞清楚是什么东西在哪里输出了我们看到的错误信息。此时可以考虑使用代码搜索网站，最常见的选择有：

    - GitHub 代码搜索（需要登录），直接在搜索框输入即可。
    - [Debian Code Search](https://codesearch.debian.net/)，可以搜索 Debian 系统中所有包的源代码。

    某些大型程序也有专门的搜索网站，例如 [Chromium Code Search](https://source.chromium.org/chromium)。

### Kernel panic 与 pstore {#kernel-panic-and-pstore}

当内核遇到不可恢复的致命错误时，就会发生「内核恐慌」，即 kernel panic，表示内核崩溃，无法继续操作。
默认情况下，kernel panic 的时候会打印出报错信息，然后需要人工重启。
然而，对于实验室炼丹炉或者不易远程操作的服务器等一些场景来说，管理员可能更希望服务能够尽快恢复，此时可以通过设置 `kernel.panic` 这一项 sysctl 参数实现在 panic 时的自动重启，但这也使得管理员无法及时地在终端上看到重启前最后的 panic 信息。

**pstore**（Persistent Storage）是一个内核特性，用于在系统崩溃时保存报错信息，以供后续分析。
pstore 支持多种存储后端，包括一小段专门划分的内存区域（称为 [ramoops](https://docs.kernel.org/admin-guide/ramoops.html)）、ACPI ERST 表以及 UEFI 变量存储区域等。
存储后端通常能够提供至少 64 KiB 的存储空间，足够保存数百行 dmesg（默认保留最后 10 KiB）及其他状态信息。
默认情况下，Linux 会在 `/sys/fs/pstore` 的位置挂载 pstore 文件系统，管理员可以通过此目录查看 pstore 中存储的日志。
pstore 模块本身的参数也通过 sysfs 暴露，例如可以通过 `/sys/module/pstore/parameters/backend` 的内容确认当前 pstore 选用的存储后端。

!!! tip "ACPI ERST" {#acpi-erst}

    可以使用以下命令验证硬件是否支持 ACPI ERST：

    ```shell
    ls /sys/firmware/acpi/tables/ | grep ERST
    ```

!!! note "UEFI 变量存储可能不会被默认启用" {#uefi-variable-storage}

    UEFI 变量存储区域的空间是有限的，并且非常不幸的是，UEFI 固件的编写者不少都没有恰当处理**变量存储区域被写满**的情况。这意味着，一旦这种情况发生，那么**系统就可能变砖，无法正常启动**。因此内核提供了 `CONFIG_EFI_VARS_PSTORE_DEFAULT_DISABLE` 选项，如果它被启用，那么内核就不会默认使用 UEFI 变量存储区域作为 pstore 的存储后端。

    视内核与发行版配置，可以使用 `zcat /proc/config.gz | grep PSTORE` 或 `cat /boot/config-$(uname -r) | grep PSTORE` 来检查当前内核是否启用了 pstore 以及相关配置情况。

!!! note "ramoops 能够保留数据吗？" {#ramoops-data-retention}

    pstore 的 ramoops 后端无法突破物理规律——如果机器断电重启了，那么（易失性）内存里的数据就自然没了。在不断电重启的情况下，内存是否会被清空取决于硬件实现。

!!! tip "kdump" {#kdump}

    如果无法使用 pstore，kdump 机制也可以作为替代方案。kdump 需要在启动时占用一块内存空间存储备用内核等信息。在 kernel panic 时，kernel 会 kexec 到备用内核上，备用内核此时就可以获取到内核的 coredump、dmesg 等信息。Debian 可以使用上文提到的 `kdump-tools` 包来配置 kdump。

然而，pstore 的容量是有限的，因此 **systemd-pstore** 服务会在启动时自动将 pstore 的内容归档至 `/var/lib/systemd/pstore`，以便腾出空间，同时保留记录供管理员查阅。
也就是说，如果你在重启后发现 `/sys/fs/pstore` 是空的，那么你应该去查看 `/var/lib/systemd/pstore`。

## procfs 与 strace {#procfs-and-strace}

`/proc`（procfs）是内核以文件系统形式向用户空间提供的查看、管理进程状态的接口。
其中 `/proc/self` 指向了访问文件的当前进程的信息，`/proc/<pid>` 则指向了 PID 对应进程的信息。
常关注的信息（不会直接从 `htop` 等获得的信息）有：

- `cwd` 与 `exe`：程序的当前工作目录与可执行文件路径
- `fd` 目录包含了所有程序打开的文件描述符
- `stack`：程序在内核态的栈信息，这一项信息在程序一直处于 D 状态（不可中断睡眠）时特别有用

!!! tip "`lsof`" {#lsof}

    lsof 工具可以遍历 procfs 上各个进程的 `fd` 目录，并输出进程打开的文件信息。以下命令可以快速地输出当前系统全部相关的信息：

    ```sh
    lsof -Ki -n
    ```

    其中 `-Ki` 避免 lsof 对线程打开的重复文件计数；而 `-n` 避免了不必要的 DNS 请求。此外，较新版本 `util-linux-extra` 包中的 lsfd 工具也有类似的功能。

在分析进程行为时，另一个相当有用的工具是 `strace`。它可以输出程序使用的所有系统调用信息，在调试许多问题的时候都可以提供很大的帮助。一些常用的命令有：

- `strace ls`：跟踪 `ls` 的系统调用
- `strace -f bash`：跟踪 `bash` 及其 fork 出的子进程的系统调用
- `strace -p <pid>`：跟踪指定 PID 的进程的系统调用
- `strace -e openat ls`：只跟踪 `openat` 系统调用
- `strace -ff -o /tmp/test.log bash`：将 `bash` 及其 fork 出的子进程的系统调用输出到 `/tmp/test.log.*`
- `strace -k -yy -e mmap ls`: 跟踪 `ls` 的 `mmap` 系统调用，并打印出执行此系统调用时的堆栈（`-k`），同时解码所有文件描述符（`-yy`）。这样即可追踪到每个被 `mmap` 的文件在程序的何处被引入。

!!! tip "Sysinternals' Procmon" {#sysinternals-procmon}

    Windows 系统上的类似工具是 Sysinternals 的 [Procmon](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon)，可以查看所有进程对文件系统、注册表等的操作。有趣的是，Sysinternals 在多年前也推出了 Procmon 的 [Linux 版本](https://github.com/Sysinternals/ProcMon-for-Linux)，使用了 eBPF 技术实现（详见下文）。同样的功能（查看全系统的系统调用情况）也可以使用 `perf trace` 实现。

!!! example "案例：CentOS 7 容器使用 `yum` 安装软件的 bug" {#centos-7-yum-bug-case}

    在某些配置下，可以注意到 `centos:7` 容器中使用 `yum` 安装软件时会卡住：

    ```console
    $ sudo docker run -it --rm centos:7 bash
    [root@16c7cc5f835d /]# yum update
    （略）
      Updating   : tzdata-2024a-1.el7.noarch                                                                                      1/102 
      Updating   : bash-4.2.46-35.el7_9.x86_64                                                                                    2/102 
      Updating   : glibc-common-2.17-326.el7_9.x86_64                                                                             3/102 
      Updating   : nss-softokn-freebl-3.90.0-6.el7_9.x86_64                                                                       4/102 
      Updating   : glibc-2.17-326.el7_9.x86_64                                                                                    5/102
    ```

    此时发现 `/usr/bin/python /usr/bin/yum update` CPU 占用 100%。使用 `strace` 跟踪 `yum` 的系统调用：

    ```console
    $ sudo strace -f -p 3163763
    fcntl(441032195, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032196, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032197, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032198, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032199, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032200, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032201, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032202, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032203, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032204, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032205, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032206, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032207, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032208, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032209, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032210, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032211, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032212, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032213, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032214, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032215, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032216, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032217, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032218, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032219, F_GETFD)               = -1 EBADF (Bad file descriptor)
    fcntl(441032220, F_GETFD)               = -1 EBADF (Bad file descriptor)
    ...
    ```

    可以发现其在遍历所有可能的文件描述符，但是在该容器环境中，这个范围过大，导致了 `yum` 卡住。
    搜索后可以发现这是个已知的 bug：如果容器没有限制文件描述符的范围，那么默认值就特别大：

    ```console
    [root@16c7cc5f835d /]# ulimit -n
    1073741816
    ```

    而某些程序无法正确处理这种情况（默认文件描述符范围不大，然后一个一个去尝试操作）。
    不仅是 `yum`，诸如 `xinetd` 等也有类似的问题（[ref](https://github.com/USTC-Hackergame/hackergame-challenge-docker/pull/4)）。

strace 的输出格式并不总是最可读的形式，所以，还有一些专注于特定领域的系统调用追踪工具，比如：

- [tracexec](https://github.com/kxxt/tracexec) 专注于追踪 exec 系列的系统调用，能够重新构造执行的程序的 shell 命令行并显示环境变量和文件描述符相较于原始环境的差异。除此之外，在用 gdb 调试程序时可能遇到比较复杂的场景，比如被调试的程序是被一个 python 脚本启动的，或者两个需要被调试的程序之间需要通过管道通信（`a | b`），[这时可以通过 tracexec 方便地在 `execve{,at}` 系统调用结束时，程序开始执行前将 gdb 调试器接入想要调试的所有程序](https://github.com/kxxt/tracexec/tree/main/demonstration/gdb-launcher)。

除 strace 以外，Linux 中还有很多用于监控、追踪系统状态的工具，如图所示：

![Linux tools](https://www.brendangregg.com/Perf/linux_observability_tools.png)

需要根据具体情况选择合适的工具。本文亦无法详细介绍每一个工具的使用方法，因此请参考对应工具的手册。

## 调试符号与 gdb {#debug-symbols-and-gdb}

有的时候，我们会遇到程序崩溃的情况。除了程序本身留下的日志以外，另一个重要的信息就是程序的 coredump。
coredump 中包含了程序的内存信息，通过解析 coredump，我们可以获取在程序崩溃时详细的调用栈信息，这对于排查问题非常有帮助。

在安装了 systemd-coredump 的系统上，其会自动收集程序崩溃时的 coredump；
对于正在运行的程序，也可以使用 `gcore` 命令来生成 coredump。
但是 coredump 还需要配合**调试符号**才能进行分析，否则得到的内容包括写程序的人自己都不可能看懂。
对于 Debian，可以参考 <https://wiki.debian.org/HowToGetABacktrace> 来获取调试符号，其他的发行版则需要阅读发行版对应的手册。
一般来讲，许多发行版目前都提供了从 debuginfod 自动获取调试符号的功能，也可以选择手动安装调试符号包。

有了调试符号之后，就可以使用 `gdb` 分析 coredump 了。对于 systemd-coredump，使用如下命令：

```console
$ coredumpctl list
（找到对应的 coredump 以及其 pid）
$ coredumpctl gdb <pid>  # 如果是最近一次的 coredump，可以省略 <pid>
```

如果是 coredump 文件的形式，也可以直接调用 gdb：

```console
gdb -c core.123456 # 假设 coredump 文件名为 core.123456
```

如果希望运行时调试，或者直接使用 gdb 启动希望调试的程序：

```console
$ gdb -p <pid>  # 附加（attach）到指定的 pid 调试
$ gdb /path/to/program  # 直接启动 gdb 并调试指定的程序
$ gdb --args /path/to/program arg1 arg2  # 启动 gdb 并调试指定的程序，同时传入参数
$ gdb --args env VAR=VALUE /path/to/program arg1 arg2  # 启动 gdb 并调试指定的程序，同时传入环境变量和参数
GNU gdb (GDB) 14.2
Copyright (C) 2023 Free Software Foundation, Inc.
...
>>> run  # 启动程序，在启动程序前，可以进行断点设置等操作
```

在进入调试环境后，使用 `bt` 命令可以查看当前线程的调用栈。在调试符号配置正确的情况下，至少大部分的信息都能被显示出来（而不是一堆 `???`）。

??? example "一个 coredump 的调用栈例子" {#coredump-call-stack-example}

    ```console
    >>> bt
    #0  g_type_check_instance_cast
        (type_instance=type_instance@entry=0x60166e80e040, iface_type=0x60166aa86e20 [GtkWidget/GInitiallyUnowned])
        at ../glib/gobject/gtype.c:4217
    #1  0x00007408aee7a370 in registry_handle_global
        (data=0x60166e80e040, registry=<optimized out>, name=81, interface=0x60166f7c7840 "wl_output", version=<optimized out>)
        at ../spice-gtk-0.42/src/wayland-extensions.c:77
    #2  0x00007408ca373596 in ??? () at /usr/lib/libffi.so.8
    #3  0x00007408ca37000e in ??? () at /usr/lib/libffi.so.8
    #4  0x00007408ca372bd3 in ffi_call () at /usr/lib/libffi.so.8
    #5  0x00007408c327f645 in wl_closure_invoke (closure=closure@entry=0x60166f7c7760, target=<optimized out>, 
        target@entry=0x60166ead1ff0, opcode=opcode@entry=0, data=<optimized out>, flags=1) at ../wayland-1.22.0/src/connection.c:1025
    #6  0x00007408c327fe73 in dispatch_event (display=display@entry=0x60166a9ffed0, queue=0x60166a9fffc0)
        at ../wayland-1.22.0/src/wayland-client.c:1631
    #7  0x00007408c328013c in dispatch_queue (queue=0x60166a9fffc0, display=0x60166a9ffed0) at ../wayland-1.22.0/src/wayland-client.c:1777
    #8  wl_display_dispatch_queue_pending (display=0x60166a9ffed0, queue=0x60166a9fffc0) at ../wayland-1.22.0/src/wayland-client.c:2019
    #9  0x00007408c3478a39 in ??? () at /usr/lib/libgdk-3.so.0
    #10 0x00007408c3444fa9 in gdk_display_get_event () at /usr/lib/libgdk-3.so.0
    #11 0x00007408c3480208 in ??? () at /usr/lib/libgdk-3.so.0
    #12 0x00007408c8ee8f69 in g_main_dispatch (context=0x60166aa114b0) at ../glib/glib/gmain.c:3476
    #13 0x00007408c8f473a7 in g_main_context_dispatch_unlocked (context=0x60166aa114b0) at ../glib/glib/gmain.c:4284
    #14 g_main_context_iterate_unlocked.isra.0
        (context=context@entry=0x60166aa114b0, block=block@entry=1, dispatch=dispatch@entry=1, self=<optimized out>)
        at ../glib/glib/gmain.c:4349
    #15 0x00007408c8ee7162 in g_main_context_iteration (context=context@entry=0x60166aa114b0, may_block=may_block@entry=1)
        at ../glib/glib/gmain.c:4414
    #16 0x00007408c8c95b66 in g_application_run (application=0x60166abe9ce0 [GtkApplication], argc=<optimized out>, argv=0x0)
        at ../glib/gio/gapplication.c:2577
    #17 0x00007408ca373596 in ??? () at /usr/lib/libffi.so.8
    #18 0x00007408ca37000e in ??? () at /usr/lib/libffi.so.8
    #19 0x00007408ca372bd3 in ffi_call () at /usr/lib/libffi.so.8
    #20 0x00007408c90566d1 in ??? () at /usr/lib/python3.11/site-packages/gi/_gi.cpython-311-x86_64-linux-gnu.so
    #21 0x00007408c9055090 in ??? () at /usr/lib/python3.11/site-packages/gi/_gi.cpython-311-x86_64-linux-gnu.so
    #22 0x00007408c9f98366 in _PyObject_Call
        (kwargs=<optimized out>, args=0x7408bb5b3140, callable=0x7408c4561470, tstate=0x7408ca30d6d8 <_PyRuntime+166328>)
        at Objects/call.c:343
    #23 PyObject_Call (callable=0x7408c4561470, args=0x7408bb5b3140, kwargs=<optimized out>) at Objects/call.c:355
    #24 0x00007408c9f6a64d in do_call_core
        (use_tracing=<optimized out>, kwdict=0x7408bb575d80, callargs=0x7408bb5b3140, func=0x7408c4561470, tstate=<optimized out>)
        at Python/ceval.c:7349
    #25 _PyEval_EvalFrameDefault (tstate=<optimized out>, frame=<optimized out>, throwflag=<optimized out>) at Python/ceval.c:5376
    #26 0x00007408ca01fae4 in _PyEval_EvalFrame (throwflag=0, frame=0x7408ca403020, tstate=0x7408ca30d6d8 <_PyRuntime+166328>)
        at ./Include/internal/pycore_ceval.h:73
    #27 _PyEval_Vector
        (tstate=tstate@entry=0x7408ca30d6d8 <_PyRuntime+166328>, func=func@entry=0x7408c9b06020, locals=locals@entry=0x7408c9b26c80, args=args@entry=0x0, argcount=argcount@entry=0, kwnames=kwnames@entry=0x0) at Python/ceval.c:6434
    #28 0x00007408ca01f4cc in PyEval_EvalCode (co=0x7408c9af8620, globals=<optimized out>, locals=0x7408c9b26c80) at Python/ceval.c:1148
    #29 0x00007408ca03cd03 in run_eval_code_obj
        (tstate=tstate@entry=0x7408ca30d6d8 <_PyRuntime+166328>, co=co@entry=0x7408c9af8620, globals=globals@entry=0x7408c9b26c80, locals=locals@entry=0x7408c9b26c80) at Python/pythonrun.c:1741
    #30 0x00007408ca038e0a in run_mod
        (mod=mod@entry=0x60166a2cd578, filename=filename@entry=0x7408c9ad4580, globals=globals@entry=0x7408c9b26c80, locals=locals@entry=0x7408c9b26c80, flags=flags@entry=0x7ffd781984f8, arena=arena@entry=0x7408c9a4f7b0) at Python/pythonrun.c:1762
    #31 0x00007408ca04f383 in pyrun_file
        (fp=fp@entry=0x60166a23d470, filename=filename@entry=0x7408c9ad4580, start=start@entry=257, globals=globals@entry=0x7408c9b26c80, locals=locals@entry=0x7408c9b26c80, closeit=closeit@entry=1, flags=0x7ffd781984f8) at Python/pythonrun.c:1657
    #32 0x00007408ca04ecf5 in _PyRun_SimpleFileObject (fp=0x60166a23d470, filename=0x7408c9ad4580, closeit=1, flags=0x7ffd781984f8)
        at Python/pythonrun.c:440
    #33 0x00007408ca04d5f8 in _PyRun_AnyFileObject (fp=0x60166a23d470, filename=0x7408c9ad4580, closeit=1, flags=0x7ffd781984f8)
        at Python/pythonrun.c:79
    #34 0x00007408ca048098 in pymain_run_file_obj (skip_source_first_line=0, filename=0x7408c9ad4580, program_name=0x7408c9b26ef0)
        at Modules/main.c:360
    #35 pymain_run_file (config=0x7408ca2f3720 <_PyRuntime+59904>) at Modules/main.c:379
    #36 pymain_run_python (exitcode=0x7ffd781984f0) at Modules/main.c:601
    #37 Py_RunMain () at Modules/main.c:680
    #38 0x00007408ca0131eb in Py_BytesMain (argc=<optimized out>, argv=<optimized out>) at Modules/main.c:734
    #39 0x00007408c9c43cd0 in __libc_start_call_main
        (main=main@entry=0x601669c16120 <main>, argc=argc@entry=2, argv=argv@entry=0x7ffd78198748)
        at ../sysdeps/nptl/libc_start_call_main.h:58
    #40 0x00007408c9c43d8a in __libc_start_main_impl
        (main=0x601669c16120 <main>, argc=2, argv=0x7ffd78198748, init=<optimized out>, fini=<optimized out>, rtld_fini=<optimized out>, stack_end=0x7ffd78198738) at ../csu/libc-start.c:360
    #41 0x0000601669c16045 in _start ()
    ```

此外，`bt full` 可以显示当前线程完整的调用栈，`thread apply all bt full` 可以显示所有线程的完整调用栈。这些信息在汇报 bug 时会非常有用。

如果需要自行尝试从 coredump 获取信息，以下的命令也会有帮助：

- `up`/`down`：切换到上一层/下一层调用栈
- `info args` 与 `info locals`：显示当前函数的参数与局部变量。由于编译器优化，一部分变量会变成 `<optimized out>`，这些信息会丢失
- `l`：显示当前函数的源码
- `print xxx`：打印变量的值，参数支持表达式（需要对 C 的指针与类型系统有一定的了解）

!!! note "Debian/Ubuntu 的调试符号不包含源代码文件" {#debian-ubuntu-debug-symbols-no-source}

    在安装调试符号后，如果你尝试在 gdb 中使用 `l` 命令查看源码，可能会发现无法显示。以下以 coreutils 的 `yes` 程序为例：

    ```console
    (gdb) b main
    Breakpoint 1 at 0x2330: file src/yes.c, line 62.
    (gdb) r
    Starting program: /usr/bin/yes 
    [Thread debugging using libthread_db enabled]
    Using host libthread_db library "/lib/x86_64-linux-gnu/libthread_db.so.1".

    Breakpoint 1, main (argc=1, argv=0x7fffffffe018) at src/yes.c:62
    62	src/yes.c: No such file or directory.
    (gdb) l
    57	in src/yes.c
    ```

    此时需要使用 `apt source` 下载对应的源代码（相关信息可参考[包管理系统](./package.md#apt-source)相关部分）。`apt source` 会自动应用 Debian 相关补丁。然后在 gdb 中使用 `dir` 命令添加源代码目录：

    ```console
    (gdb) dir /path/to/coreutils-9.1/
    Source directories searched: /path/to/coreutils-9.1:$cdir:$cwd
    (gdb) l
    57	
    58	int
    59	main (int argc, char **argv)
    60	{
    61	  initialize_main (&argc, &argv);
    62	  set_program_name (argv[0]);
    63	  setlocale (LC_ALL, "");
    64	  bindtextdomain (PACKAGE, LOCALEDIR);
    65	  textdomain (PACKAGE);
    66
    ```

!!! tip "了解内核 backtrace 对应源代码文件与行号" {#kernel-backtrace-source-location}

    在调试与内核有关的问题时，经常需要判断内核输出的 backtrace 信息里每个函数的具体位置。例如以下是由 SysRq 的 `l` 命令触发的向 dmesg 输出所有活跃核心当前栈的信息：

    ```dmesg
    [  243.860496] sysrq: Show backtrace of all active CPUs
    [  243.860505] NMI backtrace for cpu 0
    [  243.860507] CPU: 0 UID: 0 PID: 3660 Comm: tee Tainted: P           OE      6.12.38+deb13-amd64 #1  Debian 6.12.38-1
    [  243.860510] Tainted: [P]=PROPRIETARY_MODULE, [O]=OOT_MODULE, [E]=UNSIGNED_MODULE
    [  243.860511] Hardware name: QEMU Standard PC (Q35 + ICH9, 2009), BIOS Arch Linux 1.17.0-1-1 04/01/2014
    [  243.860514] Call Trace:
    [  243.860525]  <TASK>
    [  243.860530]  dump_stack_lvl+0x5d/0x80
    [  243.860546]  nmi_cpu_backtrace.cold+0x19/0x68
    [  243.860548]  ? __pfx_nmi_raise_cpu_backtrace+0x10/0x10
    [  243.860560]  nmi_trigger_cpumask_backtrace+0xed/0x100
    [  243.860569]  __handle_sysrq.cold+0x9c/0xe6
    [  243.860577]  write_sysrq_trigger+0x59/0xb0
    [  243.860590]  proc_reg_write+0x57/0xa0
    [  243.860601]  vfs_write+0xf5/0x450
    [  243.860612]  ksys_write+0x6d/0xf0
    [  243.860614]  do_syscall_64+0x82/0x190
    [  243.860616]  ? __count_memcg_events+0x53/0xf0
    [  243.860619]  ? count_memcg_events.constprop.0+0x1a/0x30
    [  243.860625]  ? handle_mm_fault+0x1bb/0x2c0
    [  243.860628]  ? do_user_addr_fault+0x36c/0x620
    [  243.860630]  ? exc_page_fault+0x7e/0x180
    [  243.860633]  entry_SYSCALL_64_after_hwframe+0x76/0x7e
    ```

    尽管函数名的搜索相对简单，但是怎么定位栈上的某个函数具体运行在哪一行呢？此时可以使用 Linux 内核调试符号（完整的 `vmlinux`）与 `addr2line` 工具定位。在 Debian 上需要配置调试符号源后安装当前运行内核对应的 dbg 包。注意内核调试符号很大，需要留出足够空间：

    ```shell
    sudo apt install linux-image-$(uname -r)-dbg
    ```

    之后使用 `addr2line` 即可：

    ```console
    $ addr2line -e /usr/lib/debug/boot/vmlinux-$(uname -r) nmi_trigger_cpumask_backtrace+0xed/0x100
    debian/build/build_amd64_none_amd64/lib/nmi_backtrace.c:62
    ```

    可以结合 `apt source` 获取到的有 Debian 补丁的内核源代码查看。

!!! tip "使用 `crash` 或 `drgn` 调试正在运行的内核" {#live-kernel-debugging}

    Linux 内核将自己的内存信息以 `/proc/kcore` 文件的形式暴露出来，这是一个 ELF 程序文件，应用可以以此获取内核全貌，而不干扰内核运行。[crash](https://github.com/crash-utility/crash/) 和 [drgn](https://github.com/osandov/drgn) 就是此类工具，在安装了内核的调试符号后即可使用。crash 提供了类似 gdb 的调试功能：

    ```console
    crash> bt 1
    PID: 1        TASK: ffff8a88c124e000  CPU: 1    COMMAND: "systemd"
    #0 [ffffcfccc0013b98] __schedule at ffffffff9cb03cd5
    #1 [ffffcfccc0013c10] schedule at ffffffff9cb04407
    #2 [ffffcfccc0013c20] schedule_hrtimeout_range_clock at ffffffff9cb0b47a
    #3 [ffffcfccc0013ca0] do_epoll_wait at ffffffff9c2b3d3c
    #4 [ffffcfccc0013d68] __x64_sys_epoll_wait at ffffffff9c2b5181
    #5 [ffffcfccc0013db8] do_syscall_64 at ffffffff9caf8297
    #6 [ffffcfccc0013f50] entry_SYSCALL_64_after_hwframe at ffffffff9cc0012f
        RIP: 00007f0c5189b687  RSP: 00007ffec67c0090  RFLAGS: 00000202
        RAX: ffffffffffffffda  RBX: 00007f0c51e71540  RCX: 00007f0c5189b687
        RDX: 00000000000000aa  RSI: 00005627c1280690  RDI: 0000000000000004
        RBP: 00000000000000aa   R8: 0000000000000000   R9: 0000000000000000
        R10: ffffffffffffffff  R11: 0000000000000202  R12: 00005627c1280690
        R13: ffffffffffffffff  R14: 0000000000000055  R15: 0000000000000004
        ORIG_RAX: 00000000000000e8  CS: 0033  SS: 002b
    ```

    drgn 则是一个 Python 库，同时提供了 Python REPL 用于调试内核：

    ```console
    >>> task = find_task(1)
    >>> stack_trace(task)
    #0  context_switch (kernel/sched/core.c:5351:2)
    #1  __schedule (kernel/sched/core.c:6731:8)
    #2  __schedule_loop (kernel/sched/core.c:6806:3)
    #3  schedule (kernel/sched/core.c:6821:2)
    #4  schedule_hrtimeout_range_clock (kernel/time/hrtimer.c:2338:3)
    #5  ep_poll (fs/eventpoll.c:1999:17)
    #6  do_epoll_wait (fs/eventpoll.c:2419:10)
    #7  __do_sys_epoll_wait (fs/eventpoll.c:2431:9)
    #8  __se_sys_epoll_wait (fs/eventpoll.c:2426:1)
    #9  __x64_sys_epoll_wait (fs/eventpoll.c:2426:1)
    #10 do_syscall_x64 (arch/x86/entry/common.c:47:14)
    #11 do_syscall_64 (arch/x86/entry/common.c:78:7)
    #12 entry_SYSCALL_64+0xaf/0x14c (arch/x86/entry/entry_64.S:121)
    #13 0x7f0c5189b687
    ```

    它们也可以用于调试内核的 coredump。

需要注意的是，coredump 只包含了崩溃现场的信息，导致崩溃的原因有可能并不在 coredump 中：
例如在之前的执行中，程序已经向错误的位置写入数据，只是没有立刻触发问题。
这就需要考虑使用其他的方法排查问题，例如在运行时使用 `valgrind` 检查内存访问，或者编译时就添加 AddressSanitizer 等工具。

如果只需要看到程序的调用堆栈，不需要对程序进行调试，也可以使用 [`pstack`](https://github.com/peadar/pstack) 或 `eu-stack`（在 `elfutils` 包中）等工具。

## 网络问题调试简介 {#network-debug}

本节介绍简单的网络问题的调试方法与一些常用的网络问题调试工具。

### 连通性问题 {#connectivity-issues}

#### ping

判断是否连接正常最简单的方式是使用 `ping` 命令。在 Linux 下，`ping` 会不停向目标地址发送 ICMP Echo Request 包，如果目标地址网络畅通，并且防火墙配置允许响应 Echo Request 的话，就可以收到 Echo Reply 包。

```console
$ ping www.example.com
PING www.example.com (2600:1417:4400:24::17d2:7a6) 56 data bytes
64 bytes from g2600-1417-4400-0024-0000-0000-17d2-07a6.deploy.static.akamaitechnologies.com (2600:1417:4400:24::17d2:7a6): icmp_seq=1 ttl=50 time=60.2 ms
64 bytes from g2600-1417-4400-0024-0000-0000-17d2-07a6.deploy.static.akamaitechnologies.com (2600:1417:4400:24::17d2:7a6): icmp_seq=2 ttl=50 time=60.4 ms
^C
--- www.example.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 60.158/60.300/60.443/0.142 ms
$ # 某些情况下需要自行通过 -4 或者 -6 指定使用 IPv4 或者 IPv6
$ ping -4 www.example.com
PING www.example.com (104.116.243.80) 56(84) bytes of data.
64 bytes from a104-116-243-80.deploy.static.akamaitechnologies.com (104.116.243.80): icmp_seq=1 ttl=44 time=81.7 ms
64 bytes from a104-116-243-80.deploy.static.akamaitechnologies.com (104.116.243.80): icmp_seq=2 ttl=44 time=81.9 ms
^C
--- www.example.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 81.736/81.799/81.863/0.063 ms
```

`ping` 的局限性在于，即使 `ping` 成功，也不代表目标主机的服务正常运行、传输 TCP 或 UDP 包正常；即使 `ping` 失败，也不代表目标主机的服务不可用。

#### curl

具体的服务一般也有对应的测试工具，例如对 HTTP(S) 类服务可以使用 `curl` 测试。添加 `-v` 参数可以查看详细的请求与响应信息，而添加 `-I` 参数可以发送 HEAD 请求，避免终端输出过多的内容。与 `ping` 类似，`-4` 与 `-6` 参数可以指定使用 IPv4 或者 IPv6。

??? example "`curl -I -v` 样例输出" {#curl-head-verbose-output}

    ```console
    $ curl -I -v https://www.example.com
    * Host www.example.com:443 was resolved.
    * IPv6: 2600:1417:4400:24::17d2:7b3, 2600:1417:4400:24::17d2:7a6
    * IPv4: 104.116.243.80, 104.116.243.152
    *   Trying [2600:1417:4400:24::17d2:7b3]:443...
    * Connected to www.example.com (2600:1417:4400:24::17d2:7b3) port 443
    * ALPN: curl offers h2,http/1.1
    * TLSv1.3 (OUT), TLS handshake, Client hello (1):
    *  CAfile: /etc/ssl/certs/ca-certificates.crt
    *  CApath: /etc/ssl/certs
    * TLSv1.3 (IN), TLS handshake, Server hello (2):
    * TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
    * TLSv1.3 (IN), TLS handshake, Certificate (11):
    * TLSv1.3 (IN), TLS handshake, CERT verify (15):
    * TLSv1.3 (IN), TLS handshake, Finished (20):
    * TLSv1.3 (OUT), TLS change cipher, Change cipher spec (1):
    * TLSv1.3 (OUT), TLS handshake, Finished (20):
    * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519 / id-ecPublicKey
    * ALPN: server accepted h2
    * Server certificate:
    *  subject: C=US; ST=California; L=Los Angeles; O=Internet Corporation for Assigned Names and Numbers; CN=*.example.com
    *  start date: Jan 15 00:00:00 2025 GMT
    *  expire date: Jan 15 23:59:59 2026 GMT
    *  subjectAltName: host "www.example.com" matched cert's "*.example.com"
    *  issuer: C=US; O=DigiCert Inc; CN=DigiCert Global G3 TLS ECC SHA384 2020 CA1
    *  SSL certificate verify ok.
    *   Certificate level 0: Public key type EC/prime256v1 (256/128 Bits/secBits), signed using ecdsa-with-SHA384
    *   Certificate level 1: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
    *   Certificate level 2: Public key type EC/secp384r1 (384/192 Bits/secBits), signed using ecdsa-with-SHA384
    * using HTTP/2
    * [HTTP/2] [1] OPENED stream for https://www.example.com/
    * [HTTP/2] [1] [:method: HEAD]
    * [HTTP/2] [1] [:scheme: https]
    * [HTTP/2] [1] [:authority: www.example.com]
    * [HTTP/2] [1] [:path: /]
    * [HTTP/2] [1] [user-agent: curl/8.5.0]
    * [HTTP/2] [1] [accept: */*]
    > HEAD / HTTP/2
    > Host: www.example.com
    > User-Agent: curl/8.5.0
    > Accept: */*
    >
    * TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
    * TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
    * old SSL session ID is stale, removing
    < HTTP/2 200
    HTTP/2 200
    < accept-ranges: bytes
    accept-ranges: bytes
    < content-type: text/html
    content-type: text/html
    < etag: "84238dfc8092e5d9c0dac8ef93371a07:1736799080.121134"
    etag: "84238dfc8092e5d9c0dac8ef93371a07:1736799080.121134"
    < last-modified: Mon, 13 Jan 2025 20:11:20 GMT
    last-modified: Mon, 13 Jan 2025 20:11:20 GMT
    < content-length: 1256
    content-length: 1256
    < cache-control: max-age=681
    cache-control: max-age=681
    < date: Wed, 23 Apr 2025 17:06:41 GMT
    date: Wed, 23 Apr 2025 17:06:41 GMT
    < alt-svc: h3=":443"; ma=93600,h3-29=":443"; ma=93600,quic=":443"; ma=93600; v="43"
    alt-svc: h3=":443"; ma=93600,h3-29=":443"; ma=93600,quic=":443"; ma=93600; v="43"

    <
    * Connection #0 to host www.example.com left intact
    ```

#### nc

对于简单的纯文本协议，可以使用 `nc`（netcat）命令进行测试，以连接 `www.example.com` 的 80 端口为例，输入 HTTP 请求行和头，按两下回车（代表 HTTP 请求结束），即可收到响应：

```console
$ nc www.example.com 80
GET / HTTP/1.0
Host: www.example.com

（响应内容）
```

即使是非纯文本协议，`nc` 也可用于探测端口是否开放，以 22（SSH）端口为例：

```console
$ nc <地址> 22
SSH-2.0-OpenSSH_9.2p1 Debian-2+deb12u5
```

如果要在脚本中使用 `nc`，可以添加 `-z` 参数让 `nc` 只进行端口连通性测试，而不尝试传输数据：

```console
$ nc -z www.example.com 80
$ echo $?
0
```

#### mtr

对于特定的主机无法连接的问题，我们很多时候会希望知道自己的包在哪一跳丢失了。`mtr` 命令可以看作是 `ping` 和 `traceroute` 的结合体，既可以显示每一跳的延迟，也可以显示丢包率。

!!! tip "mtr-tiny" {#mtr-tiny}

    Debian 下的 `mtr` 包会包含图形界面程序，在服务器上建议安装 `mtr-tiny` 包。

直接使用 `mtr <地址>` 即可进入交互式界面查看每一跳的情况。如果需要分享给其他人，可以考虑使用 `--report`（`-r`）参数进入非交互式的报告模式，使用 `-c` 设置轮数，类似如下：

```shell
mtr -c 10 -r www.example.com
```

`mtr` 默认使用 ICMP Echo 包执行 trace 操作，可以使用 `--tcp` 和 `--udp` 参数切换为 TCP 或 UDP 包，此时使用 `--port` 参数可以指定访问的 TCP/UDP 目标端口号。

#### dig 与 DNS {#dig}

如果在进行网络操作时看到类似下面的错误：

```console
$ curl -I www.example.com
curl: (6) Could not resolve host: www.example.com
```

那么就需要排查 DNS 的问题。`dig` 工具可以测试向指定 DNS 服务器的解析情况，一些常见的例子包含：

- `dig www.example.com`：使用系统默认的 DNS 服务器解析 A 记录
- `dig www.example.com @8.8.8.8`：使用 Google 的 DNS 服务器解析 A 记录
- `dig www.example.com AAAA`：解析 AAAA（IPv6）记录
- `dig www.example.com +short`：直接输出解析结果，不显示其他内容

这里系统默认的 DNS 服务器指 `/etc/resolv.conf` 中的配置的 `nameserver`，在一部分系统上，`nameserver` 会是 127.0.0.53，代表其启用了 `systemd-resolved` 作为本地的 DNS 服务器，此时需要使用 `resolvectl` 命令查看实际的 DNS 配置。

可以阅读[网络服务实践的 DNS 部分](./network-service/dns.md)了解更多信息。

!!! tip "C 运行时库与 DNS 解析" {#libc-dns-resolution}

    许多程序会直接使用系统 C 运行时库的 [`getaddrinfo()`][getaddrinfo.3] 等函数获取 DNS 解析的结果。但是 `dig` 不会。这可能导致 `dig` 运行无误，但是使用 C 运行时库的程序因为其他原因无法正常解析的情况。

    可以使用 `getent hosts www.example.com` 命令来测试 C 运行时库的 DNS 解析情况。在 glibc 下，该命令会根据 `/etc/nsswitch.conf` 调用对应的 NSS 模块。详情可参考 [DNS 部分对 NSS 的介绍](./network-service/dns.md#nss)。

#### ip

`ip` 命令可以查看本机的网络接口等状态。`ip a`（`ip address`）可以查看所有接口的信息，包括 IP 地址、是否上线等：

```console
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: eth0@if637: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether be:ed:ab:c0:e6:cf brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 172.31.155.84/16 brd 172.31.255.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 2001:da8:d800:4bfc:bced:abff:fec0:e6cf/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 86400sec preferred_lft 14400sec
    inet6 fe80::bced:abff:fec0:e6cf/64 scope link
       valid_lft forever preferred_lft forever
```

一般有线网络都以 `eth` 或者 `enp` 开头，无线网络以 `wlp` 开头。如果 `state` 是 `DOWN`，那么你可能需要检查一下物理网络情况，例如网线是否有插好等。

如果你有多个网络接口，可以使用 `ip r`（`ip route`）命令管理路由表。使用 `ip r g <ip>`（`ip route get`）可以确认发送到某个 IP 地址的网络包会经过哪个网络接口：

```console
$ ip r g 8.8.8.8
8.8.8.8 via 172.31.0.1 dev eth0 src 172.31.155.84 uid 1000
    cache
```

!!! tip "MTU" {#mtu}

    如果你发现以下的症状：

    - 能 ping 通，curl HTTP 没问题
    - curl HTTPS 卡住
    - 大部分网站都无法访问，但是有一些网络应用没问题

    那么可以考虑排查 MTU 的配置问题。可以使用 `ping` 调试：

    ```sh
    # 替换 1.1.1.1 为需要调试的目标 IPv4 地址。
    ping -M do -s 1472 1.1.1.1
    ```

    其中 `-M do` 配置禁止分片，`-s` 配置 ICMP 包数据部分的大小。对 MTU 1500 的情况，`-s` 的值需要减去 IPv4 首部（20 bytes）和 ICMP 首部（8 bytes），得到 1472。

    如果包太大了，显示则会类似如下：

    ```console
    $ ping -M do -s 1473 1.1.1.1
    PING 1.1.1.1 (1.1.1.1) 1473(1501) bytes of data.
    ping: sendmsg: Message too long
    ping: sendmsg: Message too long
    ^C
    --- 1.1.1.1 ping statistics ---
    2 packets transmitted, 0 received, +2 errors, 100% packet loss, time 1058ms
    ```

    根据具体网络配置的不同，包过大的表现也有可能显示为其他错误或超时。

    多次测试，最终可以得到一个参考的 MTU 大小，可以使用 `ip` 命令临时配置网络接口，以给 `eth0` 接口配置 MTU 1450 为例子：

    ```sh
    sudo ip link set dev eth0 mtu 1450
    ```

### 性能检查 {#performance-check}

iperf 工具可以用来测试两台主机之间的网络性能。目前 iperf 有两个版本：iperf2 和 iperf3，**两者互不兼容**。关于两者功能的比较，可以参考：

- [Throughput Tool Comparision](https://fasterdata.es.net/performance-testing/network-troubleshooting-tools/throughput-tool-comparision/)
- [Iperf 2 & Iperf 3 Comparison Table](https://iperf2.sourceforge.io/IperfCompare.html)

尽管存在功能差异，两者最基础的功能是相似的，都需要先在一台主机上运行 iperf server，再在另一台主机上运行 iperf client 进行测试。默认情况下，iperf 测试的是从 client 上传到 server 的速度，使用 `-R` 参数可以测试从 server 下载到 client 的速度。以 iperf3 为例：

- server 端：

    ```console
    $ iperf3 -s
    -----------------------------------------------------------
    Server listening on 5201 (test #1)
    -----------------------------------------------------------
    ```

- client 端：

    ```console
    $ iperf3 -c 192.168.122.1
    Connecting to host 192.168.122.1, port 5201
    [  5] local 192.168.122.247 port 42522 connected to 192.168.122.1 port 5201
    [ ID] Interval           Transfer     Bitrate         Retr  Cwnd
    [  5]   0.00-1.00   sec  5.60 GBytes  48.1 Gbits/sec    0   2.12 MBytes       
    [  5]   1.00-2.00   sec  5.95 GBytes  51.1 Gbits/sec    0   2.72 MBytes       
    [  5]   2.00-3.00   sec  4.96 GBytes  42.6 Gbits/sec    0   2.72 MBytes       
    [  5]   3.00-4.00   sec  5.37 GBytes  46.1 Gbits/sec    0   2.72 MBytes       
    [  5]   4.00-5.00   sec  5.74 GBytes  49.3 Gbits/sec    0   2.72 MBytes       
    [  5]   5.00-6.00   sec  5.55 GBytes  47.7 Gbits/sec    0   2.72 MBytes       
    [  5]   6.00-7.00   sec  5.72 GBytes  49.1 Gbits/sec    0   2.72 MBytes       
    [  5]   7.00-8.00   sec  5.65 GBytes  48.6 Gbits/sec    0   2.72 MBytes       
    [  5]   8.00-9.00   sec  5.72 GBytes  49.1 Gbits/sec    0   2.87 MBytes       
    [  5]   9.00-10.00  sec  5.25 GBytes  45.1 Gbits/sec    0   3.02 MBytes       
    - - - - - - - - - - - - - - - - - - - - - - - - -
    [ ID] Interval           Transfer     Bitrate         Retr
    [  5]   0.00-10.00  sec  55.5 GBytes  47.7 Gbits/sec    0             sender
    [  5]   0.00-10.00  sec  55.5 GBytes  47.7 Gbits/sec                  receiver

    iperf Done.
    ```

    同时 server 端也会显示类似的输出。

!!! tip "拆包与 fireperf" {#perf-split-fireperf}

    以下内容根据 [Debian Developer Daniel Baumann](https://nm.debian.org/person/daniel/) 的[介绍博客](https://blog.daniel-baumann.ch/posts/20261122-1.html)修改。

    从 Debian Forky 开始，`iperf` 与 `iperf3` 这两个包会拆成服务端和客户端实现（`iperf-client`/`iperf-server` 与 `iperf3-client`/`iperf3-server`），同时 [fireperf](https://www.ipfire.org/fireperf) 也引入了 Debian。fireperf 实现了与 iperf3 兼容的服务端，以及与 iperf2/iperf3 兼容的客户端。相比 iperf3，fireperf 可以在终端显示实时的流量图，并且在高速网络测速上 CPU 的开销更小。

### 网络抓包 {#network-packet-capture}

`tcpdump` 工具可以用于在服务器上抓包，基础的命令如下：

```shell
# 在 eth0 上抓取所有包，输出到终端
tcpdump -ni eth0
# 输出到 result.pcap 文件，以便进一步分析
tcpdump -ni eth0 -w result.pcap
# 抓取所有从 8.8.8.8 发送或接收的包
tcpdump -ni eth0 host 8.8.8.8
```

`-n` 参数用于让 tcpdump 不要去解析主机名，因为解析主机名需要发送额外的 DNS 请求，这在很多情况下都是非预期的，并且会影响抓包性能。例子里面的 `host 8.8.8.8` 部分为 pcap 表达式，详情可阅读 [pcap-filter(7)][pcap-filter.7]。

!!! question "编写 pcap 表达式" {#pcap-filter-expressions}

    尝试编写满足以下要求的表达式，并用 `tcpdump` 测试：

    - 系统发送和接收的所有 DNS（TCP & UDP 53）协议包
        - 如果只需要 UDP 的包呢？
    - 系统发送到 www.example.com（或其他网站的）的 HTTP 包
    - 系统发送到 80 或 443 接口的所有的包

得到的 pcap 文件可以使用 Wireshark（GUI）或 tshark（TUI）打开分析。Wireshark 过滤表达式的语法与 pcap filter 有所不同。非常常见的包括：

- `ip.addr == 8.8.8.8`：过滤 IP 为 8.8.8.8 的所有包
- `http`：过滤 HTTP 协议
- `tcp.port = 1234`：过滤 TCP 端口为 1234 的所有包

!!! question "编写 Wireshark 表达式" {#wireshark-display-filters}

    请在 Wireshark 中编写满足和上一个问题相同的过滤表达式，并测试。

!!! tip "TLS 抓包" {#tls-packet-capture}

    TLS（如 HTTPS 等）是加密的，这意味着抓包只能够看到连接双方之间发送了一些 TLS 数据包（如果是 HTTPS，可能还能看到证书和明文的目标域名，即 SNI），但是无法看到具体的请求与响应内容。但是有些时候，我们需要抓包了解内容，分析问题。

    最常用的方法是在启动建立 TLS 连接的程序时添加 `SSLKEYLOGFILE` 环境变量：

    ```shell
    SSLKEYLOGFILE=test.log curl --http1.1 https://www.example.com
    ```

    之后在 wireshark 的 TLS 协议设置中设置 (Pre)-Master-Secret log filename 即可，如下图：

    ![Wireshark setting pre-master-secret log filename](../images/wireshark-tls.png)

    [bcc](#ebpf) 提供的 `sslsniff` 工具、[eCapture](https://github.com/gojue/ecapture) 工具则通过 eBPF 的方式实现了查看加密内容的功能。

!!! note "HTTP/HTTPS 抓包工具" {#http-https-capture-tools}

    如 Burp Suite、Fiddler 等工具专门设计为 HTTP/HTTPS 抓包工具，以方便开发者调试。它们的工作原理是在本机运行一个代理服务器，在设置浏览器或应用使用这个代理服务器后，这些工具就可以获取 HTTP 请求与响应内容。如果安装它们提供的根证书，还可以解密 HTTPS 的内容。

## 性能问题分析 {#performance-analysis}

本节介绍使用 `perf` 等工具进行基础的性能问题分析的方式。`perf` 工具的源代码随 Linux 内核分发，其也依赖于 Linux 内核头文件。在 Debian 上的包名为 `linux-perf`。

`perf` 的功能非常丰富，以下仅能介绍一小部分功能。

### 火焰图 {#flamegraph}

火焰图是最常用的用于分析程序性能的图表之一，它可以直观地展示程序中函数的调用关系与耗时。生成的 SVG 文件可以使用浏览器打开并交互。

[![Flamegraph example](../images/flamegraph-example.png)](../images/flamegraph-example.svg)

火焰图示例。点击图片可以查看完整的 SVG 文件。
{: .caption }

火焰图按照函数调用栈的方式竖向展示程序的执行情况，底部是调用栈的最外层，每个条的宽度代表对应的函数执行的 CPU 比例。于是，越宽的条就代表了对应的函数（以及其调用的函数）占用的 CPU 时间越多。可以点击感兴趣的函数来「专注」于这个函数内部的调用栈。

!!! note "为什么要分析「热点」？" {#why-analyze-hotspots}

    阿姆达尔定律（Amdahl's Law）指出，如果某个部分的执行时间占总体的比重大，那么优化这个部分（热点）就能显著提升整体性能；相反，如果某部分所占的时间比例很小，即使优化得再多，对整体性能提升也十分有限。

    例如，如果某个程序的 90% 时间都花在了函数 A 上，那么对函数 A 的优化，即使只提升 10% 的性能，也能让整体性能提升 9.9%；但如果函数 B 只占用了 1% 的时间，即使让函数 B 提升了 99% 的性能，整体性能也只能提升不到 1%。

SVG 火焰图由 [Brendan Gregg 的 FlameGraph](https://github.com/brendangregg/FlameGraph) 项目生成，其支持包括 `perf` 在内的多种性能分析工具的输出。以下以 `perf` 为例介绍。

首先 clone FlameGraph 仓库，然后使用 `perf record` 命令对程序采样：

```shell
git clone https://github.com/brendangregg/FlameGraph
# 从头执行程序
perf record -F 499 --call-graph dwarf,64000 -g -- stress -c 1 -t 10
# 附加到正在运行的程序
perf record -F 499 --call-graph dwarf,64000 -g -p 12345
```

其中 `-F` 指定了采样频率为 499 Hz，`-g` 代表采样函数调用栈，`--call-graph` 参数指定了调用栈的采样方式。

!!! note "为什么采样频率不使用整百的数字？" {#non-round-sampling-frequency}

    以上内容中采样频率设置为了 499 Hz。如果阅读别的教程，可以发现不少也会设置为 99 Hz。避开 500 或者 100 的原因是，某些事件可能会恰好间隔 10ms（100 Hz）或者 2ms（500 Hz）发生，如果采样频率与这些事件的周期刚好匹配，就会导致结果出现偏差。设置为恰好整百减一可以最大程度避免这种情况。

!!! tip "采样方式" {#profiling-sampling-methods}

    `perf` 支持三种采样方式：

    - `fp`（默认情况）：根据 frame pointer 寄存器中的信息采样。在函数调用时，frame pointer 会指向当前函数的栈帧（即函数在栈上使用的内存空间，内容包括局部变量、返回地址等）。在 x86_64 架构中，frame pointer 是 RBP 寄存器。

        不少编译器会选择优化掉 frame pointer 寄存器，因为其不是程序执行必需的。在 32 位的 x86 架构上，这种优化是非常有必要的，因为 x86 架构的通用寄存器数量非常少，多出一个寄存器可以有效提高程序性能。但是 x86_64 架构的通用寄存器数量提升了不少，因此一般认为这类优化对性能提升不显著，并且会给问题调试与性能调优带来困难。诸如 [Ubuntu](https://ubuntu.com/blog/ubuntu-performance-engineering-with-frame-pointers-by-default)、[Fedora](https://fedoraproject.org/wiki/Changes/fno-omit-frame-pointer)、[Arch Linux](https://gitlab.archlinux.org/archlinux/rfcs/-/merge_requests/26) 等均已经默认开启 frame pointer。

        在编译时，可以添加 `-fno-omit-frame-pointer` 选项来禁用这种优化。不过，如果你使用的库优化掉了 frame pointer，那么如果程序调用了库函数，当前的栈在这样的库内部时，用 frame pointer 就无法获取到程序的调用栈情况。
    - `lbr`：使用 Last Branch Record 寄存器来采样，需要 CPU 架构支持。LBR 寄存器会记录最近的分支跳转信息，有权限的程序可以配置让 LBR 寄存器仅记录 `call` 和 `ret` 指令，从而实现函数调用栈的采样。虽然不需要程序调整编译参数，但是硬件寄存器的数量是有限的，因此这种方式无法处理过深的函数调用。
    - `dwarf`：使用 DWARF 调试信息来采样。这种方式需要程序编译时开启 DWARF 调试信息（`gcc -g`），开销相对较高。上文中 `--call-graph dwarf,64000` 的 `64000` 代表每次采样时记录最多 64000 字节的 stack dump。

采样完成后的数据存储在 `perf.data` 文件中（可以使用 `-o` 参数修改）。接下来使用 `perf script` 输出 trace，并在预处理数据后，使用 FlameGraph 生成火焰图：

```shell
perf script > out.perf
FlameGraph/stackcollapse-perf.pl out.perf > out.folded
FlameGraph/flamegraph.pl out.folded > out.svg
```

!!! tip "包含 PID 的输出信息" {#include-pid-in-output}

    有些情况下，我们会希望火焰图输出中能够区分相同程序、不同进程的情况。此时需要在 `perf script` 时让它在输出中添加 PID 和 TID 信息，`stackcollapse-perf.pl` 脚本才能正常提取：

    ```shell
    perf script -F comm,pid,tid,time,event,ip,sym,dso > out.perf
    FlameGraph/stackcollapse-perf.pl --pid out.perf > out.folded
    ```

    相关内容可参考 `stackcollapse-perf.pl` 脚本的帮助。

!!! tip "`perf report`" {#perf-report}

    `perf.data` 文件也可以使用 TUI 的 `perf report` 命令查看。`perf report` 的 annotate 功能可以展示函数内部汇编以及对应的代码（如果有调试信息）采样得到的时间占比。

!!! note "Off-CPU" {#off-cpu-profiling}

    以上 `perf record` 的方式会在程序使用 CPU 时（on-CPU）定时获取程序的调用栈信息，但是程序不会总是占着 CPU——在睡眠、等待 IO 等情况下，内核调度器可能会把程序从 CPU 上调度下来，程序不会在 CPU 上运行。但是在一些场合下，这一段 off-CPU 的时间也有做 profiling 的需求。有以下几种方法：

    - 使用 `perf record` 对 `sched:sched_stat_sleep`、`sched:sched_switch`、`sched:sched_process_exit` 等调度事件跟踪。这种方式比较麻烦并且开销较高，可参考 [Linux perf_events Off-CPU Time Flame Graph](https://www.brendangregg.com/blog/2015-02-26/linux-perf-off-cpu-flame-graph.html)。
    - 使用 [eBPF](#ebpf) 工具，以相对较低的开销采集。bcc 的 `offcputime` 工具通过挂在 `finish_task_switch` 上的 kprobe 可以采集 off-CPU 的调用栈信息，并可选以 folded 格式输出（`-f`）。
    - 如果以上都觉得很麻烦，那么最简单的获取 off-CPU 指定进程内核栈的方法为定时读取 `/proc/<PID>/stack`。

注意，这种方式不适用于解释型与 JIT 类的语言，因为这一类语言的函数调用栈难以直接通过解释器/运行时的调用栈获取，需要使用各个语言的专用工具处理。

!!! comment "@taoky: 快速生成火焰图" {#quick-flamegraph-generation}

    我还是觉得每次都要写这么多命令有点麻烦，所以我自己一般直接用 [flamegraph-rs/flamegraph](https://github.com/flamegraph-rs/flamegraph)，于是直接这样就可以生成了：

    ```shell
    flamegraph -p 12345
    ```

### 获取硬件计数器统计信息 {#hardware-counter}

`perf stat` 命令可以获取硬件计数器的统计信息，帮助了解程序的性能瓶颈：

```console
$ perf stat uname
Linux

 Performance counter stats for 'uname':

              1.34 msec task-clock:u                     #    0.537 CPUs utilized
                 0      context-switches:u               #    0.000 /sec
                 0      cpu-migrations:u                 #    0.000 /sec
                67      page-faults:u                    #   50.119 K/sec
           228,089      cpu_atom/instructions/u          #    0.75  insn per cycle              (67.70%)
     <not counted>      cpu_core/instructions/u                                                 (0.00%)
           305,397      cpu_atom/cycles/u                #    0.228 GHz
     <not counted>      cpu_core/cycles/u                                                       (0.00%)
            41,051      cpu_atom/branches/u              #   30.708 M/sec
     <not counted>      cpu_core/branches/u                                                     (0.00%)
             3,065      cpu_atom/branch-misses/u         #    7.47% of all branches
     <not counted>      cpu_core/branch-misses/u                                                (0.00%)
             TopdownL1 (cpu_atom)                 #     50.3 %  tma_bad_speculation
                                                  #     16.1 %  tma_retiring
             TopdownL1 (cpu_atom)                 #      0.0 %  tma_backend_bound
                                                  #     33.7 %  tma_frontend_bound

       0.002489347 seconds time elapsed

       0.000000000 seconds user
       0.002576000 seconds sys
```

根据 CPU 架构的不同，`perf stat` 默认显示的计数器信息也会存在区别。以上命令是在一台运行 Intel 12 代 i5 CPU 的机器上运行的，因此其包含了一些特殊的计数器信息：

- 大小核（core & atom）的计数器信息。
- `tma`：Topdown Microarchitecture Analysis，Intel 提供的用于分析 CPU 的性能瓶颈的方法。
    - 有关使用 `perf` 利用 TMA 方法分析程序的步骤，可参考 <https://perfwiki.github.io/main/top-down-analysis/>。

用户也可以指定感兴趣的计数器，例如以下命令会显示 CPU 运行程序的时钟周期、命令数、缓存命中与失效信息：

```shell
$ perf stat -e cycles,instructions,cache-references,cache-misses stress -c 1 -m 1 -t 5
stress: info: [1968709] dispatching hogs: 1 cpu, 0 io, 1 vm, 0 hdd
stress: info: [1968709] successful run completed in 5s

 Performance counter stats for 'stress -c 1 -m 1 -t 5':

     5,988,155,941      cpu_atom/cycles/u                                                       (22.77%)
     6,878,171,900      cpu_core/cycles/u                                                       (92.90%)
     6,948,484,803      cpu_atom/instructions/u          #    1.16  insn per cycle              (22.77%)
     7,087,148,185      cpu_core/instructions/u          #    1.03  insn per cycle              (92.90%)
         6,294,530      cpu_atom/cache-references/u                                             (22.77%)
         1,730,791      cpu_core/cache-references/u                                             (92.90%)
         6,225,141      cpu_atom/cache-misses/u          #   98.90% of all cache refs           (22.77%)
         1,593,046      cpu_core/cache-misses/u          #   92.04% of all cache refs           (92.90%)

       5.002407973 seconds time elapsed

       5.639733000 seconds user
       4.324169000 seconds sys
```

可以查看 [perf-stat(1)][perf-stat.1] 了解如何获取可用的计数器的列表。

## eBPF

本部分主要介绍 eBPF 的使用。
在遇到疑难问题时，eBPF 可以帮助我们以非常低的代价在线上系统中获取内核态与应用程序更多的信息。
对于需要获取内核信息的场景，很可能需要阅读内核源码，[elixir.bootlin.com](https://elixir.bootlin.com/linux/latest/source)
提供了在浏览器中方便的内核源码阅读功能，支持快速跳转到符号等功能。

[bcc](https://github.com/iovisor/bcc/) 与 [bpftrace](https://github.com/bpftrace/bpftrace)
是两个常用的 eBPF 工具，用户可以用它们编写自己的 eBPF 程序来获取内核态信息。
此外，它们还提供了大量的（示例）工具，对一些常见的问题提供了解决方案，如下面两张图所示
（以下工具的使用请自行查阅资料）：

![Linux bcc/BPF Tracing Tools](https://www.brendangregg.com/BPF/bcc_tracing_tools_early2019.png)

![bpftrace/eBPF Tools](https://www.brendangregg.com/BPF/bpftrace_tools_early2019.png)

考虑到 bpftrace 使用较为简单（不需要写 C 代码），因此以下对 bpftrace 做简单介绍。

### 内核态 {#kernel-ebpf}

bpftrace 中包含了几种内核态的「探针」（probe）：

- kprobe：默认在函数入口处插入 probe，也可以指定偏移量，从而在函数的任意位置插入 probe
- kretprobe：在函数返回时插入 probe，可以获取函数的返回值，不能获取函数的参数
- tracepoint：在内核预先定义的 tracepoint 处插入 probe
- kfunc/kretfunc：在函数调用/返回时插入 probe，相比于 kprobe/kretprobe，不能在任意位置插入，但是性能更好，并且可以结合 BTF 获取到类型信息；kretfunc 也可以获取函数的参数。

    kfunc / kretfunc 在 bpftrace 中通常被记作 fentry / fexit。

使用 `bpftrace -l` 可以获取到当前系统支持的所有 probe。一般来说，内核版本越新，支持越好。

```console
$ sudo bpftrace -l
（省略）
tracepoint:xhci-hcd:xhci_setup_addressable_virt_device
tracepoint:xhci-hcd:xhci_setup_device
tracepoint:xhci-hcd:xhci_setup_device_slot
tracepoint:xhci-hcd:xhci_stop_device
tracepoint:xhci-hcd:xhci_urb_dequeue
tracepoint:xhci-hcd:xhci_urb_enqueue
tracepoint:xhci-hcd:xhci_urb_giveback
```

一个简单的例子是获取系统之后执行的所有程序（[execsnoop](https://github.com/bpftrace/bpftrace/blob/master/tools/execsnoop.bt)）。
以下是一个简化的版本，输出执行了 `execve()` 的程序，以及其参数（文件路径）：

```console
$ sudo bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("%s %s\n", comm, str(args->filename)); }'
Attaching 1 probe...
code /home/username/.nix-profile/bin/docker
code /usr/lib/rustup/bin/docker
code /home/username/.local/bin/docker
code /home/username/.cargo/bin/docker
^C
```

这里我们可以直接使用 `args->filename` 获取到 `execve()` 的参数，因为 bpftrace 能够获取到相关的类型信息：

```console
$ sudo bpftrace -lv tracepoint:syscalls:sys_enter_execve
tracepoint:syscalls:sys_enter_execve
    int __syscall_nr
    const char * filename
    const char *const * argv
    const char *const * envp
```

有的时候，你需要追踪的函数不在 tracepoint 中，此时就需要使用 kprobe/kretprobe（或者 kfunc/kretfunc），
例如下面这个追踪 [`try_charge_memcg`](https://elixir.bootlin.com/linux/v6.8.1/source/mm/memcontrol.c#L2728) 的第三个参数 `nr_pages` 的例子：

```console
$ sudo bpftrace -e 'kprobe:try_charge_memcg { printf("%d\n", arg2); }'  # 第一个参数是 arg0
1
1
1
2
...
^C
$ # 通常情况下，我们不希望追踪整个系统对某个内核函数的调用，只需要追踪某个进程的调用，因此可以这么写：
$ # 假设 PID 为 1234567
$ sudo bpftrace -e 'kprobe:try_charge_memcg /pid == 1234567/ { printf("%d\n", arg2); }'
1
1
...
```

使用 kprobe 和 kretprobe 时，一个常见的 pattern 是：kprobe 记录某种状态（例如时间或者调用参数），然后在 kretprobe 中输出。
相关的例子可以参考 bpftrace 的示例与文档。

在支持 kfunc 的环境下，可以使用 kfunc 让逻辑更加清晰：

```console
$ sudo bpftrace -lv kfunc:try_charge_memcg
kfunc:vmlinux:try_charge_memcg
    struct mem_cgroup * memcg
    gfp_t gfp_mask
    unsigned int nr_pages
    int retval
$ sudo bpftrace -e 'kfunc:try_charge_memcg { printf("%d\n", args->nr_pages); }'
...
```

除了 bpftrace 这类通用型的调试工具之外，还有很多用来调试特定的问题的调试工具，比如：

- [retsnoop](https://github.com/anakryiko/retsnoop) 可以找出内核返回一个错误码的具体位置，方便在错误码含义不够明确的情况下定位更具体的出错原因。

### 用户态 {#user-space-ebpf}

eBPF 技术也可以用于用户态调试，在 bpftrace 中对应的是 uprobe 和 uretprobe。

以下面的 C++ 程序为例子：

```cpp
#include <iostream>

int example(int a, int b) {
    return a + b;
}

int main(void) {
    for (int i = 0; i < 1024; i++) {
        int a = i, b = i + 1;
        std::cout << example(a, b) << std::endl;
    }
    return 0;
}
```

编译并查看符号：

```console
$ g++ example.cpp -O0 -o example
$ nm example
0000000000004040 B __bss_start
                 w __cxa_finalize@GLIBC_2.2.5
0000000000004028 D __data_start
0000000000004028 W data_start
0000000000004030 D __dso_handle
0000000000003db0 d _DYNAMIC
0000000000004038 D _edata
0000000000004158 B _end
...
```

我们可以找到 `example()` 函数对应的符号：

```console
$ nm example | grep example
0000000000001220 T _Z7exampleii
```

!!! note "符号的名称修饰（Name mangling）" {#symbol-name-mangling}

    可以注意到，上面的符号名不是 `example`，而是 `_Z7exampleii`。
    C++ 以及其他某些语言（例如 Rust）会在编译期修改函数的名称，以便支持函数重载等特性。
    这里的名字经过 demangle 之后就是 `example(int, int)`。

!!! tip "`nm`" {#nm-symbol-inspection}

    `nm` 是一个用于查看二进制文件中符号的工具，可以用于查看函数、变量等的地址。
    如果不加参数，那么其会列出文件中的静态符号（例如全局变量、函数等）。
    对于动态链接库（`.so` 文件），可以使用 `nm -D` 来查看其暴露给应用的动态符号。

使用 uprobe 追踪 `example()` 函数的调用：

```console
$ sudo bpftrace -e 'uprobe:/path/to/example:_Z7exampleii { printf("example(%d, %d)\n", arg0, arg1); }'
Attaching 1 probe...
（在另一个终端执行 ./example 之后）
example(0, 1)
example(1, 2)
...
example(1023, 1024)
```

!!! note "编译器优化" {#compiler-optimization-effects}

    如果上面的例子使用 `-O2`，那么你可能会发现这里的 bpftrace 没有输出任何内容。
    这是因为编译器进行了内联优化，将 `example()` 函数内联到了 `main()` 函数中，省去了函数调用的开销。
    既然没有函数调用，那么也就没有 uprobe 可以追踪的地方。

    可以使用 `objdump -d` 来查看编译后的汇编代码，以确认是否发生了内联优化。

!!! lab "使用 uprobe 追踪容器中的程序" {#uprobes-in-containers}

    在容器中编译并运行下面的程序：

    ```cpp
    #include <iostream>
    #include <random>
    #include <unistd.h>

    int example(int a, int b) {
        return a + b;
    }

    int main(void) {
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_int_distribution<> distr(1, 1024);
        for (;;) {
            int a = distr(gen), b = distr(gen);
            std::cout << example(a, b) << std::endl;
            sleep(1);
        }
        return 0;
    }
    ```

    尝试追踪对应程序的 `example()` 函数调用。

    提示：procfs 中的 `/proc/<pid>/root` 目录可能会有所帮助。

更多的例子与说明可以参考：

- [The bpftrace One-Liner Tutorial](https://github.com/bpftrace/bpftrace/blob/master/docs/tutorial_one_liners.md)（[中文版](https://github.com/bpftrace/bpftrace/blob/master/docs/tutorial_one_liners_chinese.md)）
- [bpftrace(8) Manual Page](https://github.com/bpftrace/bpftrace/blob/master/man/adoc/bpftrace.adoc)

!!! lab "eBPF 程序编写实验" {#ebpf-programming-lab}

    尝试使用 bpftrace 或 bcc 完成以下任务：

    - 对整个系统的程序做监测，当程序退出时，输出程序的运行时间（Wall time）。
        - 挑战：能否尽可能输出程序被执行时的命令行参数？
    - 对某个程序做监测，当该程序执行某种系统调用时（例如读取文件），输出程序的调用栈。

## 补充阅读 {#supplement}

### 书籍 {#supplement-books}

- [*Performance Analysis and Tuning on Modern CPU*](https://github.com/dendibakh/perf-book/)：非常详细的关于程序性能优化的书籍，同时其练习实验 [perf-ninja](https://github.com/dendibakh/perf-ninja) 也值得一看。
- [*Systems Performance: Enterprise and the Cloud*](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)：著名的系统性能分析专家 Brendan Gregg 撰写的关于系统性能分析的书籍，内容涵盖了从硬件到软件的各个方面。

### 站点 {#supplement-sites}

- [Linux debugging, profiling and tracing training Course by bootlin](https://bootlin.com/doc/training/debugging/)：Bootlin 公司提供的 Linux 调试等有关的资料，包括 slides 和练习实验
- [Linux Extended BPF (eBPF) Tracing Tools](https://www.brendangregg.com/ebpf.html)：Brendan Gregg 整理的 eBPF 相关的工具资料；Brendan Gregg 的博客也有很多关于系统性能分析的信息，此外本文的几张工具合集图也出自他手
- [Linux Crisis Tools](https://www.brendangregg.com/blog/2024-03-24/linux-crisis-tools.html)：Brendan Gregg 整理的 Linux 应急响应工具集列表，建议在服务器上预先安装
