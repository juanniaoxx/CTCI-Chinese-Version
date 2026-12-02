# 破解编程面试：189 道编程题与解答（中文译注）

《Cracking the Coding Interview, 6th Edition》的完整中文译本，使用 MkDocs + Material 构建，可直接发布到 GitHub Pages。

> 全书完整翻译：正文、第 1—189 道面试题、189 篇题解、749 条提示、进阶话题、代码库与附录均保留，题目与题解编号一一对应。

## 内容规模

| 项目 | 数量 |
|---|---|
| 章 | 50 章（含题目 17 章、题解 17 章） |
| 译文 | 约 29.8 万字 |
| 题目 / 题解 | 189 / 189 |
| 提示 | 749 条（#1—#749） |
| 术语表 | 460 条 |

## 目录结构

```text
c1.md … c50.md        章节源文件（根目录）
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
