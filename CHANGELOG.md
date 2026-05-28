# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-05-28

### Added

- Binary → MD 同步：支持 PDF、PPT/PPTX、DOCX、XLSX/XLSM
- MD → DOCX 转换（md_to_docx.py）
- MD → PDF 转换（md_to_pdf.py）
- PDF 断行合并脚本（md_line_join.py）
- 文档类模板套件：同步脚本、监听脚本、legacy .ppt 转换、VS Code tasks
- Excel 类模板套件：同步脚本、监听脚本、per-sheet 输出、VS Code tasks
- OCR 重抽机制：空页和图片页自动检测并重新提取
- 交付质量审计：5 项检查确保输出可读性