# Memory

Claude Code 在本仓库中的变更记录。

## [2026-02-21 16:40:00] - 初始化 Claude Code 配置

- 创建 `CLAUDE.md`：项目指南文件
- 创建 `.claude/memory.md`：变更记录文件
- 配置语言规范：使用中文

## [2026-02-21 17:30:00] - 完成 GCCPAuto 设计文档

- 创建 `docs/plans/2026-02-21-gccp-automation-design.md`
- 设计内容：
  - 状态机架构（含 SCAN_STRUCTURE 阶段）
  - 数据模型（分部 → 清单 → 定额层级）
  - UI 自动化层（pyautogui + 图像识别）
  - 数据提取层（剪贴板 + OCR，明确分工）
  - LLM 服务层（OpenAI 格式统一接口）
  - 错误处理（三级错误 + 断点恢复）
  - 配置管理 + 部署脚本（install/uninstall/reinstall）
  - CLI 接口（run/scan/test 子命令）
