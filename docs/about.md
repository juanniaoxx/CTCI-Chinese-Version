---
title: 关于本书
hide:
  - toc
---

# 关于本书

<div class="chap-en">About This Book</div>

破解编程面试：189 道编程题与解答（Cracking the Coding Interview, 6th Edition）的中文译注。本站把逐章翻译的 Markdown 组织成一本可在浏览器里连续阅读的电子书：统一的排版、可检索的全文、按卷编排的目录，以及随页面出现的插图。

## 体例

- 全书完整翻译：正文、第 1—189 道面试题、全部题解、提示（Hints）、进阶话题、代码库与附录均保留，题目与题解编号一一对应。
- 译文尽量忠实于原文，专业术语首次出现时以「中文（English）」标注，其后统一使用中文；代码、变量名、系统名保留原文。
- 全书术语集中收录在附录的[术语表](glossary.md)，按卷编排，不附在各章末尾。
- 代码清单以可复制的代码块呈现；原书为扫描版，部分示意图以「图（原书 PDF 第 N 页）」图注和等价的表格/ASCII 说明保留，代码与文字均逐行对照页面图像校订。

## 技术实现

- 源文件：根目录下的 <code>cN.md</code> 与 <code>images/</code> 插图目录。
- 构建：<code>scripts/build_site.py</code> 生成章节页、目录、术语表与导航，MkDocs + Material 渲染。
- 部署：GitHub Actions 构建并发布到 GitHub Pages（见 <code>.github/workflows/deploy.yml</code>）。

本书译文仅供学习交流，不得用于商业用途。
