# autom-agent-playground

autom AI 직원(개발자) **자율 작업 테스트용** 공개 저장소입니다.
작은 계산기 모듈과 pytest 테스트가 들어 있어, 에이전트가 코드를 수정하고
`pytest`로 스스로 검증하는 흐름을 실습할 수 있습니다.

## 구조
- `calculator.py` — 계산기 함수 (add, subtract)
- `tests/test_calculator.py` — pytest 테스트
- `requirements.txt` — 개발 의존성 (pytest)

## 테스트 실행
```bash
pip install -r requirements.txt
pytest -q
```

## 에이전트에게 시켜볼 만한 작업 예시
- "calculator.py에 multiply, divide 함수를 추가하고 테스트도 작성해줘. divide는 0으로 나누면 ValueError."
- "타입 힌트를 전체에 추가하고 README에 사용 예시 섹션을 넣어줘."
