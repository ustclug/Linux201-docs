---
icon: simple/git
---

# Git 使用技巧

!!! note "主要作者"

    [@tiankaima][tiankaima]、[@taoky][taoky]

!!! success "本文已完成"

本部分面向已经了解 git 最基本的操作的用户。如果你从未使用过 git，请参考网络上的其他教程，例如 USTC Vlab 项目的 [Git 简明教程](https://vlab.ustc.edu.cn/docs/tutorial/git/)。

## 基本概念 {#basic-concepts}

### Object {#git-object}

对象（Object）是 git 存储数据的基本单元，存储在 `.git/objects` 目录下，以内容的 SHA-1 值区分。可以使用以下命令获取当前 git 仓库所有的 object 信息：

```shell
$ git cat-file --batch-check --batch-all-objects
000b2be4f2369ae78f788a92ee3fc00bb3cd64c7 tree 38
000b50049d29b61c300e4ec2e5cdcce52685861e blob 49457
000c536877dfda433b574fb37c6dc50048461505 blob 58088
001fe807cffb8bdb3d9fcd8d98282e596345aee9 tree 183
002e8efc4f94115882caec99b7b36e6a8f42e616 blob 331
00344f3b943fa09dde4694487e818f19d84d63f1 blob 67539
00392bcd6cec7e034d9996e5e17e506b8b7a7644 blob 243
0040fffeb2037807b75c5b3e69572e6e0e93c309 blob 43519
0046ec26cf4e99119ec2759d0580b894c1a7f344 tree 258
004d2057d06042847ca109edd9ca12be7cc255cb tree 409
（以下省略）
```

!!! tip "git 的文档" {#git-documentation}

    可以使用诸如 `man git-xxx` 的方式查看 `git xxx` 命令的文档，例如上面的 `git cat-file` 对应的是 `man git-cat-file`。

其中，`blob` 对象代表单个文件的内容，`tree` 对象代表目录结构，`commit` 对象代表提交，`tag` 对象代表标签。可以使用 `git cat-file -p <SHA-1>` 查看对象的内容。例如对于本仓库 hash 为 `74b5f6330f76d1e464deeff4d29935bba8d48c55` 的提交：

!!! tip "Commit ID 就是 Commit Object 的 SHA-1 值" {#commit-id-sha1}

```shell
$ git cat-file -p 74b5f6330f76d1e464deeff4d29935bba8d48c55
tree 367ba031c357a771f2444048db71d109ec7e76d3
parent 87d45ab1963b039931f426a1402403996bba0300
author taoky <me@taoky.moe> 1736422437 +0800
committer taoky <me@taoky.moe> 1736422437 +0800

ops/storage: Take reciprocal for URE
```

可以看到，这个提交中除了 commit 内容以外，还包含了：

- 这个提交对应的目录信息（`tree`）
- 这个提交的父提交（`parent`）——这也是一个 commit 对象。
    - 第一个提交没有父提交。
    - Merge commit 有多个父提交，代表来自不同分支的合并。
- 提交的作者（`author`）与提交者（`committer`）

!!! tip "作者与提交者" {#author-committer}

    没错，commit 的作者和提交者可以是两个不同的人。一般来讲，作者是编写原始代码的人，提交者是实际执行 commit 操作的人。

    默认情况下，作者和提交者都会采用 `git config` 中的配置。使用 `git commit --author="Name <email>"` 可以手动指定作者，设置环境变量 `GIT_COMMITTER_NAME` 和 `GIT_COMMITTER_EMAIL` 可以手动指定提交者。

!!! tip "其他角色" {#other-roles}

    除了作者与提交者以外，完成工作的可能还有其他角色，例如合作者、审阅者等。Git 本身并没有提供这些角色的概念，但是可以通过 commit message 来记录这些信息。对合作者角色，最常见、收到广泛支持的方式是使用 `Co-Authored-By` 标记信息，例如下面这个示例 commit message：

    ```text
    modules: Add a new module

    This module provides a new feature that allows users to do something useful.

    Co-Authored-By: Alice <alice@example.com>
    Co-Authored-By: Bob <bob@example.com>
    ```

    在显示这个 commit 时，常见的 Git 平台（GitHub、GitLab 等）会自动识别 `Co-Authored-By` 并显示出来。

    诸如 Linux 内核等大型项目可能会使用类似的方式标记更多的信息，例如 `Reported-by`、`Tested-by`、`Reviewed-by` 等。

而 tree 对象的内容如下：

```shell
$ git cat-file -p 367ba031c357a771f2444048db71d109ec7e76d3
040000 tree 9ffaaee6a500ec6fe9a8becced39bfcadca6320a	.github
100644 blob 9331f5dd8db34e1cdc48fe663d662be8c976074c	.gitignore
100644 blob 6ddd90df33d0b98e704b71f33910ae91152bb005	.markdownlint.jsonc
100644 blob 7cdbe0b482f604a06a0988dad8877ae8d9257f7d	LICENSE
100644 blob ab9868d501db1eba893afcff8cb428d9a0cdf534	Makefile
100644 blob edc9f746d77a497fb08ba2dfac6bdf194b230c12	README.md
040000 tree e4de763b60a9a9a2ddd5cbf56591e3d187da7d0a	docs
040000 tree 4afa16d4c6461b534a002b432bdc5218e8826229	includes
100644 blob 982322412bf8c459de35408c255358ca64705e36	mkdocs.yml
100644 blob 81ed11cbdb707e57b178605d5aff73fdfa8b0dc4	requirements.txt
040000 tree a0a863b399b5255c497d35837c2371e3b7f0ed36	scripts
```

可以看到，tree 对象就是其对应目录的文件列表。

### Ref {#git-ref}

引用（Ref）是一个指向对象（commit）的指针，存储在 `.git/refs` 目录下。一般有以下几种引用：

- 本地分支（`refs/heads`）
- 远程分支（`refs/remotes`）
- Tag（`refs/tags`）

可以直接通过 `cat` 的方式查看引用对应的对象 SHA-1 值，例如查看本地 `master` 分支对应的 commit：

```shell
$ cat .git/refs/heads/master
d959e182468be92957bd175d189472de91f614c8
```

除此之外，有一些特殊的（间接的）引用，对应的文件位于 `.git/` 下：

- `HEAD`：指向当前所在（你正在操作的）分支的引用。
- `ORIG_HEAD`：指向上一次操作前的 HEAD。
- `FETCH_HEAD`：指向上一次 `git fetch` 操作的结果。
- `MERGE_HEAD`：指向正在合并的分支。

其中最重要的是 `HEAD`。例如，`git checkout some-branch` 就会将 `HEAD` 指向 `refs/heads/some-branch`；而 `git reset --hard HEAD~1` 就会将 `HEAD` 指向 `HEAD~1`（同时更新工作目录下面的文件）。

!!! tip "HEAD~n" {#head-tilde-n}

    `HEAD~n` 表示 `HEAD` 的第 n 个父提交（前 n 个提交）。

!!! question "比较差异" {#compare-differences}

    如果需要比较当前 commit 相比上一个 commit 修改了哪些东西，应该输入的命令是？

!!! tip "refspec" {#refspec}

    你可能会在 `.git/config` 或者其他人写的 `git fetch` 等命令中看到以 `:` 分割的类似下面的东西：

    ```text
    +refs/heads/*:refs/remotes/origin/*
    ```

    这被称为 "refspec"，基本格式为 `<source>:<destination>`，表示从 `<source>` 获取对象并存储到 `<destination>`。如果 `<source>` 以 `+` 开头，则表示强制覆盖。上面的例子表示将远程仓库中 `refs/heads` 下的所有分支获取到本地的 `refs/remotes/origin` 下，即 `git fetch` 的默认行为。

    `git push` 同样也可以接受 refspec，默认的 `push.default` 配置项的值为 `simple`，表示将当前分支推送到与其同名的远程分支，相当于 `refs/heads/<some-branch>:refs/heads/<some-branch>`（把 `<source>` 的对象推送到远程的 `<destination>` 上）。

    更多信息可阅读 [Git Book 的 10.5 节](https://git-scm.com/book/en/v2/Git-Internals-The-Refspec) 与 [git-fetch(1)][git-fetch.1]。

!!! tip "`git reflog`" {#git-reflog}

    Reflogs（Reference logs）记录了 git 操作中 ref 的更新历史，在需要从误操作恢复，或确认之前操作给 ref 带来的变化时非常有用。例子参考 [Hackergame 2023 的 "Git? Git!" 一题](https://github.com/USTC-Hackergame/hackergame2023-writeups/tree/master/official/Git%20Git!)。

### Remote {#git-remote}

绝大部分时候我们都有本地与远程仓库交互的需求，因此这里也介绍与 remote 相关的内容。

默认情况下，remote 的名字是 `origin`，可以通过 `git remote` 查看当前的 remote 信息：

```shell
$ git remote
origin
```

比较常用的相关命令：

- `git remote add <name> <url>`：添加一个新的 remote
- `git remote get-url <name>`：获取 remote 的 URL
- `git remote set-url <name> <url>`：设置 remote 的 URL

可以使用 `git fetch <remote>` 从远程仓库拉取最新的 commit——注意这个命令**只会更新远程分支相关对象以及 ref**。之后可以使用 `git merge` 将远程分支合并到本地分支（并更新本地分支的 ref）。因此，`git pull origin master` 等价于 `git fetch origin master && git merge origin/master`。

!!! question "让本地分支与远程一致" {#sync-local-remote}

    有的时候，我们的本地分支做了一些操作，与远程不一致，此时需要让本地分支与远程一致，那么怎么做呢？

    提示：如果希望让远程和本地一致，那么可以 `git push -f`，但是 `git pull -f` 是**不正确的**。你可能需要 `git fetch` 与 `git reset`。

### Staging Area {#git-staging}

在运行 `git status` 的时候，会看到类似如下的输出：

```shell
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   docs/dev/git.md

no changes added to commit (use "git add" and/or "git commit -a")
```

这里的 "Changes not staged for commit" 指的是工作目录下的修改还没有被添加到 staging area（暂存区，也叫 index 或 cached）中。常用的诸如 `git add`、`git rm --cached` 等命令就是用来在 staging area 中添加、删除文件的。

!!! tip "Reset" {#reset}

    `git reset` 有三种不同的模式，分别会重置工作目录、暂存区和当前分支的不同部分：

    |        模式         |       工作目录       |        暂存区        |      HEAD      |
    | :-----------------: | :------------------: | :------------------: | :------------: |
    |        Soft         | 保持原样 {: .green } | 保持原样 {: .green } | 重置 {: .red } |
    | Mixed<br>（默认） | 保持原样 {: .green } |    重置 {: .red }    | 重置 {: .red } |
    |        Hard         |    重置 {: .red }    |    重置 {: .red }    | 重置 {: .red } |

!!! note "See also" {#see-also}

    [Confusing git terminology](https://jvns.ca/blog/2023/11/01/confusing-git-terminology/)

## 本地配置 {#git-config-file}

!!! note "配置文件" {#configuration-file}

    Git 的配置文件一般存放于 `~/.gitconfig` 或 `~/.config/git/config` 中, 可以使用 `git config --global --edit` 快速打开配置文件, 你可以直接拷贝下面的内容。

    下文中会讲解部分配置的作用及注意事项。

!!! note "配置缩进" {#indentation-issue}

    `git config` 写入配置项时通常使用 Tab 缩进，下面的示例也采用相同格式。Git 在解析配置文件时并不强制要求使用缩进，也允许等号两边有灵活数量的空格。

### 常用别名 {#git-alias}

```ini
[alias]
	adog = log --all --decorate --oneline --graph
	aliases = !git config --get-regexp alias | sed -re 's/alias\\.(\\S*)\\s(.*)$/\\1 = \\2/g'
	ci = commit
	co = checkout
	st = status
	lg = log --graph --date=relative --pretty=tformat:'%Cred%h%Creset -%C(auto)%d%Creset %s %Cgreen(%an %ad)%Creset'
	oops = commit --amend --no-edit
	reword = commit --amend
	push-with-lease = push --force-with-lease
	uncommit = reset --soft HEAD~1
```

!!! tip "部分别名介绍" {#alias-introduction}

    `git commit --amend` 用来修改上一个 commit 的内容（包括 commit 消息）：你可以将新的修改 stage 后使用该命令修改上一个 commit。详情可阅读 [Amend](#git-commit-amend)。

    `git push --force-with-lease` 在 force push 之前先检查 remote 的状态，如果 remote 有本地不存在的新提交，该命令就会阻止此次 force push 操作。

### 常用配置 {#git-config}

```ini
[color]
	ui = auto
[color "branch"]
	upstream = green
	remote = red
[core]
	editor = nvim
	excludesFile = ~/.gitignore_global
[commit]
	template = ~/.gitmessage
[pull]
	ff = only
[push]
	default = upstream
	followTags = true
[tag]
	sort = version:refname
```

我们也将上述的完整 `.gitconfig` 放在 [这里](../../assets/gitconfig_sample). 使用如下命令可以快速将我们提供的模板放入你的配置文件中：

```bash
curl -sS https://201.ustclug.org/assets/gitconfig_sample >> ~/.gitconfig
```

## gitignore {#git-gitignore}

GitHub 在 [这里](https://github.com/github/gitignore) 提供了一些常见的 `.gitignore` 文件，对于较为复杂的项目，也可以使用 [gitignore.io](https://www.gitignore.io/) 生成。

!!! note "仅本地的 gitignore" {#local-gitignore}

    本地的 `.git/info/exclude` 起到与 `.gitignore` 相同的作用，但是不会被提交到版本库中，适用于以下的情况：

    - 项目不允许修改 `.gitignore`
    - 目录名称本身包含敏感信息
    - 不希望 `.gitignore` 参与到版本控制中

    详细的文档可以参考[这里](https://git-scm.com/docs/gitignore#_description)。

### Global gitignore {#git-global-gitignore}

对于一些常见的文件类型，可以在全局配置文件中指定：

```ini title="~/.gitconfig"
[core]
	excludesFile = ~/.gitignore_global
```

```text title="~/.gitignore_global"
*~
.DS_Store # for macOS
.idea
*.cache
.vscode
```

### 忽略已经被跟踪的文件 {#git-skip-worktree}

在一些情况下，我们可能需要忽略已经被加入 index 的文件所发生的本地修改，例如配置文件等。
这时可以使用 `git update-index --skip-worktree <file>` 来告诉 Git 忽略这个文件在工作目录中的**所有**修改，即 Git 在任何时候都不会尝试比较这个文件在工作目录中的状态与 index 中的状态。
特别地，`git reset --hard` 和 `git checkout HEAD -- <file>` 也不会重置这个文件在工作目录中的版本。
此时你可以使用 `git show` 来查看这个文件在 index 中的版本，并结合文件重定向来将其恢复到工作目录中。

如果需要取消 Git 对这个文件的无条件忽略，可以使用 `git update-index --no-skip-worktree <file>`。
文件的“忽略本地修改”状态可以通过 `git ls-files -v` 来查看，此类文件的状态字母为 S（被标记为 skip-worktree）。

!!! tip "Sparse checkout" {#sparse-checkout}

    截至 Git 2.52 仍然处在实验阶段的 sparse checkout 使用了相同的底层实现，即将 sparse checkout 目录以外的所有文件都标记为 skip-worktree，因此 sparse checkout 也会受到 skip-worktree 的影响。

!!! note "Assume unchanged" {#assume-unchanged}

    `git update-index --assume-unchanged <file>` 与 `--skip-worktree` 的作用类似，但它告诉 Git 假设这个文件在本地没有被修改，因此 Git 会在 index 发生更新的时候（例如上游发生修改或 `git reset --hard` 等操作）重置这个文件在工作目录中的版本，并同时重置 `assume-unchanged` 标志。
    因此，将文件标记为 `assume-unchanged` 的主要目的是为了提升性能，让 Git 跳过不必要的文件状态检查，而不是为了忽略本地修改。

    一种简单的理解方式是，`skip-worktree` 要求 Git 向你承诺不会修改工作目录中的版本，而 `assume-unchanged` 则是你向 Git 承诺相同的事情。

## Amend {#git-commit-amend}

有的时候，我们可能会在 commit 之后发现一些问题，例如 commit message 写错了，或者忘记添加某些修改了。这个时候可以使用 `git commit --amend` 来修改当前 HEAD 指向的 commit。
此时 Git 会使用当前 commit 的元信息进行一次新的 commit 操作，并且以当前的 staging area 的状态作为新的 commit 内容，允许你重写 commit message。
如果你需要保留原来的 commit message，可以添加 `--no-edit` 参数来跳过编辑。

默认情况下，Git 会使用当前 commit 的作者（author）信息和时间，以当前的提交者信息进行新的 commit 操作，如果需要修改作者信息，可以使用 `--author` 和 `--date` 参数来指定新的作者和作者时间，但提交者信息和时间只能通过环境变量 `GIT_COMMITTER_NAME`、`GIT_COMMITTER_EMAIL` 和 `GIT_COMMITTER_DATE` 来修改。

!!! example "No-op `git commit --amend`" {#no-op-git-commit-amend}

    在 index 没有发生改变的情况下，以下命令将会创建一个新的 commit，且 SHA-1 值与原来的 commit 相同：

    ```shell
    GIT_COMMITTER_DATE="$(git log -1 --pretty=tformat:%cD)" \
    GIT_COMMITTER_NAME="$(git log -1 --pretty=tformat:%cn)" \
    GIT_COMMITTER_EMAIL="$(git log -1 --pretty=tformat:%ce)" \
    git commit --amend --no-edit
    ```

## Git Hook {#git-hooks}

对于一些重复性的工作（例如格式化代码、检查代码风格等），可以使用 [Git Hook][git-hook.1] 来自动化。

一个较为成熟的框架是 [pre-commit](https://pre-commit.com/)，它支持多种语言和工具，例如 `black`、`flake8`、`eslint` 等，[pre-commit/pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) 提供了一些常用的 hook。

!!! example "在 commit 时检查 JSON 是否恰当格式化" {#pre-commit-json-format}

    pre-commit-hooks 的 [`pretty-format-json`](https://github.com/pre-commit/pre-commit-hooks#pretty-format-json) 提供了相关的功能，在需要的仓库中首先安装 pre-commit 的 hook（所有能写入仓库的用户都需要安装，否则无法确保提交的 commit 符合要求）：

    ```console
    $ pre-commit install
    pre-commit installed at .git/hooks/pre-commit
    ```

    之后新建 `.pre-commit-config.yaml` 文件，内容如下：

    ```yaml title=".pre-commit-config.yaml"
    repos:
    - repo: https://github.com/pre-commit/pre-commit-hooks
      rev: v6.0.0  # 版本号视实际情况修改
      hooks:
      - id: pretty-format-json
        args: [--autofix, --no-sort-keys, --no-ensure-ascii]
    ```

    之后的每次 commit 前，pre-commit 都会检查并修复 commit 中变化的 JSON 文件的格式。如果需要应用到所有已有的文件上面，那么可以执行：

    ```sh
    pre-commit run --all-files
    ```

    如果需要让 GitHub Actions 自动在运行 CI 时，修复存在的问题并 commit，可以参考 [GitHub 中相关的例子](./github.md#github-actions-autofix)。

!!! note "如果只需要在 commit 前/后运行一段脚本" {#run-script-on-commit}

    可以按照如下方法进行配置，以在 commit 后运行脚本为例子：

    ```bash
    # 如果需要在 commit 之前运行脚本，那么对应的文件则是 .git/hooks/pre-commit
    touch .git/hooks/post-commit
    chmod +x .git/hooks/post-commit
    ```

    ```shell title=".git/hooks/post-commit"
    #!/bin/bash

    # 在这里写入你的脚本
    for file in $(git diff --cached --name-only --diff-filter=ACM | grep '\.py$'); do
        black $file
    done
    ```

## 部分 clone {#partial-clone}

Git 支持三种部分 clone 的方式：

- blobless，不 clone HEAD 未涉及的 blob：`git clone --filter=blob:none <url>`
- treeless，不 clone HEAD 未涉及的 blob 和 tree：`git clone --filter=tree:0 <url>`
- shallow，不 clone HEAD 未涉及的 blob、tree 和 commit（**不推荐**）：`git clone --depth=1 --single-branch <url>`

在网络上常见的部分 clone 方式为 `--depth=1`，但是请注意：**`--depth=1` 在后续更新时，会给服务器和网络带宽带来非常大的负担，因此建议仅在用完即删的场景下使用**。因为 shallow clone 没有存储历史信息，在某些情况下，服务器需要索引全部历史信息，并且这一过程难以优化。一个知名的例子是：[由于 shallow clone 给服务器带来的压力过大，GitHub 勒令要求 Homebrew 不允许 shallow clone](https://github.com/Homebrew/brew/pull/9383)。

有关更多内容，可阅读 [Get up to speed with partial clone and shallow clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/)。

!!! tip "将部分 clone 的仓库恢复为完整 clone" {#restore-full-clone}

    对使用 `--filter` 参数进行的部分 clone，git 会设置 `remote.origin.partialclonefilter`：

    ```console
    $ git config remote.origin.partialclonefilter
    tree:0
    ```

    这一项设置会在从远程获取内容时生效，因此需要先 unset，再使用 `--refetch` 参数强制重新获取所有内容（忽略协商环节）：

    ```shell
    git config --unset remote.origin.partialclonefilter
    git fetch --refetch
    ```

    而如果是 shallow clone 的仓库，则需要使用 `git fetch --unshallow` 来恢复。

## Git Submodule {#git-submodule}

Submodule 可以用来添加外部项目，例如向一个 C++ 项目中添加 Eigen：

```bash
git submodule add https://gitlab.com/libeigen/eigen.git src/eigen
```

如果已经 clone 到了子目录 `src/eigen` 下，可以通过如下方法添加：

```bash
git rm --cached -f src/eigen # if you've already added it to the index
git submodule add <url_of_eigen> src/eigen
```

初始化、更新 submodule 等操作则使用 `git submodule update` 命令：

```bash
git submodule update --init --recursive # clone 后初始化并拉取 submodule
git submodule update --remote --recursive # 更新 submodule 到远程最新版本
```

## Stash {#git-stash}

有的时候，我们在工作目录中进行了一些修改，还没有 commit（例如还没有完全完成），但是需要切换到其他分支进行一些操作。这时可以使用 `git stash` 将当前的修改放在 stash 中，操作完成后，可以使用 `git stash pop` 将修改恢复到工作目录中。

## 交互式 stage {#git-add-patch}

你是否有时一时兴起，写了或者改了很多很多代码，但是又不想把所有修改一股脑塞进一个 commit 里面？虽然 `git add` 可以选择文件，每次只 commit 指定的文件，但很多时候在一个文件里面会有多个修改，怎么把这些修改「拆开来」呢？

此时可以使用 `git add -p` 来选择指定的修改，该命令会将文件中的修改分成多个块（hunk），并询问你是否将该块添加到 staging area 中，如以下所示：

```diff
diff --git a/docs/dev/git.md b/docs/dev/git.md
index 80c4501..4085b25 100644
--- a/docs/dev/git.md
+++ b/docs/dev/git.md
@@ -114,6 +114,10 @@ d959e182468be92957bd175d189472de91f614c8

     `HEAD~n` 表示 `HEAD` 的第 n 个父提交（前 n 个提交）。

+!!! question "比较差异"
+
+    如果需要比较当前 commit 相比上一个 commit 修改了哪些东西，应该输入的命令是？
+
 #### Remote {#git-remote}

 绝大部分时候我们都有本地与远程仓库交互的需求，因此这里也介绍与 remote 相关的内容。
(1/4) Stage this hunk [y,n,q,a,d,j,J,g,/,e,p,?]?
```

如果有多个修改在一个 hunk 中，可以输入 `s` 将该 hunk 拆分成多个 hunk。如果这样都无法拆分，也可以输入 `e` 手动选择需要 stage 的内容。

## Rebase 与 Merge {#git-rebase-merge}

一般来说，我们希望保持项目有线性的提交历史（即不包含有多个 parent 的 merge commit），这样可以更容易地追溯问题，因此推荐使用 `rebase` 来合并分支。

```bash
git checkout -b feature
git commit -a --allow-empty -m "feat: aaaaaa"
git checkout master
git commit -a --allow-empty -m "feat: bbbbbb"
git checkout feature
# 以下的 rebase 操作以 master 为 base，重放一遍当前分支（feature）多出的 commit
# 因此完成之后 feature 和 master 之间不会再有分叉
git rebase master
```

如果你或者你的团队对线性历史有需求，通过如下设置，可以使得 `rebase` 成为 `git pull` 时候的默认行为。这样可以防止与其他人在同一分支合作时，出现大量的 merge commit：

```ini
[pull]
	rebase = true
```

或者也可以限制 `git pull` 只能进行 fast-forward，在出现分叉时用户可以手动 `git pull --rebase`，或者使用其他解决的方式：

```ini
[pull]
	ff = only
```

!!! question "更新一个有修改的本地仓库" {#update-local-repo-with-changes}

    以下是一个现实的例子：某个代码 git 仓库（存储在 GitHub 上）的 `master` 分支部署在一台服务器上，并且在该服务器上不仅做了一些额外的 commit 用来记录一些服务器相关的配置，还有一些没有被 stage 的文件。现在该代码仓库在 GitHub 上的 `master` 分支有一些新的更新 commit（例如更新了依赖，修复了 bug 等），那么如何将这些 commit 部署在该服务器上呢？

    提示：你可能会需要 `git fetch`、`git stash` 与 `git rebase`。

!!! tip "交互式 rebase" {#interactive-rebase}

    `git rebase` 另一个重要的功能是修改 commit 历史记录。使用 `git rebase -i HEAD~n` 来修改历史以来的 n 个 commit。在输入命令后，git 会打开编辑器，将 commit 从旧到新排序，显示类似如下的内容：

    ```txt
    pick b9c96cc Install XDG Desktop Portal
    pick d20fcf1 Set 2048m mem when running qemu
    pick 74fd856 Add gnome-software; clean comments

    # Rebase ebb0dcf..74fd856 onto ebb0dcf (3 commands)
    #
    # Commands:
    # p, pick <commit> = use commit
    # r, reword <commit> = use commit, but edit the commit message
    # e, edit <commit> = use commit, but stop for amending
    # s, squash <commit> = use commit, but meld into previous commit
    # f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
    #                    commit's log message, unless -C is used, in which case
    #                    keep only this commit's message; -c is same as -C but
    #                    opens the editor
    # x, exec <command> = run command (the rest of the line) using shell
    # b, break = stop here (continue rebase later with 'git rebase --continue')
    # d, drop <commit> = remove commit
    # l, label <label> = label current HEAD with a name
    # t, reset <label> = reset HEAD to a label
    # m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
    #         create a merge commit using the original merge commit's
    #         message (or the oneline, if no original merge commit was
    #         specified); use -c <commit> to reword the commit message
    # u, update-ref <ref> = track a placeholder for the <ref> to be updated
    #                       to this position in the new commits. The <ref> is
    #                       updated at the end of the rebase
    #
    # These lines can be re-ordered; they are executed from top to bottom.
    #
    # If you remove a line here THAT COMMIT WILL BE LOST.
    #
    # However, if you remove everything, the rebase will be aborted.
    #
    ```

    比如说，你想合并最近 3 个 commit 到 1 个，那么在编辑器中将上面的内容修改为如下，保存并退出即可：

    ```text
    pick b9c96cc Install XDG Desktop Portal
    squash d20fcf1 Set 2048m mem when running qemu
    squash 74fd856 Add gnome-software; clean comments
    ```

    交互式 rebase 的其他用法请参考相关文档。

!!! tip "解决冲突" {#resolve-conflicts}

    在合并其他人的分支时，如果你和其他人的分支用不同的方式修改了相同的部分，那么就会出现冲突。当出现 git 无法处理的冲突时，合并会停在出现冲突的 commit 上，并且提示你解决冲突。出现冲突的文件类似如下：

    ```text
    <<<<<<< HEAD
    This is your own changes.
    ========
    This is the changes from the other branch.
    >>>>>>> other-branch
    ```

    可以看到，这里同时给出了双方的修改，解决冲突需要：
    
    - 手动修改文件到预期的内容（记得把 `<<<<<<<`、`=======` 和 `>>>>>>>` 删除掉！）
    - 然后 `git add` 该文件
    - 最后根据是 merge 还是 rebase 操作，使用 `git merge --continue` 或 `git rebase --continue` 继续合并（可以使用 `git status` 查看当前的状态）
    - 如果不想解决了，可以使用 `git merge --abort` 或 `git rebase --abort` 取消合并操作

    可以使用 pre-commit 的 [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks?tab=readme-ov-file#check-merge-conflict) 来避免不小心把未解决的冲突 commit 到仓库里。

!!! tip "`git commit --fixup`" {#git-commit--fixup}

    git 提供了 fixup 功能，可以直接向指定的 commit 添加修改，并且在 rebase 时自动合并。一个常见的场景是：在编写 PR 时需要保证每个 commit 有意义、功能完整，同时需要向 PR 里之前的 commit 添加修复，此时使用 fixup 功能会很方便。方法如下：

    ```bash
    # 先 stage 修改，然后：
    git commit --fixup <commit>
    ```

    此时会生成一个以 `fixup! <original commit message>` 命名的 commit。之后可以使用如下命令进行 rebase：

    ```bash
    # 需要包含 fixup 的目标 commit
    git rebase -i --autosquash <base>
    ```

!!! tip "`git history`" {#git-history}

    Git 2.54（2026/4/20 发布）添加了两个新命令，旨在简化修改历史 commit 的操作：

    - `git history reword <commit>` 允许重写指定 commit 的 message。
    - `git history split <commit>` 允许将指定的 commit 分成两个。

    可参考 [GitHub](https://github.blog/open-source/git/highlights-from-git-2-54/) 与 [GitLab](https://about.gitlab.com/blog/whats-new-in-git-2-54-0/) 对 Git 2.54 的介绍了解详情。

    Git 2.55（2026/6/29 发布）添加了：

    - `git history fixup <commit>` 允许将当前的修改添加到指定的 commit 里。

    可参考 [GitHub](https://github.blog/open-source/git/highlights-from-git-2-55/) 与 [GitLab](https://about.gitlab.com/blog/whats-new-in-git-2-55-0/) 对 Git 2.55 的介绍了解详情。

## Bisect {#git-bisect}

在调试问题时，有时会出现这样的情况：某个 bug 在旧版本没有出现，但是在新版本出现了，或者某个问题在旧版本存在，新版本不存在，同时需要搞清楚具体是哪一个 commit 导致/修复了对应的问题。一个一个 commit 编译测试显然工作量实在太大，此时 `git bisect` 就可以起到很大的帮助。在使用 bisect 时，需要提供一个 "good"（旧版本）commit 和一个 "bad"（新版本）commit：

```console
git bisect start
git bisect good <old-commit>
git bisect bad <new-commit>
```

之后 `git bisect` 就会帮助你做二分搜索，跳转到两者中间的 commit 以供测试，之后提供 `git bisect good` 或者 `git bisect bad` 引导 git 搜索，最终找到对应的 commit。

!!! question "good or bad?" {#good-or-bad}

    有时候我们会需要确认哪个 commit **修复**（而不是导致）了问题，但是 `git bisect` 默认 good 需要早于 bad，直接 `git bisect start` 的话很容易误操作。请阅读 [git-bisect(1)][git-bisect.1] 了解应该如何处理此类情况。

## Worktree {#git-worktree}

有时候我们会需要同时在多个分支上进行开发。你可能会这么做：

- 再 `git clone` 一份仓库
- 或者每次切换的时候都要 `git stash`，切换回来之后再 `git stash pop`

可以注意到，这两种方式其实都不是很方便。Git 的 worktree 功能可以帮助解决这个需求：将不同的分支 checkout 到不同的目录下，但是这些目录仍然共享同一个 `.git` 目录，在节约磁盘空间的同时，避免了频繁切换分支的麻烦，特别是在需要并行在多个分支上做处理时非常有用（甚至包括 [Claude Code 的文档](https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees) 也提到了 worktree 的使用方法）。

在默认情况下，只有一个 worktree，即当前的仓库目录：

```console
$ git worktree list
/home/username/Projects/Linux201-docs  abf5b5c8 [master]
```

可以用 `git worktree add` 添加新的 worktree：

```bash
# 新建 dev1 分支，并将其 checkout 到 /tmp/201-dev1 目录下
git worktree add /tmp/201-dev1 -b dev1

git branch --copy dev2
# 将已有的 dev2 分支 checkout 到 /tmp/201-dev2 目录下
git worktree add /tmp/201-dev2 dev2
```

!!! note "新的 worktree 目录结构" {#new-worktree-directory-structure}

    在新的 worktree 目录下，并不会有完整的 `.git` 目录，而是一个 `.git` 文件，内容类似如下：

    ```text
    gitdir: /home/username/Projects/Linux201-docs/.git/worktrees/201-dev1
    ```

可以使用 `git worktree remove <path>` 来删除指定的 worktree。如果没有用这个指令，而是直接把目录删掉了，那么 `git worktree list` 结果类似如下：

```console
> git worktree list
/home/username/Projects/Linux201-docs  abf5b5c8 [master]
/tmp/201-dev1                          abf5b5c8 [dev1] prunable
```

需要使用 `git worktree prune` 来清理这些已经不存在的 worktree。

!!! warning "worktree 与 submodule 的兼容性" {#worktree-and-submodule-compatibility}

    目前 worktree 对 submodule 的支持还不完善，这一点在 [git-worktree(1)][git-worktree.1] 中也有提到：

    > ... and the support for submodules is incomplete.

    <https://stackoverflow.com/questions/31871888/what-goes-wrong-when-using-git-worktree-with-git-submodules> 中整理了不同 Git 版本的 worktree 对 submodule 支持的行为差异。

## Commit Message Convention {#git-commit-message}

对于多人协作的项目，良好的 commit message 是非常重要的。胡乱使用诸如 `update`、`fix`、`change` 等无意义的 Commit Message，会使得项目的历史记录变得难以理解，也会给后续的维护带来困难。

!!! note "Conventional Commits" {#conventional-commits}

    一种常见的 Commit Message 格式是 [Conventional Commits](https://www.conventionalcommits.org/)，它的格式是：

    ```txt
    <type>[optional scope]: <description>

    [optional body]

    [optional footer(s)]
    ```

    其中：

    - `type` 是 commit 的类型，可以是 `feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore` 等。
    - `scope` 是 commit 的作用域
    - `description` 是 commit 的简要描述
    - `body` 是 commit 的详细描述，通常会引用 issue、解释修改的原因等
    - `footer` 通常用于引用 issue、关闭 issue 等，例如 `Closes #123`，也可以用于指定 breaking change 等

    值得注意的是，以上规范仅仅只是推荐，实际使用时可以根据项目的实际情况进行调整，例如本文档所存放的[仓库](https://github.com/ustclug/Linux201-docs)是一个文档类的项目，一般情况下可以直接省略掉 `type`, 可用文档相对目录来替代，例如修改本文的 Commit Message 一般就写成 `dev/git: fix typo`。这种没有 `type`，把修改范围放在最前面的 commit message 也被称为 [Scoped Commits](https://scopedcommits.com/)，写起来可能比 Conventional Commits 简单一些，因为有些情况下，你可能不太确定应该选用什么 commit 类型。

!!! note "Commit Message 模板" {#commit-message-template}

    即便不严格遵循上述规范，设置一个 commit message 模板也是非常有用的，例如，可以将 [这里的例子](https://gist.github.com/lisawolderiksen/a7b99d94c92c6671181611be1641c733#template-file) 添加到 `~/.gitmessage`：

    ```ini
    # ~/.gitconfig
    [commit]
		template = ~/.gitmessage
    ```

    添加后不要忘记在首行添加空行，这样 `git commit` 时无需新建一行。
