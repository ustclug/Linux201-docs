---
icon: simple/ansible
---

# 配置管理工具

!!! note "主要作者"

    [@taoky][taoky]

!!! warning "本文编写中"

<!--
ansible / pyinfra / home manager (nix), dotfile manager
-->

如果有比较长期维护过服务器的经验，那么你肯定会有这样的烦恼：随着需求等的变化，经常要东改一个配置，西装一个软件，过了几年之后，就很难再彻底搞清楚这台机器上面自己究竟干过啥了，如果机器突然 down 了，那么配置尽可能一样的新机器就会变成极其折磨的事情。

你可能听说过基于声明式配置的发行版 [NixOS](https://nixos.org/)，不过其学习曲线很陡峭，不太适合所有人。好消息是，使用自己熟悉的发行版（Debian），仍然有办法来有效管理好每台机器的配置。

## Ansible

Ansible 是 Red Hat 主导开发的自动化工具。简单地说，用户可以使用 YAML 编写需要在目标机器上执行的步骤，Ansible 会通过 SSH（或者其他的方式）连接到目标机器，按照用户给出的配置执行操作。不过，Ansible 比「批量 SSH 执行命令」要强大得多。

Ansible 的一项核心的概念是**幂等性**，即每一步不管执行多少次，结果都是一致的。Ansible 提供了大量的模块，这些模块绝大多数都要求填写希望达到的目标状态，例如希望安装 `vim`：

```yaml
- name: Install vim
  ansible.builtin.apt:
    name: vim
    state: present
```

Ansible 运行到这里的时候，会检查目标机器是否有安装了 `vim`，如果没有的话再执行安装操作。一个更复杂的例子是，我们希望配置服务器的 `/etc/nsswitch.conf`，将其中一部分项修改为我们需要的内容，此时可以使用 Ansible 提供的 `ansible.builtin.lineinfile` 模块，配合循环功能操作，确保文件的权限位，并且保留原始文件的备份：

```yaml
- name: Configure NSS to use SSSD
  ansible.builtin.lineinfile:
    path: /etc/nsswitch.conf
    regexp: '^[ \t]*{{ item.name }}[ \t]*:'
    line: '{{ item.name }}: {{ item.value }}'
    owner: root
    group: root
    mode: "0644"
    backup: true
  loop:
    - name: passwd
      value: files systemd sss
    - name: group
      value: files [SUCCESS=merge] systemd sss
    - name: shadow
      value: files sss
    - name: gshadow
      value: files sss
```

如果要使用单纯「批量 SSH」的工具来做相同的事情，就会复杂得多。当然，也可以单纯用 Ansible 执行任意的命令，此时的幂等性就需要自己来保证了。

!!! note "Ansible 的使用前提" {#ansible-requirements}

    Ansible 需要目标机器安装使用的 Ansible 支持的版本的 Python。如果目标机器过于精简或者太老，可能就无法符合要求。相关信息可参考[官方安装介绍](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html#node-requirement-summary)。

### 基础配置 {#ansible-basic}

创建给 Ansible 的项目目录之后，首先需要配置的是需要运行的目标。所有 Ansible 可以连接的机器被称为 [inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/index.html)，可以用 INI 或者 YAML 格式编写。本文使用 YAML 格式，类似如下：

```yaml title="inventory.yml"
all:
  children:
    vm:
      hosts:
        vm1.example.com:
        vm2.example.com:
    local:
      hosts:
        localhost:
          ansible_connection: local
    pve:
      hosts:
        pve1.example.com:
          ansible_user: root
```

这里在 `vm` 这个组里定义了两台目标机器，在 `local` 组中添加了本机（并通过 `ansible_connection` 配置，让 ansible 不要使用 SSH 连接，而是直接操作），在 `pve` 组内添加了一台需要使用 root SSH 连接的机器。YAML 中的 `all` 和 `children` 也可以跳过不写。

在添加 inventory 之后，就可以使用 `ansible` 的 [`ping` 模块](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ping_module.html)做最基础的连接测试了：

```sh
# 连接 local 组
ansible local -i inventory.yml -m ping
# 连接 inventory 内所有机器
ansible all -i inventory.yml -m ping
# 只连接 vm1.example.com
ansible all -i inventory.yml -m ping --limit vm1.example.com
```

如果连 inventory.yml 都不想写，也可以在敲命令的时候直接写目标，类似这样：

```sh
# 使用本地连接方式连接到本地
# 需要添加逗号，否则 ansible 会将其作为 inventory 文件名处理
ansible all -i "localhost," -c local -m ping
# 连到 vm1.example.com 和 vm2.example.com
ansible all -i "vm1.example.com,vm2.example.com" -m ping
# SSH root 连到 pve1.example.com
ansible all -i "pve1.example.com," -u root -m ping
```

!!! tip "正在使用密码管理器的 SSH Agent？" {#ansible-ssh-agent-prompt}

    一些密码管理器的 SSH Agent（例如 1Password）对同时建立多个 SSH 连接的请求支持不佳。因此在执行操作前，可以先加上 `ANSIBLE_FORKS=1` `ping` 一下所有需要操作的机器，手动全部同意、建立连接后，再执行运维操作（同时建议按照下述设置 `ControlPersist=yes`）。

之后添加 [`ansible.cfg`](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html) 文件进行配置，一份参考配置如下：

```ini title="ansible.cfg"
[defaults]
forks = 20  ; 默认并发为 5
inventory = inventory.yml  ; 指定默认 inventory 文件路径，可以省略掉 -i
interpreter_python = /usr/bin/python3  ; 指定在目标机器上使用的 Python 解释器路径
nocows = True  ; 不使用 cowsay 输出内容

[ssh_connection]
# 启用压缩、连接复用等机制
ssh_args = -C -o ControlMaster=auto -o ControlPersist=yes
```

!!! note "默认的 SSH 参数" {#ansible-default-ssh}

    Ansible 的 [SSH 连接](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ssh_connection.html)[默认使用的参数](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ssh_connection.html#parameter-ssh_args)为 `-C -o ControlMaster=auto -o ControlPersist=60s`。

    以上样例中修改为了 `ControlPersist=yes`，这样即使隔了一段时间运行新的 Ansible playbook，也可以继续复用之前的连接。此外，Ansible 默认的[连接复用控制文件存储目录](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ssh_connection.html#parameter-control_path_dir)为 `~/.ansible/cp`，因此即使 `~/.ssh/config` 中有连接复用的配置，Ansible 也还会尝试再次建立连接。
