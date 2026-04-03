# Portfolio Project

## Overview
개인 포트폴리오 및 학습 여정을 담는 프로젝트입니다.

## Tech Stack
- Language: Python
- 패키지 관리: pip / uv
- 린터/포매터: ruff
- 테스트: pytest

## Project Structure
```
portfolio/
├── CLAUDE.md              # 프로젝트 규칙과 컨텍스트 (이 파일)
├── CLAUDE.local.md        # 개인 설정 오버라이드 (git 무시)
├── .claude/
│   ├── settings.json      # 권한 + 모델 설정
│   ├── rules/             # 코딩/테스트 표준
│   ├── commands/          # 재사용 워크플로우
│   └── skills/            # 자동 로드 전문 지식
├── src/                   # 소스 코드
├── tests/                 # 테스트 코드
└── docs/                  # 문서
```

## Development Guidelines

### Code Style
- Python 3.10+ 문법 사용
- ruff를 통한 포매팅 및 린팅
- Type hints 적극 활용
- Docstring은 Google style 사용

### Git Conventions
- 커밋 메시지: 한국어 또는 영어, 간결하게 작성
- 브랜치 네이밍: `feature/`, `fix/`, `docs/` 접두사 사용
- PR 생성 시 변경 사항 요약 포함

### Testing
- 모든 새 기능에 대해 테스트 작성
- `pytest` 사용, 테스트 파일은 `tests/` 디렉토리에 배치
- 커버리지 목표: 80% 이상

### Dependencies
- 새 패키지 추가 시 반드시 requirements.txt 또는 pyproject.toml에 명시
- 보안 취약점이 있는 패키지 사용 금지

## Important Notes
- `.env` 파일이나 시크릿을 절대 커밋하지 않기
- `CLAUDE.local.md`는 개인 설정용이므로 git에 커밋하지 않기
- `.claude/rules/`의 규칙을 항상 준수할 것
