# Testing Standards

## Test Framework
- pytest 사용
- 테스트 파일: `tests/` 디렉토리에 배치
- 파일 네이밍: `test_<module_name>.py`
- 함수 네이밍: `test_<기능_설명>()`

## Test Structure
- Arrange-Act-Assert (AAA) 패턴 사용
- 각 테스트는 독립적이고 격리되어야 함
- fixture는 `conftest.py`에 공통 정의

## Test Coverage
- 새 기능: 반드시 테스트 동반
- 버그 수정: 해당 버그를 재현하는 테스트 먼저 작성
- 커버리지 목표: 80% 이상

## Test Categories
- Unit tests: 개별 함수/클래스 테스트
- Integration tests: 모듈 간 상호작용 테스트
- `@pytest.mark.slow`로 느린 테스트 마킹

## What NOT to Test
- 외부 라이브러리의 내부 동작
- 단순 getter/setter
- 프레임워크 자체 기능
