# Vibe Learning · Windows + Codex

用一个问题开始，跟着分步图学习。想深入时可以选中文字追问，也可以点 **继续讲**，沿主线进入下一课。

这个 Fork 沿用 [Tasihi89 的 Codex 版](https://github.com/Tasihi89/vibe-learning/tree/codex) 和 [A-DG-L 的 Windows 适配](https://github.com/Tasihi89/vibe-learning/pull/15)，保留原提交历史与 [MIT 许可证](LICENSE)。

## 这个版本增加了什么

| 功能 | 用法 |
| --- | --- |
| 继续讲 | 普通学习页有第一条完整回答后，清空主线输入框，点「继续讲 第 2 课」。也可以直接发送「继续」「继续讲」或「下一课」。 |
| 主线目录 | 第二课起，宽屏左栏可以回看已讲课程。回答含可识别的课程路线时，还会列出后续课名。刷新后按已保存的问答恢复进度。 |
| 模型设置（Windows） | 在首页或学习页选择当前 Codex 可用的模型、思考力度和生成速度，也能一键跟随 Codex。保存后从下一次提问起生效。 |

「下一步」只翻当前图解。划词追问、复述、普通补充问题不会增加课号。只有主动续课时才请求下一课，阅读和翻图时不会预生成。导入的视频笔记保留原有章节导航。

模型设置仅影响本机的 Vibe Learning 学习项目。初始设置为跟随 Codex 的模型和速度，思考力度为 High。可选项因模型、账号和客户端版本而异。快速模式可能消耗更多额度。详见 [Windows 使用说明](docs/windows.md)。

[下载 Windows 源码 ZIP](https://github.com/linwentao785293209/vibe-learning/archive/refs/heads/main.zip) · [安装步骤](#windows) · [更新与卸载](#更新和卸载)

![首页：写一句想学的](docs/images/home.png)

![一步步翻的图：每页出一个变化，讲它的话就画在旁边](docs/images/step.png)

![翻到最后，整张图连起来](docs/images/answer.png)

## 能做什么

- **每个回答一张 AI 自己画的图**。图上写真名字（术语），每个跟一句大白话。讲的是有先后的事，图会一页一页翻：每页出一个变化，讲它的那句话就画在旁边，像老师在白板上边讲边画。
- **哪段没看懂，选中它接着问**。问答挂在旁边的备注里，备注还能展开成一整页，里面再选中再问。
- **记着你一路是怎么问下来的**。左边的目录、顶上的地图，重点的页可以标颜色。
- **复述**：想看看自己是不是真懂了，用自己的话讲一遍。AI 把你讲的画出来，和正确的对比，改掉想错的地方。改好的图可以收进首页的「思维模型」。
- **都在你自己的电脑上**：学习记录存在本机，提问用的是你自己的 Codex 登录和额度。

## 安装

### Windows

先安装并登录 Codex Windows 桌面版，或安装 Codex CLI。下载本仓库 ZIP 并解压，或者克隆本仓库，然后在源码目录运行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-windows.ps1
```

安装器会准备独立 Node 运行时，创建桌面和开始菜单快捷方式。默认安装到 Codex 的 `skills/vibe-learning`，学习记录保存在独立的数据目录。支持选择其他盘符和目录，详见 [Windows 安装说明](docs/windows.md)。提问使用自己的 Codex 登录和额度。

### Mac

需要一台 Mac，装好并登录了 [Codex 命令行](https://github.com/openai/codex)（`npm install -g @openai/codex` 或 `brew install --cask codex`，再运行 `codex login`）。

**方法一（推荐）**：打开 Codex，把这句话发给它（换成这个文件夹在你电脑上的位置）：

```
帮我安装 Vibe Learning：~/Desktop/vibe-learning-codex
```

一两分钟就装好。装好后浏览器会自己打开首页，桌面上多一个「Vibe Learning」图标，Codex 会告诉你怎么用。

**方法二**：打开「终端」，运行这个文件夹里的安装脚本：

```
bash ~/Desktop/vibe-learning-codex/install.sh
```

### 仅限 Mac 的 Codex 安装说明

1. 用当前会话已有的权限运行这个文件夹里的 `install.sh`。脚本会检查 Codex 命令行，把程序装进 `~/.codex/skills/vibe-learning/`，在「应用程序」里做图标、桌面放快捷方式，再打开首页。如果找不到 Node 18 或更高版本，它会下载一份到 `~/.vibe-learning/_node/`。只有遇到宿主的访问限制且宿主支持授权时，才为受限的那一步申请权限。
2. 中途出错，照报错的话处理。多半是网络：上 nodejs.org 要开代理的，请用户打开代理再运行一次。
3. 跑完，把最后「装好了」那一段原样转告用户。

## 怎么用

- **打开**：点桌面上的「Vibe Learning」（「应用程序」里也有，可以拖到程序坞），或者在 Codex 里输入 `$vibe-learning`、说「打开 Vibe Learning」。
- **学**：在首页写一句想学的东西，按回车。有先后的事，图会分几页，点「下一步」往下翻。
- **追问**：哪一段没看懂，用鼠标选中它，点「问 Codex」。
- **复述**：鼠标移到回答上，点右上角的复述图标，用自己的话讲一遍。

## 要知道的

- **用量** · 开题、提问和续课使用自己的 Codex 登录和额度。Windows 可在「模型设置」中调整。
- **学习记录**存在 `~/.vibe-learning/`，只在你的电脑上。
- **文件范围** · Windows 默认只读当前项目和已批准的本地资料，笔记限写到项目的 `files/`，不开启命令工具。生成的资料列表不会自动授权新的 Windows 本地路径。Mac 后端的读取范围主要由提示词约束，详见 [设计说明](docs/design.md)。
- 页面和回答默认使用中文。
- 装过原来接 Claude Code 的那一版的话：这一版装好后会接管同一个「Vibe Learning」图标和同一份学习记录，两版不能同时用。

## 更新和卸载

- **更新** · 在原来的源码目录运行 `git pull --ff-only` 或重新下载 ZIP，在 Windows 重新运行 `install-windows.ps1`，在 Mac 重新运行 `install.sh`。学习数据独立保存。
- **卸载**：在 Codex 里说「卸载 Vibe Learning」。

## 它是怎么运转的

```
浏览器里的页面  ⇄  serve.mjs（本机的小服务，127.0.0.1:4178）  ⇄  codex app-server（你自己的 Codex）
                         │
                  ~/.vibe-learning/<项目>/：问答、资料
```

页面把问题和这一页的来龙去脉发给本机的小服务，小服务起一个你电脑上的 Codex（`codex app-server`），回答边写边传回页面，页面边收边画。回答的格式和画图的规矩在 `answer-spec.md`，设计为什么是现在这样在 `docs/design.md`，改它之前先读 `AGENTS.md`。

## 协议

[MIT](LICENSE)。页面用到的开源库（marked、DOMPurify、KaTeX）和它们的协议见 [`vendor/`](vendor/README.md)。
