# Run Tests

프로젝트 테스트를 실행합니다.

## Steps
1. `pytest tests/ -v --tb=short`로 전체 테스트 실행
2. 실패한 테스트가 있으면 원인 분석
3. 커버리지 리포트 생성: `pytest --cov=src tests/`
4. 결과 요약 출력

## Output
- 전체 테스트 수 / 성공 / 실패 / 스킵
- 실패한 테스트의 원인과 수정 제안
- 커버리지 퍼센티지
