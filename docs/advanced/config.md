---
icon: simple/ansible
---

# 配置管理工具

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

### 基础配置 {#ansible-basic}

创建给 Ansible 的项目目录之后，首先需要配置的是需要运行的目标。所有 Ansible 可以连接的机器被称为 [inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/index.html)，可以用 INI 或者 YAML 格式编写。本文使用 YAML 格式，类似如下：

```yaml title="inventory.yml"
all:
  children:
    vm:
      hosts:
        vm1.example.com:
        vm2.example.com:
```

这里在 `vm` 这个组里定义了两台目标机器，可以根据自己的情况调整。之后添加 [`ansible.cfg`](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html) 文件进行配置，一份参考配置如下：

```ini title="ansible.cfg"
[defaults]
forks = 20  ; 默认并发为 5
inventory = inventory.yml  ; 指定默认 inventory 文件路径
interpreter_python = /usr/bin/python3  ; 指定在目标机器上使用的 Python 解释器路径
nocows = True  ; 不使用 cowsay 输出内容

[ssh_connection]
# 启用压缩、连接复用等机制
ssh_args = -C -o ControlMaster=auto -o ControlPersist=yes
```
