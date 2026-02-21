# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

GCCPAuto - Python 自动化项目

## 开发环境

- **Python 版本**: 3.12
- **虚拟环境**: `.venv/`
- **IDE**: PyCharm

## 常用命令

```bash
# 激活虚拟环境
source .venv/bin/activate

# 安装依赖（待添加 requirements.txt 或 pyproject.toml）
pip install -r requirements.txt
# 或
pip install -e .

# 运行测试（待配置）
pytest
pytest tests/test_xxx.py -v           # 运行单个测试文件
pytest tests/test_xxx.py::test_name   # 运行单个测试函数

# 代码检查（待配置）
ruff check .
ruff format .
```

## 语言规范

- 代码注释使用中文
- Commit message 使用中文
- 文档使用中文
