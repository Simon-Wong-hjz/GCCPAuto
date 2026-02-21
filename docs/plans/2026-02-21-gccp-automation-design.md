# GCCPAuto 设计文档

广联达云计价平台自动化框架设计

## 概述

### 目标

为广联达云计价平台（Windows 桌面客户端）开发自动化框架，实现「填入定额」操作的自动化。

### 核心功能

1. 扫描项目分部/清单结构
2. 自动遍历分部和清单
3. 提取清单信息（编码、名称、项目特征）
4. 调用 LLM 匹配最佳定额
5. 自动填入定额并标记置信度（绿色≥90%，红色<90%）

### 技术选型

| 组件 | 技术方案 |
|------|----------|
| UI 自动化 | pyautogui + 图像识别 |
| 文本提取 | 剪贴板（可复制内容）+ PaddleOCR（不可复制内容） |
| AI 匹配 | OpenAI 格式 API（支持多服务商） |
| 架构模式 | 状态机 |
| 配置管理 | YAML 配置文件 |
| 运行方式 | 命令行脚本 |

---

## 项目结构

```
GCCPAuto/
├── src/
│   └── gccp_auto/               # 可安装包
│       ├── __init__.py
│       ├── __main__.py          # python -m gccp_auto 入口
│       ├── cli.py               # 命令行接口
│       ├── config.py            # 配置加载
│       ├── state_machine.py     # 状态机核心
│       ├── states/              # 各状态实现
│       │   ├── __init__.py
│       │   ├── base.py
│       │   ├── init.py
│       │   ├── scan_structure.py
│       │   ├── check_page.py
│       │   ├── select_section.py
│       │   ├── process_item.py
│       │   ├── ai_match.py
│       │   └── mark_result.py
│       ├── automation/          # UI 自动化封装
│       │   ├── __init__.py
│       │   ├── screen.py
│       │   ├── keyboard.py
│       │   ├── mouse.py
│       │   └── actions.py
│       ├── extraction/          # 数据提取
│       │   ├── __init__.py
│       │   ├── clipboard.py
│       │   ├── ocr.py
│       │   └── extractor.py
│       ├── llm/                 # LLM 服务
│       │   ├── __init__.py
│       │   ├── client.py
│       │   └── prompts.py
│       └── utils/               # 工具函数
│           ├── __init__.py
│           ├── logger.py
│           ├── retry.py
│           └── errors.py
├── assets/
│   └── templates/               # 图像模板
│       ├── navigation/
│       ├── buttons/
│       ├── dialogs/
│       └── indicators/
├── config/
│   ├── config.example.yaml      # 配置模板
│   └── config.yaml              # 实际配置（.gitignore）
├── scripts/
│   ├── install.bat              # 安装脚本
│   ├── uninstall.bat            # 卸载脚本
│   ├── reinstall.bat            # 重装脚本
│   └── run.bat                  # 运行脚本
├── logs/                        # 日志目录
├── tests/                       # 测试
├── docs/
│   └── plans/                   # 设计文档
├── pyproject.toml
└── README.md
```

---

## 数据模型

### 领域模型

```
分部（Section）- 最多4级，只有最末级含清单
├── 清单（Item）
│   ├── 定额（Quota）
│   ├── 定额（Quota）
│   └── ...
└── ...
```

### 代码定义

```python
from dataclasses import dataclass, field
from typing import List, Optional
from enum import Enum

class ItemStatus(Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    SUCCESS = "success"
    FAILED = "failed"
    SKIPPED = "skipped"

@dataclass
class Quota:
    """定额"""
    code: str
    name: str
    filled: bool = False

@dataclass
class Item:
    """清单"""
    code: str
    name: str
    features: str = ""
    status: ItemStatus = ItemStatus.PENDING
    quotas: List[Quota] = field(default_factory=list)
    confidence: float = 0.0

@dataclass
class Section:
    """分部（末级）"""
    id: str
    name: str
    level: int
    path: List[str] = field(default_factory=list)
    items: List[Item] = field(default_factory=list)

@dataclass
class ProjectStructure:
    """项目结构"""
    sections: List[Section] = field(default_factory=list)
    max_level: int = 0

@dataclass
class WorkflowContext:
    """工作流上下文"""
    structure: ProjectStructure = field(default_factory=ProjectStructure)
    current_section_idx: int = 0
    current_item_idx: int = 0
    guidance_table: List[dict] = field(default_factory=list)
    matched_quota: Optional[str] = None
    match_confidence: float = 0.0
```

---

## 状态机设计

### 状态流转

```
INIT
  ↓
SCAN_STRUCTURE  ← 扫描分部/清单结构
  ↓
CHECK_PAGE      ← 检查页面是否就绪
  ↓
SELECT_SECTION  ← 选中待处理的末级分部
  ↓
PROCESS_ITEM    ← 提取清单信息
  ↓
AI_MATCH        ← LLM 匹配定额
  ↓
MARK_RESULT     ← 填入定额并标记颜色
  ↓
(循环回 PROCESS_ITEM / SELECT_SECTION / COMPLETED)

异常分支:
任意状态 → ERROR → PAUSED（严重错误）
                 → 重试/跳过（轻微/中等错误）
```

### 状态枚举

| 状态 | 说明 | 成功转换 | 失败转换 |
|------|------|----------|----------|
| INIT | 初始化 | → SCAN_STRUCTURE | → ERROR |
| SCAN_STRUCTURE | 扫描项目结构 | → CHECK_PAGE | → ERROR |
| CHECK_PAGE | 检查页面加载 | → SELECT_SECTION | → ERROR |
| SELECT_SECTION | 选中分部 | → PROCESS_ITEM | → ERROR |
| PROCESS_ITEM | 提取清单信息 | → AI_MATCH | → ERROR |
| AI_MATCH | LLM 匹配 | → MARK_RESULT | → ERROR |
| MARK_RESULT | 标记结果 | → PROCESS_ITEM / SELECT_SECTION / COMPLETED | → ERROR |
| ERROR | 错误处理 | → PAUSED / 重试 | - |
| PAUSED | 暂停等待 | → 恢复 | - |
| COMPLETED | 完成 | - | - |

### 状态基类

```python
from abc import ABC, abstractmethod

class StateType(Enum):
    INIT = auto()
    SCAN_STRUCTURE = auto()
    CHECK_PAGE = auto()
    SELECT_SECTION = auto()
    PROCESS_ITEM = auto()
    AI_MATCH = auto()
    MARK_RESULT = auto()
    ERROR = auto()
    PAUSED = auto()
    COMPLETED = auto()

@dataclass
class StateResult:
    success: bool
    next_state: StateType
    data: Optional[dict] = None
    error_msg: Optional[str] = None

class BaseState(ABC):
    def __init__(self, context: WorkflowContext):
        self.context = context

    @abstractmethod
    def execute(self) -> StateResult:
        pass

    @property
    @abstractmethod
    def state_type(self) -> StateType:
        pass
```

---

## UI 自动化层

### 模块职责

| 模块 | 职责 |
|------|------|
| screen.py | 屏幕截图、图像模板匹配 |
| mouse.py | 鼠标点击、移动、滚动 |
| keyboard.py | 键盘输入、快捷键 |
| actions.py | 广联达平台专用操作封装 |

### 图像模板组织

```
assets/templates/
├── navigation/          # 导航相关
├── buttons/             # 按钮
├── dialogs/             # 对话框
└── indicators/          # 状态指示
```

---

## 数据提取层

### 提取方式配置

| 字段 | 方式 | 备注 |
|------|------|------|
| 清单编码 | 剪贴板 | Ctrl+C |
| 清单名称 | 剪贴板 | Ctrl+C |
| 项目特征 | 剪贴板 | Ctrl+C |
| 分部名称 | OCR | |
| 指引表格 | OCR | 需翻页拼接 |

### 指引表格翻页逻辑

1. 截图识别当前页
2. 添加新行（按定额编码去重）
3. 检测是否有更多行
4. 滚动翻页，重复直到结束

---

## LLM 服务层

### 统一接口

使用 OpenAI 格式 API，通过 `base_url` 支持其他兼容服务商。

```python
class LLMClient:
    def __init__(self, api_key: str, model: str, base_url: str = None):
        self.client = OpenAI(api_key=api_key, base_url=base_url)
        self.model = model

    def match_quota(self, item_name, item_features, guidance_rows) -> MatchResponse:
        pass
```

### 匹配结果

```python
@dataclass
class MatchResult:
    quota_code: str
    quota_name: str
    confidence: float    # 0-1
    reasoning: str

@dataclass
class MatchResponse:
    success: bool
    matches: List[MatchResult]
    error: Optional[str] = None
```

---

## 错误处理

### 错误分级

| 级别 | 示例 | 处理 |
|------|------|------|
| MINOR | 元素暂时未找到 | 自动重试 3 次 |
| MODERATE | OCR 失败、LLM 格式错误 | 跳过当前项，标记失败 |
| SEVERE | 页面崩溃、连续 5 次失败 | 暂停，等待干预 |

### 断点恢复

- 保存状态快照到 `state_snapshot.json`
- 支持 `--resume` 参数从中断处恢复

---

## 配置管理

### 配置文件

```yaml
# config/config.yaml

llm:
  api_key: ""
  model: "gpt-4o-mini"
  base_url: null
  temperature: 0.1

automation:
  confidence_threshold: 0.9
  click_delay: 0.1
  scroll_delay: 0.3
  template_confidence: 0.8

retry:
  max_attempts: 3
  delay: 1.0
  backoff: 1.5
  max_consecutive_failures: 5

ocr:
  engine: "paddleocr"
  lang: "ch"

logging:
  level: "INFO"
  file: "logs/gccp_auto.log"
  max_size_mb: 10
  backup_count: 5

paths:
  templates_dir: "assets/templates"
  state_snapshot: "state_snapshot.json"
```

---

## 部署

### 脚本

| 脚本 | 用途 |
|------|------|
| install.bat | 创建 venv + 安装依赖 |
| uninstall.bat | 删除 venv |
| reinstall.bat | 重装（代码更新后） |
| run.bat | 运行程序 |

### 部署流程

```batch
git clone <repo>
cd GCCPAuto
scripts\install.bat
# 编辑 config\config.yaml
scripts\run.bat
```

---

## CLI 接口

```bash
# 运行自动化
python -m gccp_auto run
python -m gccp_auto run --resume

# 扫描结构
python -m gccp_auto scan
python -m gccp_auto scan -o structure.json

# 测试配置
python -m gccp_auto test --llm
python -m gccp_auto test --ocr
```

---

## 参考

- [Workflow.md](../../Workflow.md) - 原始流程设计
