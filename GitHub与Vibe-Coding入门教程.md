# GitHub 与 Vibe Coding 入门教程

> 适合第一次接触 Git、GitHub 和 AI 编程的学习者。目标不是背命令，而是尽快完成一个能运行、能保存版本、能发布到 GitHub 的小项目。

## 1. 先分清三个概念

- **Git**：安装在电脑上的版本管理工具。它像“游戏存档”，能记录每次代码变化，也能回到之前的版本。
- **GitHub**：存放 Git 仓库的网站。它适合备份、分享代码以及多人协作。
- **Vibe Coding**：用自然语言向 AI 描述需求，让 AI 协助设计、写代码、测试和修改。你仍然需要检查结果，并用 Git 保存可靠的版本。

最常见的工作流程是：

```text
描述需求 → AI 修改代码 → 本地运行和检查 → Git 提交 → 推送到 GitHub
```

## 2. 安装完成后的首次设置

先检查 Git：

```bash
git --version
```

设置提交记录中显示的姓名和 GitHub 邮箱：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的GitHub邮箱"
git config --global init.defaultBranch main
```

查看设置：

```bash
git config --global --list
```

提示：姓名可以使用 GitHub 用户名。邮箱若不想公开，可以使用 GitHub 提供的 `noreply` 邮箱。

## 3. 必须掌握的 Git 工作流

进入一个项目文件夹后，将它初始化为 Git 仓库：

```bash
git init
```

查看哪些文件发生了变化：

```bash
git status
```

将变化放入下一次“存档”：

```bash
git add .
```

创建一次存档：

```bash
git commit -m "完成首页初版"
```

查看历史：

```bash
git log --oneline
```

建议反复练习这个循环：

```text
修改文件 → git status → git add . → git commit
```

### 好的提交习惯

- 每完成一个小目标就提交一次。
- 提交前运行项目并检查结果。
- 提交说明要描述成果，例如“修复登录按钮无响应”，不要只写“修改了代码”。
- AI 大改代码之前先提交，方便出问题时恢复。

## 4. 把本地项目上传到 GitHub

先在 GitHub 创建一个空仓库，不要勾选自动创建 README。然后在本地项目目录执行 GitHub 页面给出的命令，通常类似：

```bash
git remote add origin https://github.com/你的用户名/仓库名.git
git branch -M main
git push -u origin main
```

以后提交新变化时：

```bash
git push
```

把已有 GitHub 项目下载到本地：

```bash
git clone 仓库地址
```

获取远程仓库的最新变化：

```bash
git pull
```

注意：GitHub 不再接受账户密码作为 Git 命令行的认证方式。新手可以使用浏览器登录授权、GitHub Desktop，之后再学习 SSH 密钥。

## 5. Vibe Coding 的正确练习方式

### 给 AI 一个清晰任务

一个好任务通常包含：

1. **目标**：要做什么。
2. **用户**：谁会使用它。
3. **范围**：这一轮只实现什么。
4. **验收条件**：怎样算完成。
5. **限制**：使用什么技术，哪些文件不要动。

示例提示词：

```text
请帮我制作一个单页待办清单，给个人日常使用。
这一轮只实现新增、完成和删除任务，数据保存在浏览器本地。
使用原生 HTML、CSS 和 JavaScript，不使用框架。
完成后请运行或检查功能，并告诉我修改了哪些文件。
不要替我发布，也不要删除现有文件。
```

### 每一轮都遵循这个节奏

1. 先让 AI 解释它准备实现的最小功能。
2. 一次只实现一个小功能。
3. 自己打开页面或运行程序，检查是否真的可用。
4. 看懂关键文件和重要变化；不懂就让 AI 逐段解释。
5. 验证通过后创建 Git 提交。
6. 再进入下一轮。

### 不要完全交给 AI 的事情

- 不要把密码、API 密钥、身份证明或私人数据发给 AI，也不要提交到 GitHub。
- 不要直接运行自己看不懂的删除、安装或系统权限命令。
- 不要因为“代码看起来合理”就认为它能运行。
- 涉及付款、身份认证、隐私和安全时，需要额外审查和测试。

## 6. 一个 7 天入门计划

### 第 1 天：认识 Git 和 GitHub

- 注册 GitHub，验证邮箱并开启双重验证。
- 学会 `git status`、`git add`、`git commit`。
- 阅读 GitHub 的 Hello World 教程。

### 第 2 天：做第一个本地仓库

- 创建一个 `hello-github` 文件夹。
- 写一个 README，连续完成 3 次小提交。
- 用 `git log --oneline` 查看历史。

### 第 3 天：连接 GitHub

- 在 GitHub 创建空仓库。
- 把本地仓库推送到 GitHub。
- 修改 README，再练习一次提交和推送。

### 第 4 天：理解分支

```bash
git switch -c add-about-page
```

- 在新分支修改内容并提交。
- 推送分支，在 GitHub 创建 Pull Request。
- 阅读差异后合并。

### 第 5 天：第一次 Vibe Coding

- 让 AI 制作一个只有 HTML、CSS、JavaScript 的待办清单。
- 把任务拆成界面、添加任务、删除任务、保存数据四轮。
- 每轮测试通过后提交。

### 第 6 天：练习调试

- 故意制造一个小错误。
- 把报错信息和期望行为告诉 AI。
- 要求 AI 先解释原因，再进行最小修改。

### 第 7 天：发布与复盘

- 整理 README：项目介绍、运行方法、截图、已知问题。
- 尝试用 GitHub Pages 发布静态网页。
- 回顾提交历史，写下自己已掌握和还不理解的内容。

## 7. 精选学习资源

建议按以下顺序学习，不必一次全部看完。

### 第一优先：边做边学

- [GitHub Hello World（中文）](https://docs.github.com/zh/get-started/start-your-journey/hello-world)：认识仓库、分支、提交和 Pull Request 的最佳起点。
- [GitHub Skills](https://skills.github.com/)：在真实仓库中完成互动课程，先学 **Introduction to GitHub**，再学 Markdown、Pull Request 和冲突处理。
- [GitHub 入门文档（中文）](https://docs.github.com/zh/get-started)：官方中文导航，适合遇到具体问题时查询。

### 第二优先：系统理解 Git

- [Pro Git 中文版](https://git-scm.com/book/zh/v2)：免费、权威。新手先读第 1 章和第 2 章，不必立刻通读。
- [GitHub Git 备忘清单](https://docs.github.com/zh/get-started/getting-started-with-git/git-cheatsheet)：忘记命令时快速查询。
- [Learn Git Branching 中文互动教程](https://learngitbranching.js.org/?locale=zh_CN)：通过图形动画理解分支、合并和变基；新手先完成基础关卡。

### Vibe Coding 与 AI 编程

- [GitHub：负责任地使用 Copilot Chat](https://docs.github.com/copilot/responsible-use/chat-in-github)：了解 AI 编程助手的能力和局限。原则同样适用于其他 AI 编程工具。
- [GitHub Copilot 文档](https://docs.github.com/zh/copilot)：学习如何提问、审查建议和排查问题。
- [MDN Web 开发学习区（中文）](https://developer.mozilla.org/zh-CN/docs/Learn_web_development)：如果用 vibe coding 做网页，这是补齐 HTML、CSS 和 JavaScript 基础的可靠资料。

### 推荐的第一个项目

从下面任选一个，不要一开始就做复杂应用：

- 个人介绍网页
- 待办清单
- 番茄钟
- 记账小页面
- 学习打卡器

第一个项目的重点不是功能多，而是完整走通：**提出需求、生成代码、运行验证、Git 提交、推送 GitHub、写 README**。

## 8. 常用命令速查

| 目的 | 命令 |
|---|---|
| 查看 Git 版本 | `git --version` |
| 初始化仓库 | `git init` |
| 查看状态 | `git status` |
| 查看具体变化 | `git diff` |
| 暂存全部变化 | `git add .` |
| 创建提交 | `git commit -m "说明"` |
| 查看简洁历史 | `git log --oneline` |
| 创建并进入分支 | `git switch -c 分支名` |
| 切换分支 | `git switch 分支名` |
| 下载远程仓库 | `git clone 仓库地址` |
| 获取远程变化 | `git pull` |
| 上传本地提交 | `git push` |

## 9. 遇到问题时这样提问

不要只说“运行不了”。把下面的信息告诉 AI：

```text
我执行了：〔完整命令〕
我期望：〔期望结果〕
实际发生：〔实际表现〕
完整报错：〔原样粘贴报错〕
我最近修改了：〔文件或功能〕
请先分析原因，再给出最小修复方案。
```

最后记住：**Git 负责让你敢于修改，测试负责让你相信结果，GitHub 负责让项目可分享，AI 负责加速思考和实现。**
