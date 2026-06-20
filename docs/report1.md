# 实验一：工欲善其事——开发环境搭建与版本控制入门

## 文档版本历史

| 版本 | 日期       | 修改人 | 修改内容                             |
| :--- | :--------- | :----- | :----------------------------------- |
| V1.0 | 2026-06-20 | 羊文河 | 初始版本创建                         |
| V1.1 | 2026-06-20 | 羊文河 | 增加 GitHub 仓库创建与本地克隆内容   |
| V1.2 | 2026-06-20 | 羊文河 | 增加 VSCode 配置、Git 提交与推送内容 |

## 实验信息

* 实验学时：2学时
* 实验地点：4403
* 合作者：无

## 实验目的

* [x] 掌握 VSCode 的安装及必要插件配置。
* [x] 掌握 Git 的基本操作，包括 clone、add、commit、push、pull。
* [x] 熟悉 Markdown 语法，能够编写结构化的文档。

## 实验环境

* 操作系统：Windows
* 开发工具：Visual Studio Code
* 版本控制工具：Git
* 远程仓库平台：GitHub
* GitHub 用户名：yangwenhe
* GitHub 邮箱：[2414797219@qq.com](mailto:2414797219@qq.com)
* 远程仓库地址：https://github.com/yangwenhe/se-experiment-lab.git
* VSCode 插件列表：

  * Chinese (Simplified) Language Pack for Visual Studio Code
  * Markdown All in One
  * Draw.io Integration
  * GitLens

## 实验内容与步骤

### 一、创建 GitHub 远程仓库

首先登录 GitHub 平台，进入创建新仓库页面。仓库名称填写为 `se-experiment-lab`，仓库描述填写为“软件工程课程实验作业”，仓库可见性选择 `Public`，用于保存本次软件工程课程实验相关内容。

![图1 GitHub创建仓库页面](../images/shiyan1/1.png)

创建完成后，GitHub 自动进入仓库主页，页面中可以看到仓库名称、README.md 文件以及初始提交记录，说明远程仓库已经成功创建。

![图2 GitHub仓库初始页面](../images/shiyan1/2.png)

### 二、克隆远程仓库到本地

打开 Windows PowerShell，在用户目录下执行 `git clone` 命令，将 GitHub 上的远程仓库克隆到本地。

```bash
git clone https://github.com/yangwenhe/se-experiment-lab.git
```

克隆完成后，进入项目目录：

```bash
cd se-experiment-lab
```

再使用 `dir` 命令查看仓库初始内容，可以看到仓库中已有 `README.md` 文件。

![图3 PowerShell克隆仓库并查看初始目录](../images/shiyan1/3.png)

### 三、配置 Git 用户信息

进入本地仓库目录后，配置 Git 用户名和邮箱。用户名设置为 `yangwenhe`，邮箱设置为 `2414797219@qq.com`。

```bash
git config --global user.name "yangwenhe"
git config --global user.email "2414797219@qq.com"
```

使用以下命令查看配置结果：

```bash
git config --global --list
```

终端中显示 `user.name=yangwenhe` 和 `user.email=2414797219@qq.com`，说明 Git 用户信息配置成功。

![图4 Git用户信息配置](../images/shiyan1/4.png)

### 四、创建项目目录结构

根据实验要求，在仓库根目录中创建 `src`、`docs`、`tests` 三个基础目录，并额外创建 `images/shiyan1` 目录，用于保存本次实验截图。

```powershell
mkdir src, docs, tests
mkdir images
mkdir images\shiyan1
```

其中各目录作用如下：

| 文件或目录     | 作用                             |
| :------------- | :------------------------------- |
| src            | 存放后续实验中的源代码文件       |
| docs           | 存放实验报告和说明文档           |
| tests          | 存放测试脚本、测试数据和测试用例 |
| images         | 存放实验截图                     |
| images/shiyan1 | 专门存放实验一截图               |
| README.md      | 项目说明文件                     |

![图5 创建src、docs、tests、images、images/shiyan1目录](../images/shiyan1/5.png)

使用 `dir` 命令查看当前项目目录，可以看到 `docs`、`images`、`src`、`tests` 和 `README.md`，说明目录结构创建完成。

![图6 查看项目目录结构](../images/shiyan1/6.png)

### 五、使用 VSCode 打开项目

在仓库根目录下执行：

```powershell
code .
```

该命令用于使用 VSCode 打开当前项目目录，方便后续编辑 README.md、report1.md 和管理图片文件。

![图7 使用code命令打开项目](../images/shiyan1/7.png)

### 六、VSCode 插件配置

进入 VSCode 后，打开左侧扩展页面，可以看到已安装的常用插件，包括 GitLens、Chinese Language Pack、Draw.io Integration 和 Markdown All in One。

其中，Markdown All in One 插件可以增强 Markdown 文档编辑能力，便于编写实验报告和 README.md 文件。

![图8 VSCode插件列表及Markdown All in One插件](../images/shiyan1/8.png)

Draw.io Integration 插件可以在 VSCode 中编辑流程图、结构图等图形文件，适合后续软件工程建模实验使用。

![图9 Draw.io Integration插件界面](../images/shiyan1/9.png)

GitLens 插件可以增强 Git 功能，帮助查看文件修改记录、提交记录和版本变化。

![图10 GitLens插件界面](../images/shiyan1/10.png)

### 七、配置 VSCode 基本设置

打开 VSCode 设置页面，对编辑器进行基础配置。本次实验中主要设置字体大小和保存格式化相关选项。

主要配置如下：

```json
"editor.fontSize": 18
"editor.formatOnSave": true
"files.autoSave": "off"
```

其中，字体大小设置为 18，方便查看代码和文档；保存时自动格式化用于保持文档格式整齐。

![图11 VSCode设置字体大小和保存格式化](../images/shiyan1/11.png)

### 八、编写 README.md 文件

在 VSCode 中打开仓库根目录下的 `README.md` 文件，对项目说明文档进行编辑。README.md 是 GitHub 仓库主页默认展示的说明文档，主要用于介绍项目用途、项目目标、目录结构和实验环境。

本次 README.md 主要包括：

* 项目简介
* 项目目标
* 目录结构
* 实验环境
* 常用 Git 命令
* 版本历史
* 实验收获
* 参考资料

![图12 VSCode编辑README.md](../images/shiyan1/12.png)

### 九、Git 提交与推送

完成 README.md 和 report1.md 的编辑后，使用 Git 命令提交修改。

首先查看当前状态：

```bash
git status
```

将修改内容加入暂存区：

```bash
git add .
```

提交到本地仓库：

```bash
git commit -m "Complete experiment 1 report"
```

随后推送到 GitHub 远程仓库：

```bash
git push origin main
```

第一次推送时出现权限错误，终端提示：

```text
Permission to yangwenhe/se-experiment-lab.git denied to helloxiaoqian.
error: 403
```

该问题是因为本地 Git 仍然使用旧 GitHub 账号 `helloxiaoqian` 的登录凭据，而当前仓库属于 `yangwenhe` 账号。

![图13 Git push首次权限错误](../images/shiyan1/13.png)

解决方法是重新进行 GitHub 登录授权，切换到 `yangwenhe` 账号后再次执行推送命令。重新授权完成后，终端显示：

```text
main -> main
```

说明本地提交已经成功推送到远程仓库。

![图14 GitHub重新登录授权并push成功](../images/shiyan1/14.png)

### 十、检查提交状态与远程仓库

推送完成后，执行：

```bash
git status
```

终端显示：

```text
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

说明本地仓库与远程仓库已经同步，没有未提交的修改。

随后刷新 GitHub 远程仓库页面，可以看到仓库内容已经更新，实验文件已经上传完成。

![图15 git status检查和GitHub远程仓库验证](../images/shiyan1/15.png)

## 实验结果与分析

本次实验完成了 VSCode 开发环境配置、GitHub 远程仓库创建、本地仓库克隆、Git 用户信息配置、目录结构创建、README.md 编写、实验报告编写、Git 提交和远程推送等操作。

通过 GitHub 远程仓库页面可以验证，本地项目中的 README.md、docs、images、src、tests 等内容已经成功推送到远程仓库。通过 `git status` 命令可以验证，本地仓库当前处于 clean 状态，说明所有修改均已提交并同步。

本次实验中的主要 Git 命令如下：

```bash
git clone https://github.com/yangwenhe/se-experiment-lab.git
cd se-experiment-lab
git config --global user.name "yangwenhe"
git config --global user.email "2414797219@qq.com"
git status
git add .
git commit -m "Complete experiment 1 report"
git push origin main
```

## 遇到的问题及解决方法

| 问题描述                          | 解决方法                                                                                             |
| :-------------------------------- | :--------------------------------------------------------------------------------------------------- |
| VSCode 插件安装后提示需要重启扩展 | 点击“重启扩展”或重启 VSCode，使插件生效                                                              |
| 不清楚实验截图应该放在哪个目录    | 在项目根目录下创建 `images/shiyan1` 文件夹，专门存放实验一截图                                       |
| Markdown 中图片无法显示           | 检查相对路径是否正确，report1.md 位于 docs 目录下，因此图片路径应写为 `../images/shiyan1/图片名.png` |
| git push 时出现 403 权限错误      | 原因是本地仍使用旧 GitHub 账号凭据，重新登录并授权当前账号 `yangwenhe` 后再次 push                   |
| 不确定是否推送成功                | 执行 `git status`，若显示 `working tree clean`，并且 GitHub 页面能看到文件，则说明推送成功           |

## 实验总结

* 本次实验掌握了 VSCode、Git、GitHub 和 Markdown 的基础使用流程。
* 学会了 GitHub 远程仓库创建、本地克隆、Git 用户信息配置、目录结构创建、README.md 编写、实验报告编写、Git 提交和远程推送等操作。
* 通过处理 GitHub 账号权限错误，进一步理解了 Git 凭据和远程仓库权限之间的关系。
* 不足之处：对 GitHub 多账号切换、Markdown 图片路径和 Git 提交流程还不够熟练，后续需要继续练习。

## 实验参考资料

1. Visual Studio Code 官网：https://code.visualstudio.com/
2. Git 官网：https://git-scm.com/
3. GitHub 官网：https://github.com/

