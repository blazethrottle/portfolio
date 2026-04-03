# Git Workflow

이 프로젝트의 Git 워크플로우 전문 지식입니다.

## Branch Strategy
- `main`: 안정된 릴리스 브랜치
- `feature/*`: 새 기능 개발
- `fix/*`: 버그 수정
- `docs/*`: 문서 작업

## Commit Message Format
```
<type>: <간결한 설명>

<선택적 본문 - 왜 이 변경이 필요한지>
```

### Types
- feat: 새 기능 추가
- fix: 버그 수정
- refactor: 리팩토링
- docs: 문서 변경
- test: 테스트 추가/수정
- chore: 빌드, 설정 등 기타 변경

## PR Checklist
- [ ] 테스트 통과
- [ ] 린팅 통과
- [ ] 문서 업데이트 (필요 시)
- [ ] 변경사항 요약 작성
