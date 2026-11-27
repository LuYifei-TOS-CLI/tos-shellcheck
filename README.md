# ShellCheck for TerraMaster TOS

使用 `shellcheck` 检查 Shell 脚本中的引用、变量扩展和兼容性问题。上游开发者为 Vidar Holen and the ShellCheck contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-shellcheck/releases)

检查本地备份脚本。诊断输出包含具体行号和规则编号。

```sh
shellcheck --format gcc ./backup.sh
```

## 隐私与来源

命令解析当前用户可读取的脚本并在终端显示诊断。启用 `--external-sources` 时，也会读取脚本引用的其他文件。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [对应上游源代码](https://github.com/koalaman/shellcheck/archive/refs/tags/v0.11.0.tar.gz) [上游项目](https://github.com/koalaman/shellcheck) · [对应上游源码](https://github.com/koalaman/shellcheck/tree/v0.11.0)
