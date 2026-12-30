---
icon: material/tunnel-outline
---

# 隧道组网

<!-- !!! note "主要作者"

    [@yuanyiwei][yuanyiwei]、[@sscscc][sscscc]、[@tiankaima][tiankaima] -->

!!! warning "本文编写中"

你可能会想把自己放在不同地方的设备都接入到自己的内网中，此时你就需要使用隧道将自己的设备连接起来，组建自己的虚拟内网了。在本文中，我们会重点关注 WireGuard。WireGuard 是基于 UDP 的协议，设计简洁，Linux 内核也包含了高性能的支持。

## 基础知识 {#intranet-basic}

简单来说，隧道需要在系统中添加相关的虚拟网络接口，并且配置路由表将需要的流量发送至对应的网络接口。接口获取数据之后，会给数据包封装上自己的一层，通过物理网络传输到另一端后，再解包拿到实际的数据。

!!! note "二层与三层隧道" {#l2-l3-tunnel}

    在讨论中，我们经常可以听到链路层（L2）与网络层（L3）的隧道，前者网络接口接收的是以太网帧（基于 MAC 地址寻址、转发），后者是 IP 数据包。在 L2 隧道组成的虚拟网络中，所有的节点都在同一个虚拟的交换机上，可以直接进行二层通信；而在 L3 的虚拟网络上，有一些节点相当于是虚拟的路由器，通过路由机制寻址，可以在不同的网段。

    L3 隧道通常不会转发局域网内的广播和链路本地组播流量，因此依赖这些机制的服务发现（如 mDNS）和一些游戏的局域网联机功能可能无法直接使用。并且在 L2 网络下，在 IP 不变的情况下迁移机器（虚拟机）会比 L3 简单得多（虚拟交换机会自动学习、更新自己的 MAC 转发表，L3 网络下就需要额外的机制来更新路由了）。不过，这也是 L2 的缺点：节点很多的时候，广播流量带来的开销就会成为无法忽视的问题。

!!! note "TUN 与 TAP" {#tun-tap}

    TUN 与 TAP 是虚拟的网络接口，允许获取数据包后让用户空间的程序处理数据。其中 TUN（Tunnel）工作在 L3，直接接收和发送 IP 数据包，而 TAP 工作在 L2，处理以太网帧。在 Linux 上，对应的设备文件都是 `/dev/net/tun`。

    使用 `ip tuntap` 可以管理 TUN 与 TAP：

    ```console
    $ ip tuntap
    vnet1: tap vnet_hdr
    tailscale0: tun multi_queue vnet_hdr
    ```

    注意内核原生支持的虚拟网络接口（例如 WireGuard）不是 TUN/TAP。

!!! note "隧道与 MTU" {#intranet-mtu}

    (TODO)

!!! tip "怎么防止虚拟网络接口自己路由到自己？" {#intranet-routing}

    (TODO)

## WireGuard

## Tailscale

## 其他方案 {#intranet-other-solutions}

### OpenVPN

### IPsec 与 strongSwan {#ipsec-strongswan}

### tinc

<!-- 在网络中，隧道是一种将数据包从一个网络节点封装并传输到另一个网络节点的技术。它可以用于在两个不同的网络之间建立虚拟连接，也可以用于绕过防火墙或其他网络限制。

在隧道中，数据包会被封装在一个新的数据包中，并使用隧道协议进行传输。

在虚拟专用网络（VPN）中，隧道用于将用户设备与 VPN 服务器之间的通信加密并封装。这使得用户设备可以安全地连接到 VPN 服务器，并通过 VPN 服务器访问受限的网络资源，通常是内网环境（IntraNet）下的各种服务。

如今略显陈旧的 PPTP、SSTP、L2TP 协议下面不再提及。一些高校和企业使用的深信服 EasyConnect 由于服务端并未放出，且其仍在使用过时的 Java applet 实现 SSL VPN，因此略过。

## IPsec

标准化程度高，支持广泛

### GRE over IPsec

### IKEv2

IKEv2 是一种安全性高、易于配置的 VPN 协议，由 IPsec 负责数据的传输安全，基于 UDP 协议。大部分系统都内建了对 IKEv2 协议的支持。

#### 安装 strongSwan {#install-strongswan}

在 Linux 上的开源 IKEv2/IPsec 实现有 strongSwan、Libreswan，和已经停止更新的 Openswan。本文使用 strongSwan，对应包为 `strongswan`。

strongSwan 当前提供多种 daemon：

- `strongswan-starter.service` 来自 `strongswan-starter`
- `strongswan.service` 来自 `charon-systemd`

TODO

也可以使用如 [yangzhaofengsteven/strongswan](https://hub.docker.com/r/yangzhaofengsteven/strongswan) 等 docker 镜像。

#### 配置证书和路由 {#configure-certificates-and-routing}

## AnyConnect

AnyConnect 是由思科开发的专用 VPN 协议，由 TLS 负责数据的传输安全。其客户端易于使用、并且跨平台，该协议较为流行。

然而 AnyConnect 作为 Cisco 专有协议，我们一般使用兼容 AnyConnect 协议的服务端 [openconnect/ocserv](https://gitlab.com/openconnect/ocserv)。

### 安装 ocserv {#install-ocserv}

[yangzhaofengsteven/ocserv](https://hub.docker.com/r/yangzhaofengsteven/ocserv) docker 镜像

## OpenVPN

OpenVPN 是一款开源的 VPN 协议，使用 TLS 进行认证。相比其他协议，其服务端性能开销较大。

## WireGuard

WireGuard 是一种现代的 VPN 协议，速度快、配置简单、安全性良好，基于 UDP 协议。现代 Linux 内核实现了 WireGuard。而其用户态工具则由 `wireguard-tools` 包提供。

### 生成密钥对 {#generate-wireguard-keypair}

每个 WireGuard 接口都需要一个私钥和公钥。`wg genkey` 生成一个私钥，`wg pubkey` 根据输入的私钥输出公钥。

使用下面的命令生成密钥对：

```shell
wg genkey | tee privatekey | wg pubkey > publickey
```

这将在当前目录下生成两个文件：`privatekey` 和 `publickey`。

### 基于 `wg-quick` 工具设置 WireGuard 接口 {#configure-wireguard-with-wg-quick}

这里以一个简单的场景为例，两台机器 A 和 B 进行组网。其中 A 有公网 IP，对应域名 `example.com`。

A 的配置如下：

```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <A 的私钥>

[Peer]
PublicKey = <B 的公钥>
AllowedIPs = 10.0.0.4/32
```

B 的配置如下：

```ini
[Interface]
Address = 10.0.0.4/24
PrivateKey = <B 的私钥>

[Peer]
PublicKey = <A 的公钥>
Endpoint = example.com:51820
AllowedIPs = 10.0.11.0/24
PersistentKeepalive = 25
```

上述配置文件中，密钥的替换成密钥的**内容**，而不是密钥文件的路径。

设备 A 的 VPN 内部 IP 地址设置为 `10.0.0.1`，设备 B 的 VPN 内部 IP 地址设置为 `10.0.0.4`，子网掩码为 24 位。

`PersistentKeepalive = 25` 代表每 25 秒发送一个无实质数据的心跳包，用于在 NAT 或防火墙环境中保持连接活跃。

`AllowedIPs` 指定了可以通过 VPN 发送到哪些 IP 地址的数据。例如 `10.0.0.1/32` 表示只有目标为 `10.0.0.1` 的数据包可以通过 VPN 发送给对方。

配置文件需要写在 `/etc/wireguard/<配置名>.conf` 中。例如：`/etc/wireguard/wg0.conf`。

#### 启停 WireGuard 接口 {#manage-wireguard-interface}

使用 `wg-quick` 工具启动 WireGuard 接口：

```shell
sudo wg-quick up wg0
sudo wg-quick down wg0
```

其中 `wg0` 是配置文件的名称，不包括 `.conf` 后缀。

也可以基于 systemd 对 `wg-quick` 工具生成的接口进行管理：

```shell
sudo systemctl start wg-quick@wg0
sudo systemctl stop wg-quick@wg0
```

### 基于 interface 设置 WireGuard 接口 {#configure-wireguard-with-interface}

场景同上，B 的配置如下：

```shell
auto wg0
iface wg0 inet static
    address 10.0.0.4
    netmask 255.255.255.255
    pointopoint 10.0.0.1
    pre-up ip link add dev $IFACE type wireguard
    post-down ip link del dev $IFACE
    up wg set $IFACE private-key /path/to/B_privatekey peer /path/to/A_publickey endpoint example.com:51820 allowed-ips 0.0.0.0/0,::/0
```

使用传统的 `ifupdown` 工具即可启停 WireGuard 接口：

```shell
sudo ifup wg0
sudo ifdown wg0
```

### 检查接口状态 {#check-wireguard-interface-status}

可以使用 `wg` 命令查看当前的 WireGuard 状态：

```shell
sudo wg
```

## Headscale

在部分场景下，单纯 Wireguard 不能很好满足需求，例如需要 peer-to-peer 之间的互联（不经过中心节点），或者在更复杂的网络环境下。[Tailscale](https://tailscale.com/kb/1151/what-is-tailscale) 便是一个解决方案，我们这里介绍 Headscale，一个开源的 Tailscale 服务端实现。

> Headscale 仅是 Tailscale 的一个开源、可自行部署的实现，客户端仍需要使用 Tailscale。

### 安装 Headscale {#install-headscale}

截止编辑时，Headscale 尚不提供 apt repo，需要在 [GitHub Release](https://github.com/juanfont/headscale/releases) 选择 `.deb` 安装：

```shell
wget --output-document=headscale.deb <URL>
sudo apt install ./headscale.deb
```

### 配置 Headscale {#configure-headscale}

配置文件位于 `/etc/headscale/config.yaml`，默认配置文件：<https://github.com/juanfont/headscale/blob/main/config-example.yaml>

### 启动 Headscale {#start-headscale}

```shell
sudo systemctl enable --now headscale
sudo systemctl status headscale
```

### 安装 Headscale-ui {#install-headscale-ui}

与 Tailscale 不同，Headscale 目前没有集成的 Admin Console，可以部署 [headscale-ui](https://github.com/gurucomputing/headscale-ui) 替代部分功能。这是一个纯静态的 Web 界面，可以在 [GitHub Release](https://github.com/gurucomputing/headscale-ui/releases) 下载 `headscale-ui.zip`。

```shell
wget --output-document=headscale-ui.zip <URL>
unzip headscale-ui.zip -d /var/www/headscale-ui
```

### 配置反向代理 {#configure-headscale-reverse-proxy}

以 Caddy 为例，我们演示如何配置 Headscale & Headscale-ui：

```txt title="/etc/caddy/Caddyfile"
headscale.****.**** {
        handle_path /web* {
                root * /var/www/headscale-ui
                file_server
        }

        reverse_proxy * 127.0.0.1:8080
}
```

Nginx 配置文件可以参考：<https://headscale.net/ref/integration/reverse-proxy/#nginx>

### 设置 API Key {#configure-headscale-api-key}

```shell
sudo headscale apikeys create --expiration 9999d
```

通过浏览器访问 `/web`，在 Settings 界面中填写 API Key。

### 添加用户 {#add-headscale-user}

```shell
sudo headscale users create <NAME>
```

### 客户端设置 {#configure-headscale-client}

与一般连接 Tailscale 方法不同，需要指定 `--login-server` 和 `--auth-key`：

```shell
tailscale up --login-server <URL> --authkey <KEY>
```

其中 `authkey` 可以在管理面板（headscale-ui）中获取，也可以使用下面的命令：

```shell
sudo headscale preauthkeys create --user <NAME>
```

### 列出其他节点 {#list-headscale-nodes}

```shell
tailscale status
``` -->
