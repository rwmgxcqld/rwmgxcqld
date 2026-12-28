# 实验一任务二：“开源就在我身边”调查

观察日期：2026-12-28。以下三项都来自我这台电脑上实际安装并正在使用的软件。

| 软件 | 我看到的实例 | 许可证与核查依据 | 我原来没注意到的边界 |
| --- | --- | --- | --- |
| Git | 本机 `D:\Git\cmd\git.exe`，运行 `git --version` 得到 `git version 2.55.0.windows.5`；我平时用它做本地版本管理。 | 本机 `D:\Git\LICENSE.txt` 说明 Git 适用 GPL v2；Git 官方仓库的 `COPYING` 也是 GPL-2.0。 | 我能自由使用和修改，但如果分发修改后的版本，要按 GPL 的条件提供相应源代码并保留许可信息。 |
| Python | 本机运行 `python --version` 得到 `Python 3.12.14`，课程作业和后来的实验都用它跑脚本。 | 安装目录的 `LICENSE.txt` 写明 PSF License Version 2；官方文档 <https://docs.python.org/3/license.html> 也说明 Python 软件和文档采用 PSF License Version 2。 | 可以免费使用、修改和分发；分发衍生版本时要保留 PSF 的版权与许可声明，并简要说明改动。Python 里还包含一些采用其他许可证的组件。 |
| Node.js | 本机 `D:\nodejs\node.exe`，运行 `node --version` 得到 `v22.20.0`；它是我检查本地工具和脚本时用的 JavaScript 运行环境。 | 安装目录的 `LICENSE` 开头写明 Node.js 使用 MIT License，同一文件后面还列出了打包依赖的许可证；官方仓库为 <https://github.com/nodejs/node>。 | MIT 允许使用、修改、分发和商用，但要保留版权及许可声明；而且一个软件里可能同时含有多种许可证，不能只看最外层那一行。 |

核查方法：一部分直接读取本机随安装包附带的许可证文件，一部分对照项目官方仓库和官方文档。没有把“免费”或“代码公开”当作采用某个许可证的证据。

我最直接的发现是：开源软件离我比想象中近。Git、Python、Node.js 不是展柜里的案例，而是我每天打开电脑就会调用的工具。另一件让我意外的事是，Node.js 的 `LICENSE` 不是只有一段话，后面附着许多第三方组件的许可声明；开源项目并不是“没有主人”，而是在尊重权利的前提下，把使用、修改和分发的条件写清楚。
