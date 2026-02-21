# GCCPAuto 实现计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 实现广联达云计价平台自动化框架，完成「填入定额」功能的自动化。

**Architecture:** 状态机架构驱动工作流，UI 自动化层封装 pyautogui，数据提取层结合剪贴板和 OCR，LLM 层使用 OpenAI 格式 API 进行定额匹配。

**Tech Stack:** Python 3.12, pyautogui, PaddleOCR, OpenAI SDK, PyYAML, pytest

---

## Task 1: 项目基础设施

**Files:**
- Create: `pyproject.toml`
- Create: `src/gccp_auto/__init__.py`
- Create: `config/config.example.yaml`
- Create: `.gitignore` (更新)

**Step 1: 创建 pyproject.toml**

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "gccp-auto"
version = "0.1.0"
description = "广联达云计价平台自动化框架"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "pyautogui>=0.9.54",
    "pillow>=10.0.0",
    "paddleocr>=2.7.0",
    "paddlepaddle>=2.5.0",
    "openai>=1.0.0",
    "pyyaml>=6.0",
    "pyperclip>=1.8.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "pytest-cov>=4.0.0",
    "ruff>=0.1.0",
]

[project.scripts]
gccp-auto = "gccp_auto.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = "test_*.py"
```

**Step 2: 创建包初始化文件**

```python
# src/gccp_auto/__init__.py
"""广联达云计价平台自动化框架"""

__version__ = "0.1.0"
```

**Step 3: 创建配置模板**

```yaml
# config/config.example.yaml

# LLM 配置
llm:
  api_key: ""                     # 必填：OpenAI 格式 API Key
  model: "gpt-4o-mini"            # 模型名称
  base_url: null                  # 可选：兼容服务商的 base_url
  temperature: 0.1                # 温度参数

# 自动化配置
automation:
  confidence_threshold: 0.9       # 置信度阈值
  click_delay: 0.1                # 点击后延迟(秒)
  scroll_delay: 0.3               # 滚动后延迟(秒)
  template_confidence: 0.8        # 图像匹配置信度

# 重试配置
retry:
  max_attempts: 3                 # 最大重试次数
  delay: 1.0                      # 重试初始延迟(秒)
  backoff: 1.5                    # 退避系数
  max_consecutive_failures: 5     # 连续失败暂停阈值

# OCR 配置
ocr:
  engine: "paddleocr"             # OCR 引擎
  lang: "ch"                      # 语言

# 日志配置
logging:
  level: "INFO"                   # 日志级别
  file: "logs/gccp_auto.log"      # 日志文件
  max_size_mb: 10                 # 单文件最大大小
  backup_count: 5                 # 保留文件数

# 路径配置
paths:
  templates_dir: "assets/templates"
  state_snapshot: "state_snapshot.json"
```

**Step 4: 更新 .gitignore**

添加以下内容到 `.gitignore`：

```
# 配置文件（含敏感信息）
config/config.yaml

# 状态快照
state_snapshot.json

# 日志
logs/
```

**Step 5: 创建目录结构**

Run:
```bash
mkdir -p src/gccp_auto/{states,automation,extraction,llm,utils}
mkdir -p assets/templates/{navigation,buttons,dialogs,indicators}
mkdir -p tests/{states,automation,extraction,llm,utils}
mkdir -p logs
touch src/gccp_auto/{states,automation,extraction,llm,utils}/__init__.py
touch tests/__init__.py
touch tests/{states,automation,extraction,llm,utils}/__init__.py
```

**Step 6: 提交**

```bash
git add pyproject.toml src/ config/ assets/ tests/ .gitignore
git commit -m "chore: 初始化项目结构和依赖配置"
```

---

## Task 2: 配置管理模块

**Files:**
- Create: `src/gccp_auto/config.py`
- Create: `tests/test_config.py`

**Step 1: 编写配置加载测试**

```python
# tests/test_config.py
import pytest
from pathlib import Path
import tempfile
import yaml

from gccp_auto.config import AppConfig, LLMConfig


class TestAppConfig:
    """配置加载测试"""

    def test_load_valid_config(self, tmp_path: Path):
        """测试加载有效配置"""
        config_file = tmp_path / "config.yaml"
        config_file.write_text(yaml.dump({
            'llm': {
                'api_key': 'test-key',
                'model': 'gpt-4o-mini'
            }
        }))

        config = AppConfig.load(config_file)

        assert config.llm.api_key == 'test-key'
        assert config.llm.model == 'gpt-4o-mini'

    def test_load_missing_file_raises_error(self, tmp_path: Path):
        """测试加载不存在的文件"""
        with pytest.raises(FileNotFoundError):
            AppConfig.load(tmp_path / "nonexistent.yaml")

    def test_validate_missing_api_key_raises_error(self, tmp_path: Path):
        """测试验证缺少 API Key"""
        config_file = tmp_path / "config.yaml"
        config_file.write_text(yaml.dump({
            'llm': {'api_key': '', 'model': 'gpt-4o-mini'}
        }))

        config = AppConfig.load(config_file)
        with pytest.raises(ValueError, match="API Key"):
            config.validate()

    def test_default_values(self, tmp_path: Path):
        """测试默认值"""
        config_file = tmp_path / "config.yaml"
        config_file.write_text(yaml.dump({
            'llm': {'api_key': 'test-key'}
        }))

        config = AppConfig.load(config_file)

        assert config.automation.confidence_threshold == 0.9
        assert config.retry.max_attempts == 3
        assert config.ocr.engine == "paddleocr"
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/test_config.py -v`
Expected: FAIL (模块不存在)

**Step 3: 实现配置模块**

```python
# src/gccp_auto/config.py
"""配置管理模块"""

from dataclasses import dataclass, field
from typing import Optional
from pathlib import Path
import yaml


@dataclass
class LLMConfig:
    """LLM 配置"""
    api_key: str = ""
    model: str = "gpt-4o-mini"
    base_url: Optional[str] = None
    temperature: float = 0.1


@dataclass
class AutomationConfig:
    """自动化配置"""
    confidence_threshold: float = 0.9
    click_delay: float = 0.1
    scroll_delay: float = 0.3
    template_confidence: float = 0.8


@dataclass
class RetryConfig:
    """重试配置"""
    max_attempts: int = 3
    delay: float = 1.0
    backoff: float = 1.5
    max_consecutive_failures: int = 5


@dataclass
class OCRConfig:
    """OCR 配置"""
    engine: str = "paddleocr"
    lang: str = "ch"


@dataclass
class LoggingConfig:
    """日志配置"""
    level: str = "INFO"
    file: str = "logs/gccp_auto.log"
    max_size_mb: int = 10
    backup_count: int = 5


@dataclass
class PathsConfig:
    """路径配置"""
    templates_dir: str = "assets/templates"
    state_snapshot: str = "state_snapshot.json"


@dataclass
class AppConfig:
    """应用配置"""
    llm: LLMConfig = field(default_factory=LLMConfig)
    automation: AutomationConfig = field(default_factory=AutomationConfig)
    retry: RetryConfig = field(default_factory=RetryConfig)
    ocr: OCRConfig = field(default_factory=OCRConfig)
    logging: LoggingConfig = field(default_factory=LoggingConfig)
    paths: PathsConfig = field(default_factory=PathsConfig)

    @classmethod
    def load(cls, config_path: Path = None) -> 'AppConfig':
        """加载配置文件"""
        if config_path is None:
            config_path = Path("config/config.yaml")

        if not config_path.exists():
            raise FileNotFoundError(
                f"配置文件不存在: {config_path}\n"
                f"请复制 config/config.example.yaml 为 config/config.yaml 并填写配置"
            )

        with open(config_path, 'r', encoding='utf-8') as f:
            data = yaml.safe_load(f) or {}

        return cls(
            llm=LLMConfig(**data.get('llm', {})),
            automation=AutomationConfig(**data.get('automation', {})),
            retry=RetryConfig(**data.get('retry', {})),
            ocr=OCRConfig(**data.get('ocr', {})),
            logging=LoggingConfig(**data.get('logging', {})),
            paths=PathsConfig(**data.get('paths', {}))
        )

    def validate(self) -> None:
        """验证配置"""
        if not self.llm.api_key:
            raise ValueError("LLM API Key 未配置")
```

**Step 4: 运行测试验证通过**

Run: `pytest tests/test_config.py -v`
Expected: PASS (4 tests)

**Step 5: 提交**

```bash
git add src/gccp_auto/config.py tests/test_config.py
git commit -m "feat: 实现配置管理模块"
```

---

## Task 3: 工具模块 - 日志

**Files:**
- Create: `src/gccp_auto/utils/logger.py`
- Create: `tests/utils/test_logger.py`

**Step 1: 编写日志测试**

```python
# tests/utils/test_logger.py
import pytest
from pathlib import Path
import logging

from gccp_auto.utils.logger import setup_logger, get_logger


class TestLogger:
    """日志模块测试"""

    def test_setup_logger_creates_file(self, tmp_path: Path):
        """测试日志文件创建"""
        log_file = tmp_path / "test.log"
        logger = setup_logger("test", str(log_file), level="DEBUG")

        logger.info("test message")

        assert log_file.exists()
        assert "test message" in log_file.read_text()

    def test_get_logger_returns_same_instance(self):
        """测试获取相同日志实例"""
        logger1 = get_logger()
        logger2 = get_logger()
        assert logger1 is logger2
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/utils/test_logger.py -v`
Expected: FAIL

**Step 3: 实现日志模块**

```python
# src/gccp_auto/utils/logger.py
"""日志模块"""

import logging
from logging.handlers import RotatingFileHandler
from pathlib import Path
from typing import Optional

_logger: Optional[logging.Logger] = None


def setup_logger(
    name: str = "gccp_auto",
    log_file: str = "logs/gccp_auto.log",
    level: str = "INFO",
    max_size_mb: int = 10,
    backup_count: int = 5
) -> logging.Logger:
    """配置日志"""
    global _logger

    logger = logging.getLogger(name)
    logger.setLevel(getattr(logging, level.upper()))

    # 清除已有处理器
    logger.handlers.clear()

    # 格式
    formatter = logging.Formatter(
        '%(asctime)s [%(levelname)s] %(name)s: %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )

    # 控制台处理器
    console_handler = logging.StreamHandler()
    console_handler.setFormatter(formatter)
    logger.addHandler(console_handler)

    # 文件处理器
    log_path = Path(log_file)
    log_path.parent.mkdir(parents=True, exist_ok=True)

    file_handler = RotatingFileHandler(
        log_path,
        maxBytes=max_size_mb * 1024 * 1024,
        backupCount=backup_count,
        encoding='utf-8'
    )
    file_handler.setFormatter(formatter)
    logger.addHandler(file_handler)

    _logger = logger
    return logger


def get_logger() -> logging.Logger:
    """获取日志实例"""
    global _logger
    if _logger is None:
        _logger = setup_logger()
    return _logger
```

**Step 4: 运行测试验证通过**

Run: `pytest tests/utils/test_logger.py -v`
Expected: PASS

**Step 5: 提交**

```bash
git add src/gccp_auto/utils/logger.py tests/utils/test_logger.py
git commit -m "feat: 实现日志模块"
```

---

## Task 4: 工具模块 - 错误定义

**Files:**
- Create: `src/gccp_auto/utils/errors.py`
- Create: `tests/utils/test_errors.py`

**Step 1: 编写错误测试**

```python
# tests/utils/test_errors.py
import pytest

from gccp_auto.utils.errors import (
    ErrorSeverity,
    GCCPAutoError,
    ElementNotFoundError,
    OCRError,
    LLMError,
    PageCrashError,
    ConsecutiveFailureError
)


class TestErrors:
    """错误定义测试"""

    def test_error_severity_levels(self):
        """测试错误严重程度"""
        assert ElementNotFoundError.severity == ErrorSeverity.MINOR
        assert OCRError.severity == ErrorSeverity.MODERATE
        assert LLMError.severity == ErrorSeverity.MODERATE
        assert PageCrashError.severity == ErrorSeverity.SEVERE
        assert ConsecutiveFailureError.severity == ErrorSeverity.SEVERE

    def test_error_is_exception(self):
        """测试错误是异常类"""
        with pytest.raises(GCCPAutoError):
            raise ElementNotFoundError("test")

    def test_error_message(self):
        """测试错误消息"""
        error = OCRError("识别失败")
        assert str(error) == "识别失败"
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/utils/test_errors.py -v`
Expected: FAIL

**Step 3: 实现错误模块**

```python
# src/gccp_auto/utils/errors.py
"""错误定义模块"""

from enum import Enum


class ErrorSeverity(Enum):
    """错误严重程度"""
    MINOR = "minor"        # 轻微：自动重试
    MODERATE = "moderate"  # 中等：跳过当前项
    SEVERE = "severe"      # 严重：暂停


class GCCPAutoError(Exception):
    """基础异常"""
    severity: ErrorSeverity = ErrorSeverity.MODERATE


class ElementNotFoundError(GCCPAutoError):
    """元素未找到"""
    severity = ErrorSeverity.MINOR


class OCRError(GCCPAutoError):
    """OCR 识别错误"""
    severity = ErrorSeverity.MODERATE


class LLMError(GCCPAutoError):
    """LLM 调用错误"""
    severity = ErrorSeverity.MODERATE


class PageCrashError(GCCPAutoError):
    """页面崩溃"""
    severity = ErrorSeverity.SEVERE


class ConsecutiveFailureError(GCCPAutoError):
    """连续失败"""
    severity = ErrorSeverity.SEVERE
```

**Step 4: 运行测试验证通过**

Run: `pytest tests/utils/test_errors.py -v`
Expected: PASS

**Step 5: 提交**

```bash
git add src/gccp_auto/utils/errors.py tests/utils/test_errors.py
git commit -m "feat: 实现错误定义模块"
```

---

## Task 5: 工具模块 - 重试装饰器

**Files:**
- Create: `src/gccp_auto/utils/retry.py`
- Create: `tests/utils/test_retry.py`

**Step 1: 编写重试测试**

```python
# tests/utils/test_retry.py
import pytest

from gccp_auto.utils.retry import retry, RetryConfig


class TestRetry:
    """重试装饰器测试"""

    def test_retry_success_first_attempt(self):
        """测试首次成功"""
        call_count = 0

        @retry()
        def succeed():
            nonlocal call_count
            call_count += 1
            return "ok"

        result = succeed()
        assert result == "ok"
        assert call_count == 1

    def test_retry_success_after_failures(self):
        """测试失败后成功"""
        call_count = 0

        @retry(RetryConfig(max_attempts=3, delay=0.01))
        def fail_then_succeed():
            nonlocal call_count
            call_count += 1
            if call_count < 3:
                raise ValueError("not yet")
            return "ok"

        result = fail_then_succeed()
        assert result == "ok"
        assert call_count == 3

    def test_retry_max_attempts_exceeded(self):
        """测试超过最大重试次数"""
        call_count = 0

        @retry(RetryConfig(max_attempts=3, delay=0.01))
        def always_fail():
            nonlocal call_count
            call_count += 1
            raise ValueError("fail")

        with pytest.raises(ValueError, match="fail"):
            always_fail()

        assert call_count == 3

    def test_retry_specific_exceptions(self):
        """测试指定异常类型"""
        @retry(RetryConfig(max_attempts=3, delay=0.01, exceptions=(ValueError,)))
        def raise_type_error():
            raise TypeError("wrong type")

        # TypeError 不在重试列表，应直接抛出
        with pytest.raises(TypeError):
            raise_type_error()
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/utils/test_retry.py -v`
Expected: FAIL

**Step 3: 实现重试模块**

```python
# src/gccp_auto/utils/retry.py
"""重试装饰器模块"""

import functools
import time
from dataclasses import dataclass, field
from typing import Callable, TypeVar, Tuple, Type

T = TypeVar('T')


@dataclass
class RetryConfig:
    """重试配置"""
    max_attempts: int = 3
    delay: float = 1.0
    backoff: float = 1.5
    exceptions: Tuple[Type[Exception], ...] = field(default=(Exception,))


def retry(config: RetryConfig = None):
    """重试装饰器"""
    if config is None:
        config = RetryConfig()

    def decorator(func: Callable[..., T]) -> Callable[..., T]:
        @functools.wraps(func)
        def wrapper(*args, **kwargs) -> T:
            last_exception = None
            delay = config.delay

            for attempt in range(config.max_attempts):
                try:
                    return func(*args, **kwargs)
                except config.exceptions as e:
                    last_exception = e
                    if attempt < config.max_attempts - 1:
                        time.sleep(delay)
                        delay *= config.backoff

            raise last_exception

        return wrapper

    return decorator
```

**Step 4: 运行测试验证通过**

Run: `pytest tests/utils/test_retry.py -v`
Expected: PASS

**Step 5: 提交**

```bash
git add src/gccp_auto/utils/retry.py tests/utils/test_retry.py
git commit -m "feat: 实现重试装饰器"
```

---

## Task 6: 数据模型

**Files:**
- Create: `src/gccp_auto/models.py`
- Create: `tests/test_models.py`

**Step 1: 编写数据模型测试**

```python
# tests/test_models.py
import pytest

from gccp_auto.models import (
    ItemStatus,
    Quota,
    Item,
    Section,
    ProjectStructure,
    WorkflowContext
)


class TestModels:
    """数据模型测试"""

    def test_item_status_enum(self):
        """测试清单状态枚举"""
        assert ItemStatus.PENDING.value == "pending"
        assert ItemStatus.SUCCESS.value == "success"

    def test_section_total_items(self):
        """测试分部清单计数"""
        section = Section(
            id="1",
            name="测试分部",
            level=3,
            items=[
                Item(code="001", name="清单1"),
                Item(code="002", name="清单2"),
            ]
        )
        assert section.total_items == 2

    def test_section_completed_items(self):
        """测试分部完成计数"""
        section = Section(
            id="1",
            name="测试分部",
            level=3,
            items=[
                Item(code="001", name="清单1", status=ItemStatus.SUCCESS),
                Item(code="002", name="清单2", status=ItemStatus.PENDING),
                Item(code="003", name="清单3", status=ItemStatus.FAILED),
            ]
        )
        assert section.completed_items == 2  # SUCCESS + FAILED

    def test_project_structure_progress(self):
        """测试项目进度"""
        structure = ProjectStructure(
            sections=[
                Section(
                    id="1", name="分部1", level=3,
                    items=[
                        Item(code="001", name="清单1", status=ItemStatus.SUCCESS),
                        Item(code="002", name="清单2", status=ItemStatus.SUCCESS),
                    ]
                ),
                Section(
                    id="2", name="分部2", level=3,
                    items=[
                        Item(code="003", name="清单3", status=ItemStatus.PENDING),
                        Item(code="004", name="清单4", status=ItemStatus.PENDING),
                    ]
                ),
            ]
        )
        assert structure.total_items == 4
        assert structure.completed_items == 2
        assert structure.progress == 0.5

    def test_workflow_context_current_item(self):
        """测试上下文当前项"""
        context = WorkflowContext()
        context.structure = ProjectStructure(
            sections=[
                Section(
                    id="1", name="分部1", level=3,
                    items=[Item(code="001", name="清单1")]
                )
            ]
        )
        context.current_section_idx = 0
        context.current_item_idx = 0

        assert context.current_section.name == "分部1"
        assert context.current_item.code == "001"
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/test_models.py -v`
Expected: FAIL

**Step 3: 实现数据模型**

```python
# src/gccp_auto/models.py
"""数据模型"""

from dataclasses import dataclass, field
from typing import List, Optional
from enum import Enum


class ItemStatus(Enum):
    """清单状态"""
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
    error_reason: str = ""


@dataclass
class Section:
    """分部（末级）"""
    id: str
    name: str
    level: int
    path: List[str] = field(default_factory=list)
    items: List[Item] = field(default_factory=list)

    @property
    def total_items(self) -> int:
        """清单总数"""
        return len(self.items)

    @property
    def completed_items(self) -> int:
        """已完成清单数"""
        completed_statuses = (ItemStatus.SUCCESS, ItemStatus.FAILED, ItemStatus.SKIPPED)
        return sum(1 for item in self.items if item.status in completed_statuses)


@dataclass
class ProjectStructure:
    """项目结构"""
    sections: List[Section] = field(default_factory=list)
    max_level: int = 0

    @property
    def total_items(self) -> int:
        """清单总数"""
        return sum(s.total_items for s in self.sections)

    @property
    def completed_items(self) -> int:
        """已完成清单数"""
        return sum(s.completed_items for s in self.sections)

    @property
    def progress(self) -> float:
        """完成进度 (0-1)"""
        total = self.total_items
        return self.completed_items / total if total > 0 else 0.0


@dataclass
class WorkflowContext:
    """工作流上下文"""

    # 项目结构
    structure: ProjectStructure = field(default_factory=ProjectStructure)

    # 当前处理位置
    current_section_idx: int = 0
    current_item_idx: int = 0

    # 当前处理的数据
    guidance_table: List[dict] = field(default_factory=list)
    matched_quota: Optional[str] = None
    match_confidence: float = 0.0

    @property
    def current_section(self) -> Optional[Section]:
        """当前分部"""
        if 0 <= self.current_section_idx < len(self.structure.sections):
            return self.structure.sections[self.current_section_idx]
        return None

    @property
    def current_item(self) -> Optional[Item]:
        """当前清单"""
        section = self.current_section
        if section and 0 <= self.current_item_idx < len(section.items):
            return section.items[self.current_item_idx]
        return None
```

**Step 4: 运行测试验证通过**

Run: `pytest tests/test_models.py -v`
Expected: PASS

**Step 5: 提交**

```bash
git add src/gccp_auto/models.py tests/test_models.py
git commit -m "feat: 实现数据模型"
```

---

## Task 7: LLM 客户端

**Files:**
- Create: `src/gccp_auto/llm/client.py`
- Create: `src/gccp_auto/llm/prompts.py`
- Create: `tests/llm/test_client.py`

**Step 1: 编写 LLM 测试**

```python
# tests/llm/test_client.py
import pytest
from unittest.mock import Mock, patch

from gccp_auto.llm.client import LLMClient, MatchResult, MatchResponse
from gccp_auto.llm.prompts import build_match_prompt


class TestLLMClient:
    """LLM 客户端测试"""

    def test_parse_valid_response(self):
        """测试解析有效响应"""
        client = LLMClient(api_key="test", model="test")

        response_content = '''
        ```json
        {
            "matches": [
                {
                    "quota_code": "1-001",
                    "quota_name": "测试定额",
                    "confidence": 0.95,
                    "reasoning": "匹配理由"
                }
            ]
        }
        ```
        '''

        result = client._parse_response(response_content)

        assert result.success is True
        assert len(result.matches) == 1
        assert result.matches[0].quota_code == "1-001"
        assert result.matches[0].confidence == 0.95

    def test_parse_empty_matches(self):
        """测试解析空匹配"""
        client = LLMClient(api_key="test", model="test")

        response_content = '{"matches": []}'
        result = client._parse_response(response_content)

        assert result.success is True
        assert len(result.matches) == 0

    def test_parse_invalid_json(self):
        """测试解析无效 JSON"""
        client = LLMClient(api_key="test", model="test")

        result = client._parse_response("not json")

        assert result.success is False
        assert result.error is not None


class TestPrompts:
    """Prompt 测试"""

    def test_build_match_prompt(self):
        """测试构建匹配 Prompt"""
        prompt = build_match_prompt(
            item_name="混凝土垫层",
            item_features="厚度100mm\n强度C15",
            guidance_rows=[
                {"quota_code": "1-001", "quota_name": "垫层", "unit": "m3", "description": ""}
            ]
        )

        assert "混凝土垫层" in prompt
        assert "厚度100mm" in prompt
        assert "1-001" in prompt
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/llm/test_client.py -v`
Expected: FAIL

**Step 3: 实现 Prompt 模块**

```python
# src/gccp_auto/llm/prompts.py
"""Prompt 模板"""

from typing import List, Dict

MATCH_QUOTA_PROMPT = """
你是一个建筑工程造价专家，需要根据清单信息从指引表格中匹配最合适的定额。

## 清单信息
- 清单名称：{item_name}
- 项目特征：
{item_features}

## 可选定额列表
| 编码 | 名称 | 单位 | 说明 |
|------|------|------|------|
{guidance_table}

## 任务
从上述定额列表中选择最匹配的定额（可多选）。

## 输出格式（JSON）
```json
{{
    "matches": [
        {{
            "quota_code": "定额编码",
            "quota_name": "定额名称",
            "confidence": 0.95,
            "reasoning": "匹配理由"
        }}
    ]
}}
```

## 注意事项
1. confidence 范围 0-1，反映匹配确定程度
2. 如果没有合适的匹配，返回空数组
3. 如果有多个定额都需要填入，全部列出
4. 请仔细分析项目特征与定额的对应关系
"""


def build_match_prompt(
    item_name: str,
    item_features: str,
    guidance_rows: List[Dict]
) -> str:
    """构建匹配 Prompt"""
    table_lines = []
    for row in guidance_rows:
        line = f"| {row.get('quota_code', '')} | {row.get('quota_name', '')} | {row.get('unit', '')} | {row.get('description', '')} |"
        table_lines.append(line)

    return MATCH_QUOTA_PROMPT.format(
        item_name=item_name,
        item_features=item_features,
        guidance_table="\n".join(table_lines)
    )
```

**Step 4: 实现 LLM 客户端**

```python
# src/gccp_auto/llm/client.py
"""LLM 客户端"""

from dataclasses import dataclass
from typing import List, Optional, Dict
import json
import re

from openai import OpenAI

from .prompts import build_match_prompt


@dataclass
class MatchResult:
    """匹配结果"""
    quota_code: str
    quota_name: str
    confidence: float
    reasoning: str


@dataclass
class MatchResponse:
    """匹配响应"""
    success: bool
    matches: List[MatchResult]
    error: Optional[str] = None


class LLMClient:
    """LLM 客户端（OpenAI 格式）"""

    def __init__(
        self,
        api_key: str,
        model: str = "gpt-4o-mini",
        base_url: Optional[str] = None,
        temperature: float = 0.1
    ):
        self.client = OpenAI(api_key=api_key, base_url=base_url)
        self.model = model
        self.temperature = temperature

    def match_quota(
        self,
        item_name: str,
        item_features: str,
        guidance_rows: List[Dict]
    ) -> MatchResponse:
        """匹配定额"""
        prompt = build_match_prompt(item_name, item_features, guidance_rows)

        try:
            response = self.client.chat.completions.create(
                model=self.model,
                messages=[{"role": "user", "content": prompt}],
                temperature=self.temperature
            )
            return self._parse_response(response.choices[0].message.content)
        except Exception as e:
            return MatchResponse(success=False, matches=[], error=str(e))

    def test_connection(self) -> bool:
        """测试连接"""
        try:
            self.client.models.list()
            return True
        except Exception:
            return False

    def _parse_response(self, content: str) -> MatchResponse:
        """解析响应"""
        try:
            # 提取 JSON（可能在 markdown 代码块中）
            json_match = re.search(r'```json\s*(.*?)\s*```', content, re.DOTALL)
            if json_match:
                json_str = json_match.group(1)
            else:
                json_str = content

            data = json.loads(json_str)
            matches = [
                MatchResult(
                    quota_code=m.get('quota_code', ''),
                    quota_name=m.get('quota_name', ''),
                    confidence=float(m.get('confidence', 0)),
                    reasoning=m.get('reasoning', '')
                )
                for m in data.get('matches', [])
            ]
            return MatchResponse(success=True, matches=matches)

        except (json.JSONDecodeError, KeyError, TypeError) as e:
            return MatchResponse(success=False, matches=[], error=f"解析响应失败: {e}")
```

**Step 5: 运行测试验证通过**

Run: `pytest tests/llm/test_client.py -v`
Expected: PASS

**Step 6: 提交**

```bash
git add src/gccp_auto/llm/ tests/llm/
git commit -m "feat: 实现 LLM 客户端"
```

---

## Task 8: 状态机核心

**Files:**
- Create: `src/gccp_auto/states/base.py`
- Create: `src/gccp_auto/state_machine.py`
- Create: `tests/test_state_machine.py`

**Step 1: 编写状态机测试**

```python
# tests/test_state_machine.py
import pytest

from gccp_auto.states.base import StateType, StateResult, BaseState
from gccp_auto.state_machine import StateMachine
from gccp_auto.models import WorkflowContext
from gccp_auto.config import AppConfig


class MockState(BaseState):
    """测试用模拟状态"""

    def __init__(self, context, next_state: StateType, should_fail: bool = False):
        super().__init__(context)
        self._next_state = next_state
        self._should_fail = should_fail
        self._state_type = StateType.INIT

    @property
    def state_type(self) -> StateType:
        return self._state_type

    def execute(self) -> StateResult:
        if self._should_fail:
            return StateResult(success=False, next_state=StateType.ERROR, error_msg="mock error")
        return StateResult(success=True, next_state=self._next_state)


class TestStateResult:
    """状态结果测试"""

    def test_success_result(self):
        """测试成功结果"""
        result = StateResult(success=True, next_state=StateType.CHECK_PAGE)
        assert result.success is True
        assert result.next_state == StateType.CHECK_PAGE

    def test_failure_result(self):
        """测试失败结果"""
        result = StateResult(success=False, next_state=StateType.ERROR, error_msg="test error")
        assert result.success is False
        assert result.error_msg == "test error"


class TestStateType:
    """状态类型测试"""

    def test_all_states_defined(self):
        """测试所有状态已定义"""
        expected_states = [
            'INIT', 'SCAN_STRUCTURE', 'CHECK_PAGE', 'SELECT_SECTION',
            'PROCESS_ITEM', 'AI_MATCH', 'MARK_RESULT',
            'ERROR', 'PAUSED', 'COMPLETED'
        ]
        for state_name in expected_states:
            assert hasattr(StateType, state_name)
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/test_state_machine.py -v`
Expected: FAIL

**Step 3: 实现状态基类**

```python
# src/gccp_auto/states/base.py
"""状态基类"""

from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Optional, Any
from enum import Enum, auto


class StateType(Enum):
    """状态类型"""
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
    """状态执行结果"""
    success: bool
    next_state: StateType
    data: Optional[dict] = None
    error_msg: Optional[str] = None


class BaseState(ABC):
    """状态基类"""

    def __init__(self, context: 'WorkflowContext'):
        self.context = context

    @abstractmethod
    def execute(self) -> StateResult:
        """执行状态逻辑"""
        pass

    @property
    @abstractmethod
    def state_type(self) -> StateType:
        """返回状态类型"""
        pass
```

**Step 4: 实现状态机核心**

```python
# src/gccp_auto/state_machine.py
"""状态机核心"""

import json
from datetime import datetime
from pathlib import Path
from typing import Dict, Type, Optional
from dataclasses import asdict

from .states.base import StateType, StateResult, BaseState
from .models import WorkflowContext, ItemStatus
from .config import AppConfig
from .utils.logger import get_logger
from .utils.errors import GCCPAutoError, ErrorSeverity, ConsecutiveFailureError


class StateMachine:
    """状态机"""

    def __init__(self, context: WorkflowContext, config: AppConfig):
        self.context = context
        self.config = config
        self.logger = get_logger()

        self.current_state = StateType.INIT
        self.states: Dict[StateType, BaseState] = {}
        self.consecutive_failures = 0

    def register_state(self, state: BaseState) -> None:
        """注册状态"""
        self.states[state.state_type] = state

    def run(self) -> None:
        """运行状态机"""
        self.logger.info("状态机启动")

        while self.current_state not in (StateType.COMPLETED, StateType.PAUSED):
            try:
                result = self._execute_current_state()
                self._handle_result(result)

                if result.success:
                    self.consecutive_failures = 0

            except GCCPAutoError as e:
                self._handle_error(e)

            except Exception as e:
                self.logger.exception(f"未预期的错误: {e}")
                self._transition_to(StateType.PAUSED)

        self.logger.info(f"状态机停止，最终状态: {self.current_state.name}")

    def _execute_current_state(self) -> StateResult:
        """执行当前状态"""
        state = self.states.get(self.current_state)
        if state is None:
            raise ValueError(f"未注册的状态: {self.current_state}")

        self.logger.info(f"执行状态: {self.current_state.name}")
        return state.execute()

    def _handle_result(self, result: StateResult) -> None:
        """处理状态结果"""
        if result.success:
            self._transition_to(result.next_state)
        else:
            self.logger.warning(f"状态执行失败: {result.error_msg}")
            self._transition_to(result.next_state)

    def _handle_error(self, error: GCCPAutoError) -> None:
        """处理错误"""
        self.logger.error(f"[{error.severity.value}] {error}")

        if error.severity == ErrorSeverity.MINOR:
            # 轻微错误：重试已在装饰器中处理
            pass

        elif error.severity == ErrorSeverity.MODERATE:
            # 中等错误：标记失败，继续下一项
            self._mark_current_item_failed(str(error))
            self._advance_to_next_item()
            self.consecutive_failures += 1

        elif error.severity == ErrorSeverity.SEVERE:
            # 严重错误：暂停
            self._save_state()
            self._transition_to(StateType.PAUSED)
            return

        # 检查连续失败
        max_failures = self.config.retry.max_consecutive_failures
        if self.consecutive_failures >= max_failures:
            self.logger.error(f"连续失败 {self.consecutive_failures} 次，暂停执行")
            self._save_state()
            self._transition_to(StateType.PAUSED)

    def _transition_to(self, state: StateType) -> None:
        """状态转换"""
        self.logger.debug(f"状态转换: {self.current_state.name} -> {state.name}")
        self.current_state = state

    def _mark_current_item_failed(self, reason: str) -> None:
        """标记当前项失败"""
        item = self.context.current_item
        if item:
            item.status = ItemStatus.FAILED
            item.error_reason = reason

    def _advance_to_next_item(self) -> None:
        """前进到下一项"""
        section = self.context.current_section
        if section is None:
            return

        self.context.current_item_idx += 1
        if self.context.current_item_idx >= len(section.items):
            # 当前分部完成，进入下一分部
            self.context.current_item_idx = 0
            self.context.current_section_idx += 1

    def _save_state(self) -> None:
        """保存状态快照"""
        snapshot_path = Path(self.config.paths.state_snapshot)
        state_data = {
            'current_state': self.current_state.name,
            'current_section_idx': self.context.current_section_idx,
            'current_item_idx': self.context.current_item_idx,
            'consecutive_failures': self.consecutive_failures,
            'timestamp': datetime.now().isoformat()
        }

        with open(snapshot_path, 'w', encoding='utf-8') as f:
            json.dump(state_data, f, ensure_ascii=False, indent=2)

        self.logger.info(f"状态已保存到: {snapshot_path}")

    def _notify_user(self, message: str) -> None:
        """通知用户"""
        print(f"\n{'=' * 50}")
        print(f"⚠️  {message}")
        print(f"{'=' * 50}\n")
```

**Step 5: 运行测试验证通过**

Run: `pytest tests/test_state_machine.py -v`
Expected: PASS

**Step 6: 提交**

```bash
git add src/gccp_auto/states/base.py src/gccp_auto/state_machine.py tests/test_state_machine.py
git commit -m "feat: 实现状态机核心"
```

---

## Task 9: CLI 入口

**Files:**
- Create: `src/gccp_auto/cli.py`
- Create: `src/gccp_auto/__main__.py`
- Create: `tests/test_cli.py`

**Step 1: 编写 CLI 测试**

```python
# tests/test_cli.py
import pytest
from unittest.mock import patch
import sys

from gccp_auto.cli import create_parser


class TestCLI:
    """CLI 测试"""

    def test_parser_run_command(self):
        """测试 run 命令解析"""
        parser = create_parser()
        args = parser.parse_args(['run'])
        assert args.command == 'run'
        assert args.resume is False

    def test_parser_run_with_resume(self):
        """测试 run --resume"""
        parser = create_parser()
        args = parser.parse_args(['run', '--resume'])
        assert args.resume is True

    def test_parser_scan_command(self):
        """测试 scan 命令"""
        parser = create_parser()
        args = parser.parse_args(['scan'])
        assert args.command == 'scan'

    def test_parser_test_command(self):
        """测试 test 命令"""
        parser = create_parser()
        args = parser.parse_args(['test', '--llm'])
        assert args.command == 'test'
        assert args.llm is True

    def test_parser_no_command(self):
        """测试无命令"""
        parser = create_parser()
        args = parser.parse_args([])
        assert args.command is None
```

**Step 2: 运行测试验证失败**

Run: `pytest tests/test_cli.py -v`
Expected: FAIL

**Step 3: 实现 CLI**

```python
# src/gccp_auto/cli.py
"""命令行接口"""

import argparse
import sys
from pathlib import Path


def create_parser() -> argparse.ArgumentParser:
    """创建命令行解析器"""
    parser = argparse.ArgumentParser(
        prog='gccp-auto',
        description='广联达云计价平台自动化工具'
    )

    subparsers = parser.add_subparsers(dest='command', help='可用命令')

    # run: 运行自动化
    run_parser = subparsers.add_parser('run', help='运行自动化流程')
    run_parser.add_argument(
        '-c', '--config',
        type=Path,
        default=Path('config/config.yaml'),
        help='配置文件路径'
    )
    run_parser.add_argument(
        '--resume',
        action='store_true',
        help='从上次中断处恢复'
    )

    # scan: 扫描结构
    scan_parser = subparsers.add_parser('scan', help='扫描项目结构（不执行）')
    scan_parser.add_argument(
        '-c', '--config',
        type=Path,
        default=Path('config/config.yaml'),
        help='配置文件路径'
    )
    scan_parser.add_argument(
        '-o', '--output',
        type=Path,
        help='输出结构到文件'
    )

    # test: 测试配置
    test_parser = subparsers.add_parser('test', help='测试配置')
    test_parser.add_argument(
        '-c', '--config',
        type=Path,
        default=Path('config/config.yaml'),
        help='配置文件路径'
    )
    test_parser.add_argument(
        '--llm',
        action='store_true',
        help='测试 LLM 连接'
    )
    test_parser.add_argument(
        '--ocr',
        action='store_true',
        help='测试 OCR 引擎'
    )

    return parser


def main():
    """主入口"""
    parser = create_parser()
    args = parser.parse_args()

    if args.command is None:
        parser.print_help()
        sys.exit(0)

    if args.command == 'run':
        from .runner import run_automation
        run_automation(config_path=args.config, resume=args.resume)

    elif args.command == 'scan':
        from .runner import scan_structure
        scan_structure(config_path=args.config, output_path=args.output)

    elif args.command == 'test':
        from .runner import test_components
        test_components(
            config_path=args.config,
            test_llm=args.llm,
            test_ocr=args.ocr
        )


if __name__ == '__main__':
    main()
```

```python
# src/gccp_auto/__main__.py
"""模块入口"""

from .cli import main

if __name__ == '__main__':
    main()
```

**Step 4: 创建 runner 占位**

```python
# src/gccp_auto/runner.py
"""运行器（占位实现）"""

from pathlib import Path
from typing import Optional


def run_automation(config_path: Path, resume: bool = False) -> None:
    """运行自动化"""
    print(f"运行自动化... (config={config_path}, resume={resume})")
    print("尚未实现")


def scan_structure(config_path: Path, output_path: Optional[Path] = None) -> None:
    """扫描结构"""
    print(f"扫描结构... (config={config_path}, output={output_path})")
    print("尚未实现")


def test_components(
    config_path: Path,
    test_llm: bool = False,
    test_ocr: bool = False
) -> None:
    """测试组件"""
    print(f"测试组件... (llm={test_llm}, ocr={test_ocr})")
    print("尚未实现")
```

**Step 5: 运行测试验证通过**

Run: `pytest tests/test_cli.py -v`
Expected: PASS

**Step 6: 提交**

```bash
git add src/gccp_auto/cli.py src/gccp_auto/__main__.py src/gccp_auto/runner.py tests/test_cli.py
git commit -m "feat: 实现 CLI 入口"
```

---

## Task 10: 部署脚本

**Files:**
- Create: `scripts/install.bat`
- Create: `scripts/uninstall.bat`
- Create: `scripts/reinstall.bat`
- Create: `scripts/run.bat`

**Step 1: 创建 install.bat**

```batch
@echo off
chcp 65001 >nul
echo ===== GCCPAuto 安装 =====

:: 检查 Python
python --version >nul 2>&1
if errorlevel 1 (
    echo [错误] 未找到 Python，请先安装 Python 3.12+
    pause
    exit /b 1
)

:: 创建虚拟环境
if not exist ".venv" (
    echo [1/3] 创建虚拟环境...
    python -m venv .venv
)

:: 激活并安装依赖
echo [2/3] 安装依赖...
call .venv\Scripts\activate.bat
pip install -e . -q

:: 检查配置文件
if not exist "config\config.yaml" (
    echo [3/3] 创建配置文件...
    copy config\config.example.yaml config\config.yaml >nul
    echo [提示] 请编辑 config\config.yaml 填写 API Key 等配置
) else (
    echo [3/3] 配置文件已存在，跳过
)

echo.
echo ===== 安装完成 =====
pause
```

**Step 2: 创建 uninstall.bat**

```batch
@echo off
chcp 65001 >nul
echo ===== GCCPAuto 卸载 =====
echo.
echo 此操作将删除虚拟环境 (.venv)
echo 配置文件 (config/config.yaml) 将被保留
echo.

set /p confirm="确认卸载？(y/N): "
if /i not "%confirm%"=="y" (
    echo 已取消
    pause
    exit /b 0
)

if exist ".venv" (
    echo 正在删除 .venv ...
    rmdir /s /q .venv
    echo 虚拟环境已删除
) else (
    echo 虚拟环境不存在，跳过
)

echo.
echo ===== 卸载完成 =====
pause
```

**Step 3: 创建 reinstall.bat**

```batch
@echo off
chcp 65001 >nul
echo ===== GCCPAuto 重装 =====
echo.
echo 此操作将删除并重建虚拟环境
echo 配置文件 (config/config.yaml) 将被保留
echo.

set /p confirm="确认重装？(y/N): "
if /i not "%confirm%"=="y" (
    echo 已取消
    pause
    exit /b 0
)

if exist ".venv" (
    echo [1/2] 删除旧环境...
    rmdir /s /q .venv
)

echo [2/2] 重新安装...
call "%~dp0install.bat"
```

**Step 4: 创建 run.bat**

```batch
@echo off
chcp 65001 >nul
call .venv\Scripts\activate.bat
python -m gccp_auto %*
```

**Step 5: 提交**

```bash
git add scripts/
git commit -m "chore: 添加部署脚本"
```

---

## 后续任务概要

以下任务需要在 Windows 环境下实现和测试：

### Task 11-13: UI 自动化层
- `automation/screen.py` - 屏幕截图和图像匹配
- `automation/mouse.py` - 鼠标操作
- `automation/keyboard.py` - 键盘操作
- `automation/actions.py` - 平台专用操作

### Task 14-15: 数据提取层
- `extraction/clipboard.py` - 剪贴板提取
- `extraction/ocr.py` - OCR 识别
- `extraction/extractor.py` - 高层封装

### Task 16-23: 状态实现
- 各个状态的具体实现（INIT, SCAN_STRUCTURE, CHECK_PAGE 等）

### Task 24: 集成测试
- 完整流程的端到端测试

---

**注意：** Task 11 及以后的任务涉及 Windows GUI 操作和广联达平台交互，需要在目标 Windows 环境下进行开发和测试，并需要准备相应的图像模板。
