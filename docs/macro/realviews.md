# 실데이터 화면 묶음 (`macro/realviews.py`)

## 기능(What)

`ObservationStore`에 쌓인 실제 지표로 화면용 묶음 4개를 만든다. 화면 묶음(`GET /v1/dashboard/KR`, 정적 스냅샷)의 `real` 키로 나간다.

| 키 | 내용 | 쓰는 탭 |
| --- | --- | --- |
| `world` | 10개 경제권의 정책금리(12개월 변화·마지막 변경), 물가, 성장률, 실업률, 경기선행지수 | 전세계 전망·리포트 |
| `markets` | 18개 자산의 현재값·기간별 변화·추이, 과거 금통위 결정 뒤 20거래일의 움직임 | 자산시장 영향 |
| `household` | 가계 지표 13개(값·1년 전 대비·표준점수·단계), 규칙으로 판정한 행동 패턴 3개 | 가계·개인 행동 진단 |
| `stress` | 국내 6개·대외 3개 지표의 표준점수와 가중치 | 정책 진단·제언, 국가 요약 띠 |

모든 수치는 관측값이거나 그 값으로 한 단순 계산(전년 대비, 표준점수, 기간 수익률, 중앙값)이다. 전망·해석 문장은 만들지 않는다.

## 왜 필요한지(Why)

전세계·자산시장·가계 탭은 손으로 쓴 예시 수치(다른 나라의 금리 확률, 시나리오별 기대수익률, "20~30대 주담대 비중 41%" 등)를 보여 주고 있었다. 저장소에는 ECOS·FRED·BIS·ECB·OECD·World Bank 등에서 받은 지표가 100개 넘게 쌓여 있었지만 화면과 연결돼 있지 않았다. 모형이 없는 항목(다른 나라의 금리 전망, 자산 기대수익률)은 지어내지 않고, 있는 사실로 바꿔 보여 주기 위해 만들었다.

## 계산 규칙

- **기간 비교**: `pct_change`·`diff`는 "N일 전 이전의 마지막 값"과 비교한다. 그 값이 관측 간격에 맞춘 허용 오차(일간 10일, 월간 45일, 분기 100일, 연간 200일)보다 오래됐으면 `None`. 1년 전 값이 없는데 2년 전 값과 비교하는 일을 막는다.
- **표준점수** `zscore`: 마지막 값이 직전 최대 120개 값의 평균에서 몇 표준편차 떨어졌는지. 표본 12개 미만이거나 변동이 없으면 `None`.
- **정책 기조**: 최근 12개월 정책금리 변화가 +25bp 이상이면 `tightening`, −25bp 이하면 `easing`, 그 사이는 `neutral`. 실제 변화의 부호일 뿐 전망이 아니다.
- **월간 자산**(구리): 주간 변화는 내지 않고 1·3개월은 1·3개 시점 전과 비교한다.
- **결정 뒤 움직임** `after_decisions`: 기준금리가 바뀐 날을 인상·인하로, 회의일에 그대로면 동결로 본다(`decisions`). 결정 전날 종가에서 20거래일 뒤까지의 변화를 결정 종류별로 모아 중앙값·오른 비율·범위·사례 수를 낸다. 사례 3회 미만이면 통계를 내지 않는다.
- **단계** `level_of`: 표준점수가 나쁜 방향으로 0.75σ 이상이면 주의, 1.5σ 이상이면 경고. 나쁜 방향이 없는 지표(투자자예탁금)는 항상 안정.
- **행동 패턴** `patterns`: `PATTERNS`의 기준(예: 주택가격전망 CSI 110 이상)을 지금 지표가 채웠는지 센다. 2개 이상이면서 전체에서 1개 이하만 빠지면 경고, 1개 이상이면 주의. 기준 문구·현재 값·충족 여부를 결과에 함께 싣는다.
- **스트레스** `stress`: 지표가 빠지면 남은 지표로 가중치를 다시 나눈다. 점수 계산은 웹의 `lib/policy.ts` `stressIndex`가 한다.

## Output

`build(obs, as_of, meeting_dates)` → `{"world", "markets", "household", "stress"}`. 만들 수 없는 부분은 `None`이고, 그 탭은 웹에서 예시 화면으로 남는다.

```json
{"world": {"asOf": "2026-11-29", "stanceCount": {"tightening": 4, "neutral": 2, "easing": 3},
           "countries": [{"code": "KR", "name": "한국",
                          "policyRate": {"value": 3.25, "unit": "%", "period": "2026-11-26", "source": "한국은행 ECOS",
                                         "change12mBp": 75, "stance": "tightening", "lastChange": {"period": "2026-11-26", "bp": 25}},
                          "inflation": {"value": 2.82, "unit": "%", "period": "2026-10", "source": "한국은행 ECOS"}}]},
 "markets": {"assets": [{"id": "KR_KOSPI", "cls": "equity", "mode": "pct", "value": 4915.68,
                         "change": {"w1": 0.94, "m1": -18.24, "m3": -27.59, "y1": 23.3}, "series": []}],
             "afterDecision": {"days": 20, "assets": [{"id": "KR_KOSPI",
                               "byDecision": {"hike": {"n": 12, "median": -2.05, "upShare": 33, "min": -9.64, "max": 9.44}}}]}}}
```

- 값마다 `period`(기준 시점)와 `source`(기관 이름)를 붙인다. 저장소의 `source_url`은 내보내지 않는다(ECOS 주소에는 인증키가 들어 있다).
- API는 같은 날·같은 예측이면 묶음을 다시 계산하지 않는다(`api.real_bundle`의 캐시). 계산이 실패하면 `real`은 `null`이다.
- 예외: 회의일 문자열이 날짜가 아니면 `ValueError`. 지표 값이 숫자가 아닌 행은 건너뛴다.

## 사용 예시

```python
from macro import realviews, meetings
from macro.store import ObservationStore
dates = [m["meeting_date"] for m in meetings.DocStore(db).meetings()]
real = realviews.build(ObservationStore(db), "2026-11-29", dates)
```

## 한계

- 국가별로 가진 지표가 다르다. 일본·중국·인도네시아·베트남의 물가·성장률은 World Bank 연간 통계(전년도 값)라 최신 월간 값이 아니다. 화면에 기준 연도를 함께 적는다.
- 결정 뒤 움직임은 2020년 이후 사례만 있다(인상 12회, 동결 31회, 인하 6회). 같은 기간의 다른 요인을 구분하지 않으므로 인과가 아니다.
- 단계·패턴의 기준값은 이 서비스가 정한 것이다. 공식 기준이 아니다.
- 20~30대 대출 비중, 변동금리 비중처럼 수집하지 않는 통계는 싣지 않는다.

## 테스트

`macro/tests/test_macro_realviews.py`(기간 비교 허용 오차, 표준점수 표본 부족, 기조 분류, 월간 자산, 결정 분류, 사례 수 미달, 단계·패턴 규칙, 가중치 재배분, `source_url` 비노출).

## 관련 문서

- 진단 생성: [`diagnosis.md`](diagnosis.md)
- 웹 표시: [`../macro-intelligence-demo/live-data.md`](../macro-intelligence-demo/live-data.md)
