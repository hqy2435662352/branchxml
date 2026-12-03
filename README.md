# <img src="prototypes/gtk/icons/hicolor/512x512/apps/io.github.hqy2435662352.BranchXML.png" width="42" height="42" alt=""> BranchXML

BranchXML is an XML reader and editor for Linux. Expand a branch to see its children, jump from a selected node to its XML source, and edit values in the right-hand column. Changing one attribute preserves the surrounding indentation, quotes, and line endings.

**[Download v0.2.0 (.deb)](https://github.com/hqy2435662352/branchxml/releases/download/v0.2.0/branchxml_0.2.0_all.deb)** · [User guide](docs/guide.md) · [简体中文](README.zh-CN.md)

**Product tour** · 50 seconds · Chinese interface and on-screen text

https://github.com/user-attachments/assets/5f6689ae-e25c-4cfc-8e25-cfa9743ebed1

Follow a screenshot in GNOME Loupe’s app metadata. Expand and collapse subtrees, jump to the image’s XML source, and add a `caption` element. Then delete the screenshot branch from the context menu and press **Ctrl+Z** to restore both the image and its caption.

[Try a one-value edit with the bundled sample](docs/guide.md#try-a-one-value-edit)

## Working with XML

- Press **Tab** to commit a value and edit the next one. **Esc** cancels the current field. **Ctrl+Z** walks back through committed edits, one at a time.
- Search names and values inside collapsed branches, or go straight to a node with XPath, such as `//step[@minutes='5']`.
- Duplicate a whole subtree from the context menu, or drag it to a new parent with its children and attributes intact.
- Press **Ctrl+J** to jump between a node and its read-only, syntax-highlighted XML source. Attach a local XSD 1.0 schema to see validation errors as you edit.

## Install on Ubuntu

Download the `.deb` above and run this in your downloads folder.

```sh
sudo apt install ./branchxml_0.2.0_all.deb
```

Open **BranchXML** from the applications menu, or run `branchxml settings.xml` to open a file.

The package is architecture-independent. Ubuntu provides the native GTK libraries for **amd64** and **arm64**. [Published package checks on Ubuntu ARM64](https://github.com/hqy2435662352/branchxml/actions/workflows/release-arm64.yml)

[Run from source and Ubuntu dependencies](docs/guide.md#run-from-source) · [Releases and checksums](https://github.com/hqy2435662352/branchxml/releases/latest) · [MIT license](LICENSE)
