# Code Review

현재 변경사항을 리뷰합니다.

## Steps
1. `git diff`로 변경사항 확인
2. 코딩 표준(`.claude/rules/coding-standards.md`) 준수 여부 검사
3. 테스트 표준(`.claude/rules/testing-standards.md`) 준수 여부 검사
4. 보안 취약점 확인 (하드코딩된 시크릿, SQL injection 등)
5. 성능 이슈 확인
6. 개선 제안 제공

## Output Format
각 파일별로:
- **파일명**: 변경 요약
- **이슈**: 발견된 문제 (심각도: high/medium/low)
- **제안**: 개선 방안
