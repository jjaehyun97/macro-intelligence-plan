# 분석 파이프라인: 회의·의결문 → 연산 → 피처 → 신호

저장된 관측값(`observations`)을 6대 에이전트의 입력과 신호로 바꾸는 중간 단계다. 대상 모듈은 `macro/meetings.py`, `macro/analytics.py`, `macro/features.py`, `macro/rules.py`. (tasks 3.1~3.3, 1.4, 5.1~5.2, 6.3)

```text
collect.py → observations ─┐
meetings.py → meetings, documents ─┤→ features.py (as-of T) → rules.py 또는 agents.py → forecast.py
                 analytics.py (순수 연산) ─┘
```

## `macro/meetings.py` — 금통위 일정·의결문·결과 판정

### 기능

- 한국은행 "통화정책방향 결정회의 일정 및 자료" 페이지에서 연도별 회의일과 의결문 PDF 주소를 읽는다(`fetch_year`, `parse_meetings`).
- 의결문 PDF를 받아 텍스트로 바꿔 저장한다(`pdf_text`, `sync`).
- 기준금리 일별 값으로 회의 결과를 판정한다(`outcome`).

### 왜 필요한가

- 백테스트는 "언제 회의가 있었고 결과가 무엇이었나"가 있어야 채점할 수 있다.
- 결과를 의결문 문구가 아니라 **ECOS 기준금리 값의 변화**로 판정해, 해석 여지를 없앤다(정답 정의서). 회의 전날 값과 다음 날 값을 비교하므로 적용일이 당일이든 익일이든 결과가 같다.
- 중앙은행 에이전트는 직전 의결문을 읽어야 기조를 판단할 수 있다.

### 출력

| 대상 | 내용 |
| --- | --- |
| `meetings` 테이블 | `meeting_date`, `bank`, `statement_url` |
| `documents` 테이블 | 의결문 원문(`doc_id = BOK_STMT_YYYYMMDD`, `sha256`, `source_url`). UPDATE·DELETE 차단 |
| `documents_fts` | FTS5 검색 색인 |
| `outcome()` | `{meeting_date, label: cut|hold|hike, change_bp, rate_before, rate_after}` 또는 `None`(아직 미확정) |
| `DocStore.latest_before(as_of)` | as_of **이전** 문서만(당일 제외). 회의 당일 의결문이 예측 입력에 섞이지 않는다 |
| `DocStore.search(query, as_of)` | FTS5 검색. 사용자 입력은 낱말만 남겨 구문 주입을 막는다 |

```bash
python -m macro.meetings --from 2021    # 2026-11-25 실행: 회의 48건, 의결문 47건 저장
```

### 안전장치

- PDF 주소는 `bok.or.kr`의 `/fileSrc/` 경로만 허용한다(외부 주소·경로 조작 거부).
- 미래 회의와 이미 받은 의결문은 다시 받지 않는다. 요청 사이에 1초를 쉰다.
- 의결문 본문은 데이터로만 다룬다.

## `macro/analytics.py` — 결정론 연산

### 기능과 출력

| 함수 | 반환 |
| --- | --- |
| `shift_period(period, n)` | 월(`YYYY-MM`)·분기(`YYYYQn`) period 이동 |
| `pct_change`, `diff` | 변화율(%)·차이 |
| `yoy`, `mom`, `yoy_diff` | 전년동기비, 전기비, 전년 동기 대비 차이 |
| `zscore(value, history, min_n)` | 표준점수 |
| `trend`, `acceleration` | 방향(`up|down|flat`), 2차 차분 |
| `surprise(actual, consensus, std)` | 컨센서스 대비 서프라이즈 |
| `model_surprise(values)` | 컨센서스가 없을 때: 마지막 변화폭 ÷ 이전 변화폭의 표준편차 |

### 왜 필요한가

수치 계산을 LLM에 맡기면 틀린 숫자가 근거에 섞인다. 계산은 전부 여기서 하고 LLM은 결과만 읽는다.

계산할 수 없는 경우(결측, 기간 부족, 0 나누기, 분산 0)는 예외 대신 `None`을 돌려준다. 호출 쪽은 `None`인 피처를 만들지 않으므로 없는 값이 지어지지 않는다. `yoy`는 같은 표기의 1년 전 period만 쓰므로 월·분기 값이 섞이지 않는다.

## `macro/features.py` — Feature 생성기

### 기능

`build(store, as_of)`가 시점 `as_of`에 공개돼 있던 값만으로 에이전트별 입력 지표를 만든다.

### 출력

```python
{"as_of": "2026-11-25",
 "features": {"inflation": [{"id": "KR_CPI.yoy", "label": "소비자물가 전년동기비", "value": 2.41, "unit": "%", "as_of": "2026-10"}, ...],
              "growth": [...], "labor": [...], "financial": [...], "global": [...], "centralbank": [...]},
 "crisis_conditions": {"vix_ge_30_last_5d": False, "usdkrw_daily_move_ge_2pct_last_5d": False, "short_spread_z_ge_2_5": False},
 "warnings": [...],
 "inputs": {"KR_CPI": {"period": "2026-10", "vintage": "2026-11-05", "source": "ecos:revised_fallback", "n": 82}, ...}}
```

- `inputs`는 피처에 쓰인 지표의 최신 period와 vintage다. 스냅샷의 입력 해시에 들어간다.
- Crisis 조건 세 가지: VIX 5거래일 최고 ≥ 30, 원/달러 일간 변동 ≥ 2%, CD 91일 스프레드 1년 Z-score ≥ 2.5. 이력이 모자라면 `None`(판정 불가)이다.

### 왜 필요한가

백테스트에서 회의 전날(T-1)을 `as_of`로 주면, 그 뒤에 발표된 지표는 자동으로 빠진다. Live 예측과 백테스트가 같은 함수를 쓰므로 두 경로의 계산이 어긋나지 않는다.

## `macro/rules.py` — 규칙 기반 신호 (RuleBasedProvider)

### 기능

피처만으로 `AgentSignal`을 만든다. 구성요소마다 `clip((값 − 중심) / 폭) × 부호`로 −1~+1 점수를 내고, 가중 평균이 에이전트 점수다. 점수가 ±0.1 안이면 `NEUTRAL`이다.

### 왜 필요한가

1. LLM이 없거나 죽어도 파이프라인이 끝까지 돈다.
2. 백테스트의 주 성적에 쓴다. LLM은 과거 금리 결정을 학습했을 수 있어, 과거 회차를 LLM으로 채점하면 성적이 부풀 수 있다(기억 누수). 과거 회차는 이 경로로 채점하고 LLM 경로는 따로 보고한다(tasks 7.3a).

### 출력

`agents.run_agent`와 같은 필드(`agent, direction, strength, trend, key_drivers, rationale, abstain, warnings`)에 `score`가 더해진다. 쓸 구성요소가 하나도 없으면 `abstain: true`다.

### 한계

`COMPONENTS`의 중심·폭·가중치는 데이터로 적합한 값이 아니라 사전에 정한 값이다. 정하는 사람이 과거 흐름을 알고 있으므로 사후 편향이 섞였을 수 있다. 백테스트 보고서에 이 점을 적는다.

## 테스트

```bash
python -m pytest tests/test_macro_meetings.py tests/test_macro_analytics.py tests/test_macro_features.py -q
```
