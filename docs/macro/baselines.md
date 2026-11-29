# 통계적 기준선·전파 경로·시나리오 가정 경로 (`macro/baselines.py`)

## 기능(What)

`ObservationStore`에 쌓인 실제 시계열로 대시보드·시나리오 탭의 세 묶음을 만든다. LLM을 쓰지 않고, 값은 모두 관측값이거나 그 값의 단순 계산이다.

| 함수 | 내용 | 웹에서 대체하는 예시 |
| --- | --- | --- |
| `build_targets(obs, as_of, configs=None, selections=None)` | 전망 대상별 현재 값과 **통계적 기준선** 확률(1·3·6·12개월), 과거 구간 워크포워드 성적 | `mock.ts`의 `targets`(미국 금리, 원/달러) |
| `build_transmission(obs, as_of, meeting_dates)` | 최근 기준금리 변경 뒤 기준금리 → 시장금리 → 대출금리 → 가계대출 → 주택가격 → 소비 지표의 실제 변화 | `transmissionChains` |
| `build_scenarios(obs, as_of, meeting_dates)` | 현재 실제 기준금리에서 출발하는 시나리오별 **가정 경로**와 과거 같은 종류 결정 뒤 실제 자산 움직임 | `scenarios[].ratePath`, `assetImpacts` |
| `build(obs, as_of, meeting_dates, configs=None, selections=None)` | 위 셋을 `{"targets", "transmission", "scenarios"}`로 묶는다 | |

대상은 `TARGETS`에 정의한다.

| id | 지표 | 종류 | 보합 폭 | 비고 |
| --- | --- | --- | --- | --- |
| `BOK` | `KR_BASE_RATE` | 정책금리 | 0 | 전망 모형(순서형 로짓)이 따로 있다. 기준선은 그 모형과 견줄 비교용(`modelCovered: true`) |
| `FED` | `FED_UPPER` | 정책금리 | 0 | 목표 범위 상단 |
| `USDKRW` | `USDKRW` | 가격 | ±1.5% | |
| `KTB3Y` | `KR_KTB3Y` | 가격(금리) | ±10bp | 웹 `targets`에는 없는 추가 대상(`core: false`) |
| `KOSPI` | `KR_KOSPI` | 가격 | ±3% | 추가 대상(`core: false`) |

## 왜 필요한지(Why)

대시보드·시나리오 탭이 주황(일부 예시)이던 이유는 한국은행 금리 외의 전망 대상, 금리 경로, 전파 경로, 자산 영향이 손으로 쓴 예시였기 때문이다. 환율이나 미국 금리를 예측하는 모형은 없다. 없는 모형을 흉내 내 숫자를 지어내는 대신 다음으로 바꿨다.

- 확률은 "과거에 같은 길이 기간 동안 실제로 얼마나 오르내렸나"를 센 경험 빈도로 내고, **기준선**임을 필드(`isBaseline`)와 문구로 밝힌다.
- 그 기준선이 과거에 얼마나 맞았는지를 무변화·무작위 기준과 나란히 싣는다. 기준선이 더 못하면 못하다고 그대로 싣는다.
- 전파 경로와 자산 영향은 해석 없이 실제 변화만 싣는다. 금리 경로는 가정이라고 표시한다.

## 계산 규칙

### 기준선 확률

- **달력 격자** `grid`: 관측값을 하루 단위로 편다. 주말·휴일은 직전 값을 쓰되, 관측 간격 허용치(일간 10일, 월간 45일)보다 오래된 값은 쓰지 않는다.
- **기간**: `H_DAYS = {"1M": 30, "3M": 91, "6M": 182, "12M": 365}`(달력 일수).
- **구간 분류** `classify`: 기준일 값에서 h일 뒤 값까지의 변화가 보합 폭을 **넘으면** 상승·하락, 아니면 보합. 확률 벡터 순서는 `LABELS = (down, hold, up)`.
- **경험 빈도** `Engine.probs(t)`: 시점 t에 이미 끝난 구간(시작일 + h ≤ t)만 센다. 끝난 구간이 250개(`MIN_SAMPLES`) 미만이면 확률을 내지 않는다. 0% 확률을 피하려고 구간마다 가상 표본 1건을 더한다.
- **창 길이** `window`: 최근 며칠 동안 시작한 구간만 셀지(일). `None`은 전체 기간. 가격 대상의 기본값은 1,825일(5년).
- **조건** `cond`(정책금리): `dir`은 "직전 변경이 인상이었던 날"과 "인하였던 날"을 따로 센다(직전 결정 조건부 전이 빈도). `dir_recent`는 직전 변경이 182일 이내인지도 나눈다. 같은 상태의 표본이 적을수록 전체 빈도 쪽으로 당긴다(가상 표본 180일). 상태는 그날까지의 값으로만 정한다.
- **분포**(가격 대상): 같은 표본의 변화율 10%·50%·90% 분위와, 그 분위를 현재 값에 적용한 수준(`levelP10` 등).
- **정책금리의 요약과 독립 사례 수**: 확률(`horizons`)은 같은 상태 구간의 비율을 전체 빈도 쪽으로 당긴 값이라 실제로 센 비율과 다르다. 그래서 한 줄 요약(`headline`)은 **실제로 센 비율**(`detail.share`)로 쓰고 "기준선 확률은 이 비율을 보정한 값"이라고 적는다. 지금 상태의 끝난 구간이 하나도 없으면 전체 과거 구간의 빈도를 쓴다고 적는다. `detail`에는 표본 범위 안의 금리 변경 횟수(`changes`)와 방향 전환 횟수(`turns`, 인상 뒤 인하·인하 뒤 인상)를 함께 싣는다(`policy_events`). 하루 간격 구간은 수백 개여도 겹치므로 독립 사례는 이 횟수에 가깝다. 예: 운영 자료에서 미국 금리의 "직전 변경이 인상" 상태 3개월 구간 917개 가운데 인하로 끝난 91개는 인상→인하 전환 1회에서 나온 것이다.

### 워크포워드 채점 `walk_forward`

과거를 7일 간격으로 거슬러 올라가며, 각 시점에서 **그때까지 끝난 구간만으로** 확률을 내고 h일 뒤 실제 결과로 채점한다. 지표는 RPS(순서가 있는 3구간 점수, 0이 완벽)와 Brier다. 같은 시점들에 대해 두 기준을 함께 낸다.

- 무변화 기준: 보합 100%.
- 무작위 기준: 세 구간 1/3씩.

`beatsNoChange`·`beatsUniform`이 `false`면 기준선이 그 기준보다 못한 것이고, `verdict` 문장에도 "못한 기간"으로 나온다.

### 점수로 고른 설정의 표시 `selection`

자기개선 루프는 전체 이력의 워크포워드 RPS가 가장 좋은 설정을 고른다([`learning.md`](learning.md)). 그렇게 승격된 설정의 `score`는 같은 전체 이력 점수이므로, 과거 시점에서는 알 수 없던 선택이 점수에 들어간다(설정 선택을 통한 미래 정보 누설). 순수한 표본 외 점수가 아니다.

- `selections`(`learning.active_selections(db)`)에 그 대상이 있으면 대상마다 `selection: {selectedOn, status, scoreAfter, note}`를 싣는다. 기본 설정으로 도는 대상은 `selection: null`이다.
- `scoreAfter`는 **선택일 이후에 낸 예측 시점만**의 점수다(`{기간: {n, from, to, rps, rpsNoChange, rpsUniform}}`). 그 예측의 결과가 확정돼야 하므로 선택 직후에는 모두 `null`이고, 12개월 기간은 1년 뒤에야 채워진다.
- 선택된 대상이 하나라도 있으면 `caveats`에 대상 이름과 함께 같은 주의를 더한다.
- 시점마다 그때의 운영 설정을 쓰는 중첩 워크포워드는 구현하지 않았다. 설정 이력이 짧아(아직 승격 0회) 쓸 자료가 없기 때문이다.

### 전파 경로

- 기준금리 일별 값에서 값이 바뀐 날을 변경일로 본다. 같은 방향 변경이 이어진 구간의 첫 변경일을 `cycle.start`로 낸다.
- **변경 전 값**: 변경일 전에 끝난 마지막 기간의 값. **변경 뒤 값**: 일간 지표는 변경일 이후 최신값, 월·분기 지표는 변경일 **뒤에 시작한** 기간의 최신값. 변경이 있었던 달은 변경 전후가 섞여 있어 쓰지 않는다.
- 변경 뒤 값이 아직 없으면 변화를 내지 않고 `status: "no_data_after"`로 둔다.
- 변화 표기: 금리는 bp, 잔액·지수는 %, 소비자심리지수는 포인트 차이(`p`).
- 지표의 주기 `cycle`: 일간이면 `D`, 아니면 기간 표기로 가른다(`cycle_of`). `YYYYQn` 분기 `Q`, `YYYY-MM` 월 `M`, `YYYY` 연 `A`, 그 밖의 날짜 표기는 주 `W`.

### 시나리오

- 금리 경로는 `views.SCENARIO_META`의 월별 bp 정의를 현재 실제 기준금리에 더한 것이다. `isAssumption: true`, `pathMethod: "assumption"`.
- 자산 영향은 `realviews.after_decisions`(과거 결정 전날 종가 → 20거래일 뒤)를 그대로 쓴다. Base=동결, Hawkish=인상, Dovish=인하 사례의 중앙값이고, 중앙값이 ±0.5%(금리는 ±5bp) 안이면 `flat`이다. Crisis는 견줄 사례가 부족해 `null`이다.
- 시나리오 **확률**은 여기서 만들지 않는다(`views.scenarios`, 계산은 `forecast.project_scenarios`). 다만 그 값이 "모형의 값 그대로"가 아니므로 계산식을 `probMethod`에 싣는다: 동결 지속·추가 인상·인하 전환 확률 = **다음 회의** 결정(동결·인상·인하)의 모형 확률 × (1 − 금융 불안 확률), 금융 불안 확률은 조건 충족 개수로 고르는 규칙값(`crisisByCount`: 0개 0.05, 1개 0.20, 2개 이상 0.60. `forecast.CRISIS_PROB_BY_COUNT`·`CRISIS_PROB_MULTI`를 그대로 읽는다). 3개월 확률이 아니다. 예: 다음 회의 동결 61%·인상 39%, 금융 불안 20%이면 동결 지속 61 × 0.8 = 48.8%, 추가 인상 39 × 0.8 = 31.2%.
- 자산 영향 항목마다 그 시세의 출처 기관(`source`)을 싣는다.

## Output

아래는 2026-11-26까지의 자료(로컬 DB 사본)로 계산한 실제 결과에서 일부만 추린 것이다.

```json
{"targets": {"asOf": "2026-11-29", "isBaseline": true,
   "targets": [{"id": "USDKRW", "name": "원/달러 환율", "core": true, "modelCovered": false, "isBaseline": true,
                "config": {"window": 1825, "cond": "none"}, "version": "baseline:USDKRW@w1825",
                "current": "1,343.9원", "currentValue": 1343.9, "unit": "원", "period": "2026-11-26", "source": "한국은행 ECOS",
                "horizons": {"3M": {"down": 26, "hold": 24, "up": 50}},
                "detail": {"3M": {"days": 91, "n": 1825, "nIndependent": 20, "median": 1.46, "p10": -5.56, "p90": 6.4}},
                "score": {"3M": {"n": 299, "nIndependent": 23, "rps": 0.2518, "rpsNoChange": 0.3779, "rpsUniform": 0.2371,
                                 "beatsNoChange": true, "beatsUniform": false}},
                "verdict": "과거 워크포워드 채점(RPS): 무변화 기준보다 나은 기간 1M·3M·6M·12M, 못한 기간 없음. …",
                "confidence": null, "signal": "stable", "outcomeRule": "…"}]},
 "transmission": {"lastChange": {"date": "2026-11-26", "label": "hike", "bp": 25, "from": 3.0, "to": 3.25},
   "cycle": {"start": "2026-07-16", "changes": 3, "totalBp": 75},
   "sinceCycleStart": {"since": "2026-07-16", "stages": [{"key": "lending", "label": "대출금리", "indicators": [
       {"id": "KR_LOAN_RATE_HH", "before": {"value": 4.5, "period": "2026-06"}, "latest": {"value": 5.02, "period": "2026-10"},
        "change": 52.0, "unit": "bp", "move": "up", "status": "ok", "source": "한국은행 ECOS"}]}]}},
 "scenarios": {"currentRate": {"value": 3.25, "period": "2026-11-26", "source": "한국은행 ECOS"},
   "scenarios": [{"id": "HAWKISH", "ratePath": [3.25, 3.5, 3.5, 3.5, 3.75], "isAssumption": true}],
   "probMethod": {"formula": "동결 지속·추가 인상·인하 전환 확률 = 다음 회의 결정(동결·인상·인하)의 모형 확률 × (1 − 금융 불안 확률). …",
                  "crisisByCount": {"none": 0.05, "one": 0.2, "multi": 0.6}, "note": "금융 불안 확률은 조건 충족 개수로 고르는 규칙값입니다(…). …"},
   "assetImpacts": [{"id": "KR_KOSPI", "source": "한국은행 ECOS",
                     "impacts": {"HAWKISH": {"decision": "hike", "n": 12, "median": -2.05, "move": "down"}, "CRISIS": null}}]}}
```

- 값마다 `period`(기준 시점)와 `source`(기관 이름)를 붙인다. `source_url`은 내보내지 않는다.
- `horizons`는 웹 `ForecastTarget.horizons`와 같은 모양(정수 %, 합 100)이다. 표본이 부족한 기간은 `null`.
- 정책금리 대상의 `detail`은 `{days, n, nState, state, share, changes, turns}`다. `share`는 지금과 같은 상태였던 구간의 실제 비율(소수 %, 보정 전)이고, 그런 구간이 없으면 `null`이다. `headlineHorizon`은 `headline`이 어느 기간의 요약인지다(보통 `3M`).
- `confidence`는 항상 `null`이다. 기준선은 신뢰도 점수를 만들지 않으며, 대신 표본 수(`detail.n`, `nIndependent`)와 `score`를 본다.
- `signal`은 예측이 아니라 "최근 30일 움직임이 과거 분포에서 얼마나 큰가"(정책금리는 최근 91일 안에 변경이 있었나)이고, 규칙은 `signalRule`에 있다.
- 만들 수 없는 묶음은 `None`이다: 지표가 없거나 표본이 부족하면 `targets`, 기준금리 변경 이력이 없으면 `transmission`, 기준금리가 없으면 `scenarios`.
- 예외: 설정 형식이 틀리면 `normalize`가 `ValueError`를 낸다. `build_targets`에 넘긴 설정이 깨졌으면 그 대상만 기본 설정으로 낸다.

## 사용 예시

```python
from macro import baselines, learning, meetings
from macro.store import ObservationStore
dates = [m["meeting_date"] for m in meetings.DocStore(db).meetings(end="2026-11-29")]
extra = baselines.build(ObservationStore(db), "2026-11-29", dates, configs=learning.active_configs(db),
                        selections=learning.active_selections(db))
```

화면 묶음에 붙일 때는 `realviews.build`가 돌려주는 dict에 위 세 키를 더한다(`realviews`가 이 모듈을 불러올 때는 함수 안에서 불러온다. 이 모듈이 `realviews`를 불러오기 때문이다).

2026-11-26까지의 자료(로컬 DB 사본)로 계산한 예: 원/달러 3개월 기준선은 상승 50%·보합 24%·하락 26%이고, 과거 워크포워드 RPS는 0.2518로 무변화 기준(0.3779)보다 낫지만 무작위 기준(0.2371)보다는 못하다. 미국 정책금리 12개월 기준선은 무변화 기준보다도 못하다(0.5026 대 0.4751).

## 한계

- 경험 빈도는 "과거 분포가 이어진다"는 가정일 뿐이다. 지표·뉴스를 보고 판단하지 않는다. 위 예처럼 긴 기간에서는 무작위 기준보다 못한 경우가 많고, 화면에 그대로 나온다.
- 하루 간격으로 센 구간은 서로 겹친다. 12개월 구간의 독립 표본은 자료 7년에 5개 안팎이다(`nIndependent`).
- 자료가 2020년부터라 그 뒤의 금리 급등·급락기 한 번을 본 분포다.
- 워크포워드는 현재 저장된 값으로 계산한다. 시세·정책금리는 사후 수정이 거의 없지만, 발표 시점의 값과 다를 수 있다.
- 미국 정책금리는 목표 범위 상단만 수집한다. 범위로 보이려면 하단(`FED_LOWER`, FRED `DFEDTARL`)을 카탈로그에 추가해야 한다. 추가되면 `current`가 `3.75~4.00%`처럼 나온다.
- 전파 경로는 변경 전후의 값 비교다. 같은 기간의 다른 요인을 구분하지 않으므로 기준금리 변경의 효과라고 말할 수 없다.
- 설정(창 길이·조건)의 선택과 교체는 [`learning.md`](learning.md)의 자기개선 루프가 맡는다. 승격된 설정의 워크포워드 점수는 표본 외 점수가 아니다(위 "점수로 고른 설정의 표시").
- `changes`·`turns`는 표본 범위(창) 안에서만 센다. 창이 시작되기 전의 방향은 모르는 것으로 보므로, 창 안의 첫 변경은 전환으로 세지 않는다.

## 관련 문서

- [`realviews.md`](realviews.md): 같은 화면 묶음의 세계·자산시장·가계·스트레스
- [`learning.md`](learning.md): 기준선 예측의 기록·채점과 설정 승격
- [`model-backtest.md`](model-backtest.md): 한국은행 금리 모형과 RPS
