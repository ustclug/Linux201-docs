# 本机指标收集

!!! note "主要作者"

    [@taoky][taoky]

!!! warning "本文编写中"

本部分提供简单、方便安装使用的收集本机指标的部分工具的说明。这些工具基础的标准是：

- 便于安装，包括 Debian 在内的大部分发行版都直接提供
- 便于配置，不需要配置复杂的数据库、展示界面
- 资源使用小，即使在资源紧缺的机器上也不影响正常的 workload

## sysstat

[Sysstat](https://sysstat.github.io) 是非常知名的系统性能监控工具，包括 `iostat`、`mpstat`、`pidstat` 等命令，在系统出现问题、性能异常时，你很大概率使用过。不过，这里我们关注的是 sysstat 中负责在后台定时收集系统性能指标的组件 [sa1][sa1.8]（实际调用 [sadc][sadc.8]）、后台生成日报与清理旧数据的 [sa2][sa2.8] 和让用户查看数据的 [sar][sar.1]。

在 Debian 上，实际的定时任务是 `sysstat-collect.timer`、`sysstat-rotate.timer`、`sysstat-summary.timer`（以及对应的 service 文件）。**如果需要启动 sysstat 的这项功能，直接 enable 并 start `sysstat.service` 即可**。`sysstat.service` 本身会在启动时运行 `sa1 --boot`，会写入一条重启的标记，并且其关联了上述的 timer，因此操作的时候，也会顺带把 timer 都开出来。`sysstat-collect.timer` 会每十分钟执行一次，收集系统当前指标。

相关的数据存储在 `/var/log/sysstat/` 中，可以使用 `sar` 命令查看：

```sh
# 查看当天所有的数据
sar -A
# 当天的 CPU 统计
sar -u  # 默认不加任何参数时，显示的也是 CPU 统计
# 当天的内存统计
sar -r
# 当天的网络设备收发包统计
sar -n DEV
# 当天的 IO 统计
sar -b
# 当天的系统负载统计
sar -q
# 当天的换页情况统计
sar -B
```

`sar` 当然也支持回溯历史数据的需求，例如查看指定记录文件中凌晨 0 点到 0 点半的所有统计数据：

```sh
sar -A -s 00:00:00 -e 00:30:00 -f /var/log/sysstat/sa01
```

如果希望收集更多的数据，可以修改 `/etc/sysstat/sysstat` 文件，默认情况下它会额外收集磁盘数据：

```sh
# Parameters for the system activity data collector (see sadc(8) manual page)
# which are used for the generation of log files.
# By default contains the `-S DISK' option responsible for generating disk
# statisitcs. Use `-S XALL' to collect all available statistics.
SADC_OPTIONS="-S DISK"
```

可以自行修改为 `-S XALL`，详情可参考 [sadc][sadc.8] 的文档说明。注意新的选项需要等到创建新的数据文件（第二天）才会生效。

`sysstat-summary.timer` 每天生成的日报其实就是对着上一天的记录 `sar -A` 的内容，其会写入到 `/var/log/sysstat/sarXX` 里面，可以直接用文本编辑器查看。

## atop

[atop](https://github.com/Atoptool/atop) 初看上去像是加强版的 top，包含了大量的系统指标数据：

![atop](../../images/atop.png)

/// caption
Debian 13 上 root 运行 atop 的截图
///

常用的快捷键如下：

- 视图切换（小写）：可以在默认（**g**eneric）视图、内存（**m**emory）视图、磁盘（**d**isk）视图、网络（**n**etwork）视图、命令（**c**ommand）视图、用户（**u**ser）汇总视图、同名进程（**p**rocess）汇总视图之间切换。
- 排序（大写）：可以分别按 **C**PU 使用率、内存（**M**emory）使用率、磁盘（**D**isk）IO、网络（**N**etwork）排序，或者让 atop 自动（**A**uto）选择最紧缺的资源，按消耗从多到少排序。
- atop 默认每 10s 刷新一次，可以按 **z** 暂停，**t** 立刻刷新，或者 **i** 来修改时间间隔。

!!! note "部分指标需要 root 权限查看" {#atop-root}

    诸如进程磁盘统计等指标依赖于 root 权限才能访问，因此为了获取完整信息，有必要时需要使用 root 运行 atop。

!!! note "网络使用率的额外依赖" {#atop-network}

    如果要让 atop 显示进程的网络使用情况，需要额外安装 [netatop](https://www.atoptool.nl/downloadnetatop.php) 内核模块，或者由字节开发的 [netatop-bpf](https://github.com/bytedance/netatop-bpf) eBPF 程序。

不过，如果只是 top 的替代品的话，那么也不会在这里介绍。atop 最大的特点是，它可以在后台运行它的服务（`atop.service`），默认每隔 10 分钟（`Environment="LOGINTERVAL=600"`）获取一次系统指标，存储在 `/var/log/atop/` 中。可以添加 `-r` 参数读取：

```sh
atop -r /var/log/atop/atop_20261214
```

进入界面后，可以使用 **t** 跳到下一个时刻，**T** 到上一个时刻。**b** 可以指定需要查看的时间点之后的第一条记录。

!!! tip "进程审计" {#acct}

    atop 支持使用内核的进程审计功能来记录在每个时间点之间退出了哪些进程。如果没有启用 [`acct.service`](../security.md#acct) 的话，可以启用 `atopacct.service` 打开 `atopacctd`。退出的进程显示时会以尖括号包裹。

## monit

## vnstat

## nmon
