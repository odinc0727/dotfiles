# 常用 OS 配置

将该仓库克隆到任意目录（例如 `~/dotfiles`）：

```bash
git clone --recurse-submodules git@github.com:Gopher0727/dotfiles.git
```

或者，可以

```bash
git config --global alias.clone-sub 'clone --recurse-submodules'

git clone-sub git@github.com:Gopher0727/dotfiles.git
```

执行 [install.sh](./install.sh)，按需选择配置项：

```bash
./install.sh zsh tmux     # 只配置 zsh 和 tmux（默认硬链接）
./install.sh all          # 全部
./install.sh -s all       # 全部用软链接
./install.sh -u zsh tmux  # 卸载 zsh 和 tmux，并恢复 *.bak
```

软件包列表见 [checklist.sh](./checklist.sh)。

## Yazi

依赖安装与更新：

```bash
ya pkg install     # 按 package.toml 的 rev 装
ya pkg upgrade     # 升级
```

## Git

```bash
# 当上次提交还没有推送/合入，amend 会在上次提交基础上更新
# 否则，远端有了提交，本地生成新的提交，会和远程分叉
git commit --amend

git ls-files --eol
git add --renormalize . # 强制重新规范化

git config --global core.excludesFile ~/.gitignore_global # 全局忽略
```

