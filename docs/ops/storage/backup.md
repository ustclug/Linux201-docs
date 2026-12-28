# 备份与文件传输工具

!!! note "主要作者"

    [@taoky][taoky]

!!! warning "本文编写中"

## 简介 {#intro}

备份是保障数据安全的重要手段。在理想情况下，备份应做到 3-2-1 原则：三份文件的副本，其中两份存储在不同的设备上，另一份远程存储。

一般来讲，管理员需要设置定时任务（使用 crontab 或者 [systemd timer](../service.md#timers)），在任务中调用备份数据的命令来实现备份。常见的方法包括：

- 使用 `tar` 归档数据目录。
- 使用 `rsync` 同步数据目录。
- 使用数据库的 dump 工具（例如 `mysqldump`）备份数据库。
- 使用 [Btrfs](./filesystem.md#btrfs-snapshot)、[ZFS](./zfs.md#snapshot) 或 LVM 提供的快照功能。Btrfs 与 ZFS 提供了 send/receive 功能以便网络传输。
- 使用 `rclone` 同步到云存储（例如 OneDrive、S3 对象存储等）。
- 使用诸如 [Duplicity](https://duplicity.gitlab.io/)、[BorgBackup](https://www.borgbackup.org/)、[restic](https://restic.net/) 等备份工具。
- 特定平台可能有专用的备份工具，例如虚拟化平台 Proxmox VE 的 [Proxmox Backup Server](https://proxmox.com/en/products/proxmox-backup-server/overview)。

!!! warning "单纯的快照与 RAID 都不是备份" {#no-snapshot-and-raid-are-not-backup}

    快照是文件系统的特性，如果文件系统损坏，那么快照就都无法正常读取。而 RAID 只能在硬盘故障数量小于对应等级限制时才能保证数据完整性，无法防止在诸如误删除、自然灾害等情况下数据的丢失与损坏。

以下首先介绍设计备份时需要注意的问题，之后从上述方法列表引申开来，介绍一部分工具的使用方法与技巧。

## 备份的注意事项 {#backup-considerations}

除了简介中提到的 3-2-1 原则以外，备份的设计还需要关注**版本管理**与**数据一致性**。

版本管理的问题很容易理解：如果备份的版本只有一份的话，那么一旦数据被误删除，并且触发了备份，那么被删除的数据就没法用正常方法找回了。不过如果数据很大的话，存储每份版本就会需要大量的磁盘空间，因此在选型时需要考虑使用支持增量备份或去重的方案。

而数据一致性的问题在不少时候会被忽视。

!!! note "崩溃一致性" {#crash-consistency}

    很多时候，我们希望即使程序崩溃、系统断电，程序维护的数据内部状态仍然是一致的。这被称为崩溃一致性（crash consistency）。一般来讲，数据库都实现了崩溃一致性。

!!! warning "POSIX 文件系统与崩溃一致性" {#posix-fs-crash-consistency}

    POSIX 标准没有规定如果不做 `fsync` 的话，整个系统崩溃（例如断电）后磁盘上的数据必须要满足什么状态。这就带来了一个很尴尬的问题：一些看起来没有问题的操作，在实际发生断电之后，就有可能导致非预期的数据丢失。例如经常可以看到的「原子更新」一个文件的操作：

    ```python
    with open(target + ".tmp", "w") as f:
        f.write(some_content)
    os.replace(target + ".tmp", target)
    ```

    假设没有崩溃，那么在同文件系统上，`rename` 确实可以保证是原子的：`target` 要么是修改前的文件，要么是修改后写入的新文件。但是系统实际写入到磁盘可能会发生这样的情况：`rename` 操作可能会先 flush 到磁盘上，然后实际的数据才会 flush，因此有可能会出现断电之后，`target` 变成一个空文件或者全为 0 的文件，破坏了崩溃一致性。对原子更新文件的操作，正确的步骤应为：

    1. 写入临时文件，对临时文件做 fsync。
    2. 调用 rename 替代目标文件。
    3. 对该文件的父目录 fd 做 fsync，保证替换操作落盘。

    不过，**下文介绍的 rsync** 默认（不加 checksum 与 fsync 参数时）更新文件时不会做上述的操作，在一些文件系统上有可能会出现大小和 mtime 一样，但是内容损坏的文件。因此如果在 rsync 传输时发生断电，建议重跑时添加 checksum 检查。

    OSDI 2014 的论文 [All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai) 讨论了这个话题，可以作为参考来阅读。

即使应用实现了崩溃一致性，如果备份工具直接复制对应的文件，那么得到的文件也有可能是不一致的——这个文件可能前半部分在 A 状态，后半部分在 B 状态。因此，备份数据库一般都使用数据库软件提供的 dump 工具导出 SQL，而不是直接用 rsync 等工具简单复制数据库对应的存储文件。

如果需要备份的文件有一致性的要求，并且不方便使用专用的工具，那么也可以使用文件系统的快照功能避免上述提到的问题。

最后，在有条件的情况下，需要验证备份的有效性，避免出现备份损坏或不完整的情况。

!!! example "反面例子" {#negative-example}

    2017 年，GitLab 由于操作失误，在错误的数据库主机上执行了命令导致数据丢失。尽管设置了各种备份，他们没能够第一时间有效恢复：

    - LVM 备份每天执行一次，上一次执行还是手动在 6 小时之前做的；备份的数据会加载到 staging 环境里面，但是 webhook 数据会被删除。
    - 常规备份每天执行一次，但是没人知道备份到了哪里；等到找到的时候发现备份结果只有几个字节。
    - PostgreSQL 的备份因为版本不兼容，实际上一直运行失败，啥都没备份。
    - Azure 的磁盘快照没有给数据库服务器开启。
    - S3 的备份也是空的。

    于是最后，五重备份只留下了一个 6 小时前、没有 webhook 数据的备份。

## Rsync

Rsync 是最常用的文件同步工具之一，支持本地复制和远程复制。相比于 `cp`（本地）和 `scp`（SSH 远程），`rsync` 可以做到增量复制，只复制文件中发生变化的部分，并且能够保留文件完整的元数据信息。Rsync 也是从镜像站点同步完整镜像的事实标准。

### 文件传输 {#rsync-transfer}

最常用的命令：

```shell
rsync -avP --delete /path/to/source /path/to/destination
```

参数含义如下：

|    参数    |              说明              |
| :--------: | :----------------------------: |
|    `-a`    |  归档模式，等同于 `-rlptgoD`   |
|    `-r`    |          递归复制目录          |
|    `-l`    |          保留符号链接          |
|    `-p`    |          保留文件权限          |
|    `-t`    |     保留修改时间（mtime）      |
|    `-g`    |        保留 group 信息         |
|    `-o`    |        保留 owner 信息         |
|    `-D`    |     保留设备文件与特殊文件     |
|    `-v`    |            详细输出            |
|    `-P`    | 保留传输一部分的文件且显示进度 |
| `--delete` | 删除目标目录中源目录没有的文件 |

以下提供一些参考示例。

将 `/A` 文件复制到 `/tmp/A`：

```shell
rsync -avP /A /tmp/A
# 或者
rsync -avP /A /tmp/
```

将 `/etc` 文件夹复制为/复制到 `/tmp/example`。区别在 source 的结尾是否有 `/`，如果没有的话，源文件夹就会**作为一个整体**复制到目标文件夹内；否则如果有 `/`，源文件夹内的**内容**会被复制到目标文件夹内。

```shell
rsync -avP /etc /tmp/example1/
# 此时 /etc/passwd 对应 /tmp/example1/etc/passwd
rsync -avP /etc/ /tmp/example2/
# 此时 /etc/passwd 对应 /tmp/example2/passwd
```

!!! warning "是否要在目标路径后添加 `/`？" {#should-i-add-slash-at-target-path}

    在以上的例子中，我们给目标路径（`/tmp/example1/` 和 `/tmp/example2/`）结尾都添加了 `/`。这是因为如果不在目标结尾添加 `/`，如果原始路径是文件或者**空目录**，并且目标路径不存在的话，rsync 的行为会变成复制并重命名为目标路径。对以下的例子，结果会出现区别：

    ```shell
    mkdir /tmp/example3
    rsync -avP /tmp/example3 /tmp/example4
    # rsync 将 /tmp/example3 复制并重命名为 /tmp/example4
    rsync -avP /tmp/example3 /tmp/example5/
    # rsync 将 /tmp/example3 复制到 /tmp/example5 目录下，即 /tmp/example5/example3
    ```

    在编写脚本的时候，这可能会出现问题，因为如果在测试时没有考虑到原始路径是空目录的情况，那么脚本在运行时就可能会出现意外的行为（例如后续的脚本假设 rsync 会将文件夹复制到目标目录下，但是实际上 rsync 却将其重命名了）。因此，**建议在目标目录路径结尾都添加 `/`**，以避免这种情况的发生。

作为 `scp` 的高效替代，`rsync` 也支持基于 SSH 的远程复制（远程服务器也需要安装 rsync）。可以使用 `-z` 开启压缩，以 CPU 为代价减小传输量。`rsync` 对增量复制的支持允许了「断点续传」的功能，在网络情况欠佳的时候尤其有用。

```shell
rsync -avPz user@remote:/path/to/source /path/to/destination
rsync -avPz /path/to/source user@remote:/path/to/destination
```

如果远程服务器需要特殊的 `ssh` 参数（例如端口），并且不想修改 `~/.ssh/config`，可以使用 `-e` 参数：

```shell
rsync -avPz -e "ssh -p 2222" user@remote:/path/to/source /path/to/destination
```

!!! note "rsync 的 sender、generator 和 receiver" {#rsync-sender-generator-receiver}

    通过网络传输数据时，rsync 在接收端会有 generator 和 receiver 两个进程，在发送端有 sender 进程。大致的流程如下：

    1. Client 与 server 握手，根据是发送还是接收文件决定谁是 sender、谁是 receiver/generator。sender 遍历本地文件，发送文件列表。
    2. Generator 收到文件列表后，对比本地文件[^inc-rec]。在不添加 `--checksum` 选项的情况下，generator 只会检查文件的修改时间（mtime）和大小是否与文件列表的一致。对不一致的文件，generator 会将本地文件分块，计算强校验和（慢、可靠）和弱校验和（滚动、快速、容易冲突），发送给远端。这里 generator 相当于是**生成**文件传输请求的程序。
    3. Sender 进程收到分块校验和信息后，与本地比较，然后传输差异部分给 receiver。
    4. Receiver 进程根据 sender 的指令更新本地文件。

    这种结构实现了简单的流水线，可以一边让 generator 计算哈希，一边 sender 发送数据，一边 receiver 处理接收的数据。

    有关 rsync 算法细节，也可以阅读 [rsync 的技术报告](https://github.com/RsyncProject/rsync/blob/master/tech_report.tex)。

[^inc-rec]: 从 rsync 3.0 开始，如果发送端和接收端都足够新，并且没有使用特定的选项，那么 `--inc-recursive` 参数是默认启用的，此时 Generator 不需要等待完整的文件列表就可以开始操作。但是常用的 `--delay-updates` 选项也会关闭这个行为。

### 镜像同步 {#rsync-mirror}

Rsync 同时也可以作为服务端（daemon 模式）对外提供 rsync 服务，默认端口为 TCP 873。

!!! tip "Rsync over TLS" {#rsync-over-tls}

    Rsync 默认为明文协议，不过其支持通过其他反向代理工具（例如 Nginx 的 stream 模块）实现 TLS 加密，默认端口为 874，需要使用 `rsync-ssl` 命令连接。

以下介绍与镜像同步（mirrors）相关的服务端与客户端配置。其他用途可视情况自行调整。

#### Rsync 服务端配置 {#rsync-server}

Debian 默认的 rsync 的 systemd 服务依赖于 `/etc/rsyncd.conf` 文件，同时 `/usr/share/doc/rsync/examples/rsyncd.conf` 提供了一个参考范例。

一份用于镜像站点的 `rsyncd.conf` 可能如下所示：

```ini
motd file = /etc/rsyncd/rsyncd.motd
pid file = /var/run/rsyncd.pid
log file = /var/log/rsyncd.log
max verbosity = yes
transfer logging = yes
ignore nonreadable = yes
# 需要 adduser --system rsyncd
uid = rsyncd
gid = nogroup
use chroot = yes
dont compress = *
max connections = 50
refuse options = checksum
read only = true
timeout = 240
reverse lookup = no
```

其中比较重要的参数有：

- 安全性相关：rsync daemon 会以 root 身份运行，在收到请求后会 fork 出子进程实际处理请求。`uid` 与 `gid` 用于子进程降权，`use chroot` 用于限制访问范围，避免非预期的漏洞泄漏系统中的其他文件。由于镜像站点肯定不允许用户修改文件，因此 `read only` 应当设置为 `true`。
- 性能相关：`max connections` 用于限制总连接数，`timeout` 用于限制连接超时时间，防止被未响应的客户端长时间占用资源。`dont compress` 与 `refuse options` 用于禁用压缩（如果需要传输的文件大多已经是压缩过的）与检验和（会大量占用服务器 CPU）。`reverse lookup` 用于关闭反向 DNS 查询，避免 DNS 问题导致的连接延迟。

之后就是定义暴露的模块（module）：

```ini
[repo1]
path = /path/to/repo1

[repo2]
path = /path/to/repo2
```

模块是 rsync URL 的第一层，例如 `rsync://server/repo1/somedir/` 中，`repo1` 就是模块名。配置完成之后，可以使用 `rsync://server/` 列出全部模块，`rsync rsync://server/repo1` 来确认，并且采用类似的命令同步某个模块的全部文件。

!!! tip "同时启用多个 rsync 服务" {#enable-multiple-rsync-services}

    如果有需要多个 daemon 的需求（例如需要多个 rsync 服务端 bind 到不同的 IP 地址上），可以使用 systemd 的[模板单元格式](../service.md#unit-template)手动编写 `rsync@.service` 文件。

    同时 `rsyncd.conf` 格式支持导入其他的配置文件，因此不同服务的共通部分可以提取出来。其中 `&include` 用于导入模块的定义，`&merge` 用于导入配置，类似如下：

    ```ini
    # common.inc 包含配置
    &merge /etc/rsyncd/common.inc
    # common.conf 包含模块定义
    &include /etc/rsyncd/common.conf
    ```

!!! tip "使用 systemd 安全加固 rsync 服务" {#secure-rsync-with-systemd}

    [Systemd 服务的安全加固参数](../service.md#service)可以帮助避免未知的安全问题影响 rsync 服务，特别是在 [rsync 于 2025 年 1 月暴露了多个 CVE 的情况下](https://kb.cert.org/vuls/id/952657)（其中两个是服务端的漏洞），这样的加固就显得更加重要。

    一份参考 `rsync@.service` 如下，其中包含安全加固以及降低 IO 与 CPU 优先级的设置（这同样也是[科大镜像站目前使用的配置](https://docs.ustclug.org/services/mirrors/rsync/)）：

    ```ini
    [Unit]
    Description=fast remote file copy program daemon
    ConditionPathExists=/etc/rsyncd/rsyncd-%i.conf
    After=network.target network-online.target

    [Service]
    Type=exec
    PIDFile=rsyncd-%i.pid
    ExecStart=/usr/bin/rsync --daemon --no-detach --config=/etc/rsyncd/rsyncd-%i.conf

    Nice=19
    IOSchedulingClass=best-effort
    IOSchedulingPriority=7
    IOAccounting=true

    ProtectSystem=strict
    ProtectHome=true
    ProtectProc=invisible
    ProtectControlGroups=true
    ProtectKernelModules=true
    ProtectKernelTunables=true
    PrivateTmp=true
    PrivateDevices=true
    NoNewPrivileges=true
    MemoryDenyWriteExecute=true

    ReadWritePaths=/var/log/rsyncd

    [Install]
    WantedBy=multi-user.target
    Alias=rsyncd@.service
    ```

    也可以考虑将 `uid` 与 `gid` 修改为在 systemd 服务中配置（而不是让 daemon 自己降权），并且提供 `chroot` 等必要的 capability。

!!! tip "Rsync 反向代理" {#rsync-reverse-proxy}

    [ustclug/rsync-proxy](https://github.com/ustclug/rsync-proxy) 项目支持基于模块名的 rsync 反向代理，可以将不同的模块放在不同的服务器上，由 rsync-proxy 代理到不同的后端服务器上。

#### Rsync 客户端参数 {#rsync-client}

一份参考的完整参数如下（修改自 [ustcmirror-images 的 rsync 同步脚本](https://github.com/ustclug/ustcmirror-images/blob/2915ed8c403090f54f4295d8ceef63a12bbaf471/rsync/sync.sh)）：

```shell
rsync -pPrltvH --partial-dir=.rsync-partial --timeout 14400 --safe-links --delete-excluded --delete-delay --delay-updates --sparse --max-delete 4000 rsync://server/repo1/ /path/to/destination
```

其中部分参数含义如下：

|        参数         |                                    说明                                    |
| :-----------------: | :------------------------------------------------------------------------: |
|        `-H`         |                                 保留硬链接                                 |
|   `--partial-dir`   |                       保证部分传输的文件均在该目录中                       |
|     `--timeout`     |                                  超时时间                                  |
|   `--safe-links`    | 忽略指向对应仓库外部的符号链接，避免有问题的符号链接导致其他文件非预期暴露 |
| `--delete-excluded` |                           删除被排除（exclude）的文件                            |
|  `--delete-delay`   |       在同步完成后再删除文件，避免在同步过程中删除文件导致仓库不可用       |
|  `--delay-updates`  |       在同步完成后再更新文件，避免在同步过程中更新文件导致仓库不可用       |
|     `--sparse`      |                            保留稀疏文件的稀疏性                            |
|   `--max-delete`    |              限制删除文件的数量，避免误操作导致大量文件被删除              |

### 包含与排除 {#rsync-include-exclude}

Rsync 支持 `--include` 与 `--exclude` 参数。简单来讲，rsync 的处理规则如下：

1. 每个文件/文件夹会按照用户在命令行中提供的顺序匹配，如果命中，则会被处理，后续的规则对该文件不再生效。具体匹配的规则可参考 [rsync.1][rsync.1] 手册的 "PATTERN MATCHING RULES" 部分。
2. 如果没有命中任何规则，那么会被包含。
3. 目录的包含与排除处理。

   - 如果某个文件夹被 `--exclude` 排除，那么它的内容都不会被遍历到。因此如果要包含 `a/b/c/d`，那么 `a/`, `a/b/`, `a/b/c/` 都不能够被排除。
   - 如果需要包含某个目录和目录下的内容，需要使用 `***`，例如 `--include=a/***`（等价于 `--include=a/ --include=a/**`）。如果只写 `--include=a/`，那么只有 `a` 这个目录本身能够匹配到对应的规则。

!!! question "匹配练习" {#matching-exercise}

    请尝试分别写出符合以下条件的 rsync 参数，假设需要从 src 同步到 dst：

    1. 排除 src 下的 `manjaro` 目录（不要排除其他名称包含 `manjaro` 的文件或目录）。
    2. 排除所有名称为 `s390x` 的目录。
    3. 排除 src 下的 `cloud` 目录，但是需要保留 `cloud` 目录下的所有 `repodata.json` 文件。

### SSH 限制 rsync 访问 {#rsync-ssh}

rsync 支持利用 [rrsync 脚本][rrsync.1]限制使用 SSH 连接的用户只能够使用 rsync 读写指定的目录，确保用户不会通过 SSH 执行其他命令，或者访问到指定目录以外的文件。

详情可以参考[本教程关于 SSH 的章节](../../dev/ssh.md#authorized-keys)。

### 文件备份 {#rsync-backup}

Rsync 本身不是完整的备份工具，其没有版本管理功能，因此如果某个文件被误删除/修改，那么 rsync 会将这个变化同步到备份中。不过基于 rsync 高效复制文件的能力，有工具实现了基于 rsync 和文件系统硬链接功能的备份，例如 Linux Mint 的 [Timeshift](https://github.com/linuxmint/timeshift) 项目就通过硬链接实现不同时间点备份的去重操作，而 rsync 负责文件的复制。

## 备份配置示例 {#backup-examples}

以下是一些实际使用的备份配置示例（其中一些严格意义来说，不是完整的备份方案），以供读者参考。

### 使用 restic 备份到 Backblaze B2 {#restic-backblaze}

restic 是一款现代的备份工具，支持使用包括本地、SFTP、S3 等多种后端存储备份数据，同时支持加密、多主机备份、版本管理等功能。Backblaze B2 云对象存储则以实惠的价格（截至 [2026 年 5 月](https://www.backblaze.com/blog/backblaze-pricing-and-product-updates/)，每月存储开销 6.95 美元/TB；下载量超过存储 3 倍后流量收费 0.01 美元/GB）与对自动化程序友好的 API 成为了个人用户的热门选择。

首先在 Backblaze 处创建桶和 Application Key，记录下 Bucket 名称和 Application Key 的 ID 和 Key。

!!! note "为每台主机设置单独的 Application Key" {#application-key-per-host}

    为了安全起见，建议为每台需要备份的主机创建单独的 Application Key，以便单独吊销。

之后设置环境变量并初始化仓库：

```shell
export B2_ACCOUNT_ID="your_account_id"
export B2_ACCOUNT_KEY="your_account_key"
export RESTIC_REPOSITORY="b2:your_bucket_name:/"
export RESTIC_PASSWORD="your_strong_password"  # restic 使用这个密码加密备份数据
export RESTIC_HOST="your_hostname"  # 用于区分不同主机的备份

restic init
```

!!! tip "也可使用 S3 兼容模式连接 Backblaze B2" {#use-s3-compatible-mode}

    事实上，由于使用的第三方库的错误处理问题，[restic 官方文档目前更建议使用 S3 兼容模式连接 Backblaze B2](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#backblaze-b2)：

    ```shell
    export AWS_ACCESS_KEY_ID="your_account_id"
    export AWS_SECRET_ACCESS_KEY="your_account_key"
    # 以下 endpoint 需要根据桶所在的实际区域修改
    export RESTIC_REPOSITORY="s3:https://s3.us-east-005.backblazeb2.com/your_bucket_name"
    # ...
    ```

    有关 S3 兼容模式的注意事项，请参阅上述文档。

之后就可以备份了，不过先让我们排除一些不需要备份的目录：

```shell title="excludes"
.local/share/Trash/
.cache/
.local/share/Steam/steamapps/
target/
node_modules/
.cargo/registry/
.cargo/git/
```

以上的排除项是针对备份个人电脑的家目录设置的，排除了回收站、缓存、Steam 游戏库、Rust 与 Node.js 的依赖与构建产物等目录。可以根据自己的实际情况调整。

之后就可以执行备份了：

```shell
restic backup \
  --one-file-system \
  --exclude-file=/path/to/excludes \
  /home/username
```

备份完成后，可以使用以下命令查看备份状态：

```shell
# 查看所有的备份
restic snapshots
# 查看某个备份下的所有文件
restic ls <snapshot_id>
# 使用 FUSE 挂载备份
restic mount /path/to/mountpoint
```

备份积累到一定程度后，可以参考[以下命令](https://restic.readthedocs.io/en/latest/060_forget.html#removing-snapshots-according-to-a-policy)清理旧的备份：

```shell title="每个主机保留最近 100 个备份"
restic forget --group-by=host --keep-last 100
```

!!! note "Forget 与 Prune" {#restic-forget-vs-prune}

    restic 的「forget」是一项轻量级的操作，仅从索引中删除被 forgot 的快照信息，但并不实际删除任何文件。当以此方式清理的备份数量较多或备份间发生较大的变化，你可能正在为已经无法（或难以）恢复的备份文件支付额外的存储费用。

    restic 的「prune」操作会扫描索引与存储内容并将未被引用的文件真正地从存储桶中删除。Prune 是一项可能耗时较久的操作，且在有 prune 操作运行时，你无法向存储桶中新增备份，因此常见的做法是将 forget 与 prune 分离，以更低的频率偶尔运行 `restic prune`。

    对于低频备份操作，你也可以使用 `restic forget --prune` 在一条命令中完成 forget 和 prune 两个操作。

建议定时进行备份，以下是一个参考的 systemd timer 配置。其中 `/etc/restic/env` 存储环境变量信息（记得限制权限！），`/usr/local/bin/restic-backup.sh` 则是调用上述备份命令的脚本。

```ini title="restic-backup.service"
[Unit]
Description=Backup to B2 by restic

[Service]
Type=oneshot
EnvironmentFile=/etc/restic/env
ExecStart=/usr/local/bin/restic-backup.sh
```

```ini title="restic-backup.timer"
[Unit]
Description=Run restic backup daily with random delay

[Timer]
OnCalendar=daily
RandomizedDelaySec=3600
Persistent=true

[Install]
WantedBy=timers.target
```

!!! note "restic 的缓存" {#restic-cache}

    默认情况下，restic 会在 `$XDG_CACHE_HOME/restic` 或 `~/.cache/restic` 下缓存一些索引文件以提升性能。不过 systemd 默认不会给服务设置 `XDG_CACHE_HOME` 和 `HOME` 环境变量。因此，环境变量文件中需要额外设置 `RESTIC_CACHE_DIR`，或前述的与家目录相关的环境变量。

### 使用 snapper 定时创建 Btrfs 快照 {#snapper-snapshots}

虽然快照不是备份，但是快照可以作为备份方案的一部分：

- 快照可以保证数据的一致性
- 对误删除文件的场景（例如不小心把 `rm -rf ./*` 敲成了 `rm -rf /*`）可以快速恢复文件
- 创建快照一般来说是非常快速的操作，开销较小

由 OpenSUSE 维护的 [snapper](https://github.com/openSUSE/snapper) 可以定时创建、管理 Btrfs 或 LVM 的快照。以下介绍其与 Btrfs 配合使用的场景。

假设系统 rootfs 为 Btrfs，有两个 Btrfs subvolume：[`@`（`/`）与 `@home`（`/home`）](./filesystem.md#btrfs-subvolume)，那么创建对应的配置：

```sh
sudo snapper -c root create-config /
sudo snapper -c home create-config /home
```

!!! note "在给 `/` 创建配置时的注意事项" {#note-on-creating-config-for-root}

    给 `/` 设置自动快照的一种用途是在系统升级出现问题时回滚到以前的状态。不过你应该不会希望回滚系统的时候把系统日志、你的个人数据、虚拟机磁盘、临时文件等等也一起回滚了。这些不希望被回滚（被快照）的目录需要创建单独的 subvolume，避免在给 `@` 打快照的时候被包含。

    可以参考 [SUSE 的手册](https://documentation.suse.com/smart/systems-management/html/snapper-basic-concepts/index.html#snapper-subvolumes)做调整。

相关配置信息存储在 `/etc/snapper/configs/root` 和 `/etc/snapper/configs/home` 中，可以编辑来调整快照的保留方案（主要需要设置的是每小时、每天、每周、每月、每年需要保留多少快照等），文档可参考 [snapper-configs(5)][snapper-configs.5]。之后启用 `snapper-timeline.timer` 和 `snapper-cleanup.timer` 定时器即可。如果希望每次开机的时候都给 `root` 创建快照，也可以启用 `snapper-boot.timer`。

在进行首次快照后，可以看到在 `/` 和 `/home` 下多出了 `.snapshots` 目录，可以从其中访问快照内容（默认只读）：

```console
$ sudo ls /.snapshots
1
$ sudo ls /.snapshots/1
info.xml  snapshot
$ sudo ls /.snapshots/1/snapshot/
bin  boot（后续内容省略）
```

同时可以使用 `snapper` 命令查看或删除快照：

```console
$ sudo snapper -c root list
# │ Type   │ Pre # │ Date                     │ User │ Cleanup  │ Description │ Userdata
──┼────────┼───────┼──────────────────────────┼──────┼──────────┼─────────────┼─────────
0 │ single │       │                          │ root │          │ current     │
1 │ single │       │ Thu Jan 15 04:50:37 2026 │ root │ timeline │ timeline    │
$ sudo snapper -c root delete 1
```

其他和 snapper 相关的用法可以参考手册等资料。
