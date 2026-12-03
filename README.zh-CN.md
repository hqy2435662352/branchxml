# <img src="prototypes/gtk/icons/hicolor/512x512/apps/io.github.hqy2435662352.BranchXML.png" width="42" height="42" alt=""> BranchXML

BranchXML 是 Linux 上的 XML 阅读器和编辑器。左边的树可以逐层展开，右边可以直接改值。选中一个节点，就能跳到它在 XML 源码中的位置。修改单个属性时，文件原有的缩进、引号和换行都会保留。

**[下载 v0.2.0 安装包（.deb）](https://github.com/hqy2435662352/branchxml/releases/download/v0.2.0/branchxml_0.2.0_all.deb)** · [使用指南](docs/guide.zh-CN.md) · [English](README.md)

**50 秒产品演示**

https://github.com/user-attachments/assets/5f6689ae-e25c-4cfc-8e25-cfa9743ebed1

在 GNOME Loupe 的应用元数据里展开、收起整棵子树，找到一张截图对应的 XML 源码，再给它新增 `caption` 说明。最后从右键菜单删除截图分支，按 **Ctrl+Z** 恢复图片和说明。

[用随附的示例文件试着改一个值](docs/guide.zh-CN.md#试一次只改一个值)

## 用它读写 XML

- 按 **Tab** 提交当前值，接着改下一项。**Esc** 取消正在输入的内容，**Ctrl+Z** 把已经提交的修改逐项撤回来。
- 按名称或值查找节点，收起的分支也能搜到。知道路径时，可以直接用 XPath 定位，例如 `//step[@minutes='5']`。
- 右键可以复制整棵子树。把节点拖到另一个父节点上，它的属性和子节点会一起移动。
- 按 **Ctrl+J** 可以在树和只读的 XML 源码之间跳转，直接看到节点对应的那段代码。加载本地 XSD 1.0 文件后，每次改值都会重新校验。

## 在 Ubuntu 上安装

下载上方的 `.deb`，在下载目录运行

```sh
sudo apt install ./branchxml_0.2.0_all.deb
```

在应用菜单中打开 **BranchXML**，也可以用 `branchxml settings.xml` 直接打开文件。

这个安装包可用于 **amd64** 和 **arm64**，对应架构的 GTK 库由 Ubuntu 提供。[查看已发布安装包的 Ubuntu ARM64 验证记录](https://github.com/hqy2435662352/branchxml/actions/workflows/release-arm64.yml)

[从源码运行及 Ubuntu 依赖](docs/guide.zh-CN.md#从源码运行) · [发布版本和校验文件](https://github.com/hqy2435662352/branchxml/releases/latest) · [MIT 许可证](LICENSE)
