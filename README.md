# 破解编程面试：189 道编程题与解答（中文译注）

《Cracking the Coding Interview, 6th Edition》的完整中文译本，使用 MkDocs + Material 构建，可直接发布到 GitHub Pages。

> 全书完整翻译：正文、第 1—189 道面试题、189 篇题解、749 条提示、进阶话题、代码库与附录均保留。题目、提示、题解合并为 17 个“题目与解答”章，提示与解答默认折叠。

## 内容规模

| 项目 | 数量 |
|---|---|
| 章 | 29 章（4 卷；17 个“题目与解答”章） |
| 译文 | 约 28.6 万字 |
| 题目 / 题解 | 189 / 189，题解在题目下方折叠 |
| 提示 | 749 条，内嵌在每个题目下方折叠 |
| 插图 | 97 幅（从原书页面裁切） |
| 术语表 | 460 条 |

## 阅读方式

每个题目下方有两个折叠块：

- **提示**：展开后以「提示 1 / 提示 2 …」标签页并列，可逐条查看；
- **查看解答**：展开后按「概述 / 解法一 / 解法二 …」标签页并列。

这样题目、提示、解答在同一页完成，移除了原书按页码/提示编号来回跳转的阅读方式。

## 目录结构

```text
c1.md … c29.md        章节源文件（根目录）
book.yml              卷与章的注册表
mkdocs.yml            站点配置（nav 由构建脚本写入标记区间）
docs/                 站点源：首页、关于、章节页、目录、术语表、assets
overrides/            Material 主题覆写
data/glossary.tsv     全书术语表
scripts/build_site.py 生成章节页/目录/术语表/导航
scripts/check_links.py 检查站内链接与锚点
```

## 本地构建

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/build_site.py
.venv/bin/mkdocs build --strict
.venv/bin/mkdocs serve        # 预览 http://127.0.0.1:8000/CTCI-Chinese-Version/
```

## 发布到 GitHub Pages

1. 推送到 `main`；
2. 仓库 Settings → Pages → Source 选择 **GitHub Actions**；
3. `.github/workflows/deploy.yml` 会自动生成站点并发布。

## 说明

- 原书为扫描版，OCR 误识已由译者逐页对照页面图像修正；代码按图逐行转录。
- 示意图未强行裁图，统一以「图（原书 PDF 第 N 页）：说明」保留，部分附等价表格/ASCII。
- 译文仅供学习交流，原书版权归作者 Gayle Laakmann McDowell 与出版方所有，请勿用于商业用途。
