# Python Best Practices

이 프로젝트에서 Python 코드 작성 시 자동으로 적용되는 전문 지식입니다.

## Project Patterns

### Module Structure
```python
"""모듈 설명."""

from __future__ import annotations

import stdlib_module
from typing import TYPE_CHECKING

import third_party_module

from local_module import something

if TYPE_CHECKING:
    from typing import Any
```

### Exception Handling Pattern
```python
class ProjectError(Exception):
    """프로젝트 기본 예외."""

class ValidationError(ProjectError):
    """입력 검증 실패."""
```

### Configuration Pattern
```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class Config:
    """불변 설정 객체."""
    debug: bool = False
    log_level: str = "INFO"
```

## Anti-Patterns to Avoid
- `from module import *` 사용 금지
- mutable default arguments 사용 금지 (`def f(x=[])`)
- global 변수 사용 최소화
- 깊은 중첩(3단계 이상) 회피 → early return 패턴 사용
