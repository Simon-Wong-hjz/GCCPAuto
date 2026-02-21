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

## [2026-02-21 18:00:00] - 完成 GCCPAuto 实现计划

- 创建 `docs/plans/2026-02-21-gccp-automation-implementation.md`
- 包含 10 个详细任务（TDD 方式）：
  1. 项目基础设施（pyproject.toml、目录结构）
  2. 配置管理模块
  3. 日志模块
  4. 错误定义模块
  5. 重试装饰器
  6. 数据模型
  7. LLM 客户端
  8. 状态机核心
  9. CLI 入口
  10. 部署脚本
- 后续任务（11-24）需在 Windows 环境实现
