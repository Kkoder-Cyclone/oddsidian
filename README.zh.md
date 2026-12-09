<div align="center">

<img src="media/banner.png" width="100%" alt="ODDsidIan"/>

# ⛰️ ODDsidIan

**你的笔记，是一张会呼吸的知识图谱——就在手机上。**

运行于 **Omalauncher**——启动器在手机沙盒里拉起完整的 Arch Linux（proot，免 root），
编程智能体一次登录即可接管笔记库。

[![License: MIT](https://img.shields.io/badge/License-MIT-F45113?style=flat-square)](LICENSE)
![平台](https://img.shields.io/badge/平台-Android%20%2B%20Linux%20proot-181615?style=flat-square&color=f3e9d7)
![构建](https://img.shields.io/badge/构建-owl%20·%20单文件-F45113?style=flat-square)
![布局](https://img.shields.io/badge/布局-力导向图%20·%20无限世界-8ab55e?style=flat-square)

[English](README.md) · [Русский](README.ru.md) · **中文**

一个面向 **Omalauncher** 的 [owl 应用](https://github.com/SimonSchubert/omalauncher)：
笔记库里每条笔记都是一个节点——共享标签、名称提及和 `[[维基链接]]`
会把想法自动聚合成一张有机生长的知识地图。

*单文件 · 无需构建 · 无需服务器 · 无需账号 · 完全离线。*

<img src="media/zh/graph.png" width="390" alt="图谱"/> <img src="media/zh/focus.png" width="390" alt="聚焦"/>

</div>

---

## 📸 一览

| 图谱 · 活地图 | 聚焦 · 强连接粒子流 | 分类文件库 |
|---|---|---|
| <img src="media/zh/graph.png" width="240"/> | <img src="media/zh/focus.png" width="240"/> | <img src="media/zh/files.png" width="240"/> |

| 编辑器 · `[[维基链接]]` | **关联笔记**——手动 | 为何相连 |
|---|---|---|
| <img src="media/zh/editor.png" width="240"/> | <img src="media/zh/links.png" width="240"/> | <img src="media/zh/why.png" width="240"/> |

| 连接向导 · LLM 或提示 | 右侧边栏 | 笔记 |
|---|---|---|
| <img src="media/zh/wizard.png" width="240"/> | <img src="media/zh/sidebar.png" width="240"/> | <img src="media/zh/notes.png" width="240"/> |

## ✨ 功能

**图谱**
- 🌍 **无限世界空间** —— 缩放和平移只是视口，永远不会打乱布局：
  你摆好的，就留在那里。
- 🧲 **反磁铁** —— 节点相互排斥，连线把成对节点拉回既定距离。
  无连接的群组自然散开，地图永远不会挤成一团。
- ❄️ **收敛并冻结** —— 全局冷却让模拟稳定收束，图谱停在它该在的位置，
  并且 **重启后原样保留**。
- 👆 **点击 = 镜头滑行** —— 视图自动居中被点击的节点；双指缩放时，
  聚焦节点始终钉在屏幕中央。
- ✨ **聚焦模式** —— 邻居保持明亮，其余变暗；粒子只沿 **最强的连接**
  流动。细线，不做烟花。
- 🪄 **整理 / 恢复** —— 一键自动排布整个图谱；按钮点亮变成 *恢复*，
  一键回到你自己摆好的布局。

**笔记库**
- 🔗 **连接自动生长**：共享标签、正文中提到的其他笔记标题、
  点击即创建的 `[[维基链接]]`。
- 🧭 **连接向导** —— 五个引导步骤（主机、第二台机器、存储、助手、日志）
  生成起步图谱并居中打开。
- 🌱 新笔记七天内泛绿光。
- 🗂 **文件视图** —— 库中所有 `.md` 按类别分组（根目录、任务、知识、
  智能体记忆、项目），每个文件带说明；点击即在编辑器打开。
- 📅 **今天** —— 带日期的日志笔记，第一次点击自动创建。
- 🎛 **右侧边栏** —— 导航、标签云、作为筛选器的图谱领域。
- 🖤 **黑纸主题** —— 墨色 `#181615`、橙色 `#F45113`、米色 `#f3e9d7`，
  Days One + Rubik 字体，全矢量图标。ODDFrame 视觉识别。

## 🔄 智能体循环（AGA）

ODDsidIan 为一台 **运行编程智能体** 的手机而生。笔记库是它们的共享记忆：

```
评审 ──▶ 智能体追加笔记（做了什么、定了什么）
     ──▶ 智能体为相关节点补标签和 [[连接]]
     ──▶ 图谱重新生长，泛起新鲜的绿光
     ──▶ 下一次会话从更好的地图出发
```

智能体在学习，它所在的基础设施在自我记录，你眼前的地图永远是最新的。
库里的每个 `.md` 文件，人可以编辑，智能体也可以编辑——**文件** 视图
是共同的地面：点击在编辑器打开，或让智能体修改同一路径。我们的智能体
舰队在每次评审后都跑这个循环；本 README 顶部的图谱，就是这样一个笔记库
经过一周智能体工作后的样子。

## 📦 安装——开箱即用的全栈

1. **Omalauncher**（承载一切的启动器）：
   [Google Play](https://play.google.com/store/apps/details?id=dev.omalauncher) ·
   [APKPure](https://apkpure.com/omalauncher/dev.omalauncher)
2. 在 Omalauncher 中：**设置 → Linux**——是启动器自己在手机沙盒里拉起完整的
   Arch Linux（proot，无需 root）。首次启用需几分钟；终端和所有应用都在其中。
3. 打开启动器的**终端**，粘贴并执行：
   ```sh
   cp owl/ODDsidIan.owl ~/.config/omalauncher/widgets/
   ```
   应用会立刻出现在抽屉里。

   <img src="media/terminal.png" width="380" alt="终端"/>

   不想用终端？把命令丢给栏里的智能体——它会自己安装。4. 首次运行点 **база**（演示库）——23 条虚构基础设施的演示笔记会自动排布并互连。
   删掉它们，写你自己的。
5. **智能体，开箱认证**——在启动器的栏里选一个客户端，登录一次，
   笔记库就成了它的共享记忆。推荐客户端（TUI 开箱语言）：

   | 客户端 | TUI |
   |---|---|
   | `Hermes` | 俄语 ✓ |
   | `Qwen Code` | 俄语 ✓ |
   | `Claude Code` | 仅英文 |
   | `OpenCode` · `OpenAI Codex` · `Oh My Pi` | 未验证 |
   （抽屉里还有约 15 个）。
6. **界面开箱即用**：英语、俄语、中文——跟随手机语言，可随时在侧边栏切换
   （EN · RU · 中）。

整个循环——商店里的启动器、图谱应用、一次认证的智能体——十分钟左右装进手机。
## 🧪 演示数据

截图中的所有名称——`Сервер: core-ru`、`Сервер: edge-us`、`Агент: Вега`、
`/home/user/...`——均为 **虚构**，用于让图谱展示自己。本仓库不指向任何
真实基础设施。

## 👥 开发者

- **Kkoder-Cyclone**——产品、基础设施、ODDFrame 视觉识别
- **Claude Code（Atlas）**——设计并构建本应用的智能体：界面、图谱物理、三语、连接向导
- 设计工作室——[cyclonev2.com](https://cyclonev2.com)

*一个 owl 文件，由人与智能体组合在手机上写成。*
## 🎨 分支

代码为 MIT，随意分支。**ODDFrame 视觉识别**（黑纸、橙色水晶、Days One）
属于品牌：分支请保留原设计，换肤请先询问。

## 📄 许可

[MIT](LICENSE) —— 拿去用，拿去改。

---

<div align="center">
<sub>⛰️ ODDSIDIAN · 黑纸，橙火，一张有机生长的地图</sub>
</div>
