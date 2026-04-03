# Coding Standards

## Python Style Guide

### Formatting
- 들여쓰기: 4 spaces (탭 사용 금지)
- 최대 줄 길이: 88자 (ruff 기본값)
- import 순서: stdlib → third-party → local (isort 규칙)

### Naming Conventions
- 변수/함수: snake_case
- 클래스: PascalCase
- 상수: UPPER_SNAKE_CASE
- private: _leading_underscore

### Type Hints
- 모든 함수 시그니처에 type hints 작성
- 복잡한 타입은 `typing` 모듈 활용
- 반환값이 없는 함수는 `-> None` 명시

### Functions
- 함수는 한 가지 일만 수행
- 함수 길이: 최대 50줄 권장
- 매개변수: 최대 5개 권장, 초과 시 dataclass나 dict 사용

### Error Handling
- bare `except` 사용 금지
- 구체적인 예외 타입 명시
- 사용자 입력/외부 API 경계에서만 예외 처리

### Documentation
- 공개 함수/클래스에 Google style docstring 작성
- 복잡한 로직에만 인라인 주석 추가
- 자명한 코드에는 주석 불필요
