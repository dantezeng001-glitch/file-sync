<div align="center">

# File Sync

**二进制文档与 Markdown 双向转换：PDF/PPT/DOCX/XLSX → MD，MD → DOCX/PDF。**

统一的文档同步 skill，处理 OCR、断行合并、多 sheet Excel、legacy .ppt 转换和交付质量审计。

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Compatible-blueviolet)](https://skills.sh)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

```
npx skills add dantezeng001-glitch/file-sync
```

</div>

---

## 核心功能

- **Binary → MD**：将 PDF、PPT/PPTX、DOCX、XLSX/XLSM 同步为可读 Markdown，支持 OCR 重抽空页和图片页
- **MD → DOCX / PDF**：将 Markdown 转为格式化 Word 文档或 PDF，保留标题层级和表格
- **后处理管线**：空页 OCR 重抽 → md-cleanup 脚本段 → PDF 断行合并 → 结构级重排，一步不跳
- **多格式适配**：scanned PDF OCR、image-based PPTX、Excel 内嵌图片、legacy .ppt（Windows）
- **交付审计**：最终输出前执行 5 项质量检查，确保可读性达标

---

## 目录结构

```
file-sync/
├── SKILL.md                                        # 主指令文件
├── test-prompts.json                               # 测试用例
├── scripts/
│   ├── md_line_join.py                             # PDF 断行合并脚本
│   ├── md_to_docx.py                              # MD → Word 转换
│   └── md_to_pdf.py                               # MD → PDF 转换
└── templates/
    ├── document/                                   # 文档类模板
    │   ├── template_document_sync.py               # 文档同步主脚本
    │   ├── template_watch_documents.py             # 文件监听脚本
    │   ├── template_convert_legacy_ppt.ps1         # legacy .ppt 转换（Windows）
    │   ├── template_config.json                    # 同步配置
    │   ├── template_rule.mdc                       # Cursor rule 模板
    │   ├── template_tasks.json                     # VS Code tasks
    │   ├── template_readme.md                      # 项目 README 模板
    │   └── reference.md                            # 文档格式参考
    └── excel/                                      # Excel 类模板
        ├── template_excel_sync.py                  # Excel 同步主脚本
        ├── template_watch_excel.py                 # Excel 监听脚本
        ├── template_config.json                    # 同步配置
        ├── template_rule.mdc                       # Cursor rule 模板
        ├── template_tasks.json                     # VS Code tasks
        ├── template_readme.md                      # 项目 README 模板
        └── reference.md                            # Excel 格式参考
```

---

## 使用示例

> **用户**："帮我把这个 PDF 同步成 Markdown"
>
> Skill 安装同步脚本到项目目录，执行 Binary→MD 管线，自动处理 OCR 和断行合并。

> **用户**："把这份 Markdown 导出成 Word"
>
> Skill 调用 md_to_docx.py，生成格式化的 .docx 文件。

> **用户**："同步这个 Excel 文件，每个 sheet 一个 MD"
>
> Skill 使用 Excel 模板，按 sheet 拆分生成独立 Markdown 文件。

---

## 配置

### 项目级安装

Skill 首次使用时会在你的项目目录下安装同步脚本和配置：

- `template_config.json`：定义同步源目录、输出目录、文件过滤规则
- `template_tasks.json`：VS Code tasks，支持一键同步
- `template_rule.mdc`：Cursor rule，自动触发同步

修改 `template_config.json` 中的路径和过滤规则即可适配你的项目结构。

### 依赖

- Python 3.8+
- `python-docx`（MD→DOCX）
- `weasyprint` 或 `pdfkit`（MD→PDF）

---

## 迭代记录

见 [CHANGELOG.md](CHANGELOG.md)。

---

## 许可证

MIT