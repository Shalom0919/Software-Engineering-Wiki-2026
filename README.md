<div align="center">

![软件工程](https://img.shields.io/badge/%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B-%E8%AF%BE%E7%A8%8B%E7%9F%A5%E8%AF%86%E5%BA%93-1f6feb?style=for-the-badge&labelColor=0d1117)

# 🧭 软件工程课程知识库

**同济大学 · 大三上 · dqf 班**

按上课时间整理的结构化笔记、考点标记与静态知识库

[![Course](https://img.shields.io/badge/course-Software%20Engineering-blue?style=flat-square)](https://github.com/Shalom0919/Software-Engineering-Wiki-2026)
[![Sessions](https://img.shields.io/badge/sessions-13-2ea44f?style=flat-square)](https://github.com/Shalom0919/Software-Engineering-Wiki-2026)
[![Period](https://img.shields.io/badge/2026.09.15%20--%202026.12.08-8250df?style=flat-square)](https://github.com/Shalom0919/Software-Engineering-Wiki-2026)
[![License](https://img.shields.io/badge/license-TODO-lightgrey?style=flat-square)](#license)
[![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/Shalom0919/Software-Engineering-Wiki-2026/pulls)

</div>

---

> [!TIP]
> 想直接看内容？跳到 **[阅读入口](#-阅读入口)**；想在本地跑起来？看 **[本地浏览](#-本地浏览)**。

---

## 📚 目录

- [项目简介](#-项目简介)
- [阅读入口](#-阅读入口)
- [本地浏览](#-本地浏览)
- [仓库结构](#-仓库结构)
- [考点标记说明](#-考点标记说明)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [致谢与来源](#-致谢与来源)
- [License](#-license)
- [待补充信息](#-待补充信息)

---

## ✨ 项目简介

本仓库是同济大学大三上《软件工程》课程（dqf 班）的知识库，按上课时间整理了结构化笔记、章节范围、课堂时间线、字幕、课件截图和老师口头考点标记。

| 项目 | 说明 |
| --- | --- |
| 🎓 课程 | 同济大学 · 软件工程 · dqf 班 |
| 🗓️ 覆盖时间 | 2026-09-15 → 2026-12-08 |
| 📖 已整理 | **13 节课**（2026-10-06 因无视频源跳过） |
| 🧩 内容形态 | 笔记 / 字幕 / 时间线 / 课件截图 / 考点标记 |
| 📦 音视频 | 保留在本地，不进入 Git |

> [!NOTE]
> 笔记和字幕均可直接阅读；音视频文件需要克隆后自行补回对应本地录像。

---

## 🚪 阅读入口

| 入口 | 说明 |
| --- | --- |
| 📑 [章节说明](./章节说明.md) | 各章节范围与组织方式 |
| 🎯 [老师口头考点索引](./老师口头考点索引.md) | 每条附时间和转写摘录，已同步嵌入各节笔记 |
| 🗂️ [每节课的笔记和资料](./raw/软件工程) | 按上课时间排列的原始笔记与资料 |

> [!IMPORTANT]
> 考点索引中的每条记录都包含**时间戳 + 转写摘录**，方便定位复习。

---

## 💻 本地浏览

需要 **Python 3.12** 和 **Markdown**。

```bash
python -m pip install markdown
python index.py
python -m llmwiki build --out ./site
python -m llmwiki serve --port 8765
