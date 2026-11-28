# 정책 진단 생성과 수치 검증 (`macro/diagnosis.py`)

## 기능(What)

실제 지표·한국은행 의결문·정부 발표 제목을 LLM에 주고 정책 진단(국면, 요약, 원인, 정책과 지표의 맞물림, 주체별 대응 방향)을 쓰게 한 뒤, 문장 속 수치를 원자료와 대조해 통과한 것만 저장한다. 화면 묶음의 `real.diagnosis`로 나간다.

## 왜 필요한지(Why)

"정책 진단·제언" 탭의 진단·원인·처방·중앙은행 연설은 손으로 쓴 예시였고 수치가 실제와 어긋났다(금리를 옛 3.00%로 서술). 실제 지표로 진단을 쓰려면 LLM이 필요한데, LLM은 수치를 지어낼 수 있다. 그래서 "인용한 수치가 원자료에 있는지"를 코드로 검사하는 단계를 두었다. 평가 문장 자체는 사실로 검증할 수 없으므로 화면에 "모형 의견"으로 표시한다.

## 흐름

1. `facts(real, record)`: `realviews.build` 결과와 예측 기록에서 사실 목록을 만든다. 항목은 `{id, label, value, unit, period}`. 예: `rate.KR`, `inflation.KR`, `hh.mortgageRate`, `z.KR_EXPORTS`, `mkt.KR_KOSPI.m3`, `prob.hold`.
2. `build_prompt`: 사실 목록, 의결문 발췌(결정·향후 방향), 최근 30일 정책 발표 제목(P1..)을 넣는다.
3. `generate`: LLM을 부르고 `validate`로 검증한다. 실패하면 오류 내용을 붙여 한 번 더 요청한다(총 2회).
4. `DiagnosisStore.save`: 날짜별 1건으로 저장한다. 같은 날 다시 만들면 새 것으로 바꾼다.

일일 실행과 "지금 새로 조회"가 예측 뒤에 `api.write_diagnosis`를 부른다. 진단이 실패해도 예측 결과는 그대로 나가고, 이전 진단이 남는다. 실패 사유는 로그에 남긴다(검증 규칙 이름과 문제의 수치만, 응답 본문은 남기지 않는다).

## 검증 규칙 (`validate`)

- 근거로 든 fact id는 사실 목록에 있어야 한다. 정책 인용 번호(P1..)도 목록에 있어야 한다.
- 문장의 숫자는 fact 값과 같아야 한다. 소수 자리는 문장에 쓴 만큼만 맞춘다(`_same`). 정수로 뭉개 쓴 값("14%"로 쓴 14.1%)은 인정하지 않는다. 값이 100 이상이면 정수 반올림을 허용한다(4915.68 → 4916).
- 지표 이름·기준 시점·의결문·정책 제목에 실제로 나온 숫자("12개월", "2026", 의결문의 "3.00%")는 그대로 쓸 수 있다.
- 문장의 숫자가 가리키는 fact는 근거 목록에 자동으로 더한다. 근거가 하나도 없는 항목은 버린다.
- 대상(`who`)은 가계·기업·정부·한국은행·투자자 중 하나여야 한다.
- 규칙을 어긴 항목은 고치지 않고 버린다(`dropped`에 개수). 요약이 어기거나 원인이 하나도 남지 않으면 진단 전체를 버린다(`DiagnosisError`).

## Output

```json
{"asOf": "2026-11-29", "createdAt": "2026-11-28T22:20:11Z", "model": "…",
 "regime": "고성장·고물가·자산불균형", "headline": "…", "headlineEvidence": ["rate.KR"],
 "causes": [{"title": "…", "body": "…", "evidence": ["ind.KR_EXPORTS", "growth.KR"]}],
 "assessments": [{"title": "…", "body": "…", "evidence": ["rate.KR"],
                  "policies": [{"title": "시장상황점검회의 개최", "url": "https://www.moef.go.kr/…", "date": "2026-11-27", "source": "기획재정부"}]}],
 "prescriptions": [{"who": "가계", "action": "…", "why": "…", "evidence": ["hh.mortgageRate"]}],
 "facts": [{"id": "rate.KR", "label": "한국 정책금리", "value": 3.25, "unit": "%", "period": "2026-11-26"}],
 "dropped": 1, "note": "실제 지표와 발표 자료를 근거로 언어모형이 쓴 의견입니다. …"}
```

- `facts`에는 진단이 실제로 인용한 사실만 담는다. 진단을 쓴 시점의 값이므로, 이후 지표가 바뀌어도 문장과 근거 수치가 어긋나지 않는다.
- 테이블 `diagnoses(as_of PK, created_at, model, payload)`.
- LLM이 없으면(`llm is None`) 만들지 않는다. 저장된 진단이 없으면 `real.diagnosis`는 `null`이고 화면은 "아직 만들어지지 않았습니다"라고 적는다.

## 사용 예시

```python
from macro import api
api.write_diagnosis(db, record, llm, model, "2026-11-29")   # 성공하면 True
```

## 한계

- 검증하는 것은 수치와 근거 id다. "인상이 적절했다" 같은 평가의 옳고 그름은 검증하지 않는다.
- 수치가 없는 문장은 근거 id만 맞으면 통과한다. 근거와 무관한 주장이 섞일 수 있다.
- LLM 호출이 40초쯤 걸리고 예측 직후에는 더 느리다. 그래서 진단용 호출은 제한 시간을 180초로 두고(`api.DIAGNOSIS_TIMEOUT`), 호출 실패는 한 번 더 시도한다(`api.DIAGNOSIS_TRIES`). 그래도 실패하거나 검증에서 떨어지면 그날 진단은 갱신되지 않고 이전 진단이 남는다.
- 정책 발표는 제목만 준다. 본문 내용에 대한 서술은 제목에서 추론한 것이다.
- 한국어로만 만든다.

## 테스트

`macro/tests/test_macro_diagnosis.py`(정상 응답, 지어낸 수치·없는 근거·형식 오류 항목 탈락, 요약 실패 시 전체 거부, 수치 일치 규칙, 재시도, 사실 목록, 저장, API 연결과 실패 시 이전 진단 유지).

## 관련 문서

- 사실의 출처: [`realviews.md`](realviews.md)
- 정책 발표 수집: [`policyfeed.md`](policyfeed.md)
