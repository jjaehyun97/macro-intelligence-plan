# 실데이터 화면 묶음 (`macro/realviews.py`)

## 기능(What)

`ObservationStore`에 쌓인 실제 지표로 화면용 묶음을 만든다. 화면 묶음(`GET /v1/dashboard/KR`, 정적 스냅샷)의 `real` 키로 나간다. 이 모듈이 직접 만드는 묶음 4개에, 다른 모듈이 만든 묶음 4개를 `build`가 합친다. API는 여기에 저장된 진단과 자기개선 요약을 더해 모두 10개 키를 내보낸다.

| 키 | 만드는 곳 | 내용 | 쓰는 탭 |
| --- | --- | --- | --- |
| `world` | `realviews.world` | 10개 경제권의 정책금리(12개월 변화·마지막 변경), 물가, 성장률, 실업률, 경기선행지수 | 전세계 전망·리포트 |
| `markets` | `realviews.markets` | 18개 자산의 현재값·기간별 변화·추이, 과거 금통위 결정 뒤 20거래일의 움직임 | 자산시장 영향 |
| `household` | `realviews.household` | 가계 지표 13개(값·1년 전 대비·표준점수·단계), 규칙으로 판정한 행동 패턴 3개 | 가계·개인 행동 진단 |
| `stress` | `realviews.stress` | 국내 6개·대외 3개 지표의 표준점수와 가중치 | 정책 진단·제언, 국가 요약 띠 |
| `sectors` | `sectors.build` ([sectors.md](sectors.md)) | 직업군 10개와 비교 기준 1개의 공식 통계 사실 카드, 기준금리 ±0.25%p에 대한 공식을 밝힌 단순 계산 | 직업군·산업 |
| `targets` | `baselines.build_targets` ([baselines.md](baselines.md)) | 한국·미국 정책금리, 원/달러, 국고채 3년, 코스피의 통계적 기준선 확률(1·3·6·12개월)과 과거 구간 채점 | 대시보드 대상 카드 |
| `transmission` | `baselines.build_transmission` | 최근 기준금리 변경 뒤 시장금리 → 대출금리 → 가계대출 → 주택가격 → 소비의 실제 변화 | 정책 전파 경로 |
| `scenarios` | `baselines.build_scenarios` | 현재 기준금리에서 출발하는 시나리오별 가정 금리 경로, 과거 같은 종류 결정 뒤의 자산 움직임 | 시나리오 |
| `diagnosis` | `diagnosis.DiagnosisStore.latest` ([diagnosis.md](diagnosis.md)) | 저장된 정책 진단(LLM 작성, 수치 검증 통과분). `api.real_bundle`이 붙인다 | 정책 진단·제언 |
| `learning` | `learning.build_learning` ([learning.md](learning.md)) | 자기개선 루프 요약: 운영 버전, 최근 주기, 실시간 채점, 승격 판정 사유. `api.real_bundle`이 붙인다 | 신뢰도 검증 |

모든 수치는 관측값이거나 그 값으로 한 단순 계산(전년 대비, 표준점수, 기간 수익률, 중앙값, 경험 빈도, 공식을 밝힌 한 줄 계산)이다. 모형이 없는 대상의 전망은 만들지 않는다. `targets`의 확률은 전망 모형이 아니라 통계적 기준선이고, 묶음과 대상마다 `isBaseline: true`로 표시한다.

화면 묶음의 최상위에도 `targets`(한국은행 금리 모형 카드 배열)와 `scenarios`(모형 확률이 붙은 4시나리오 배열)가 있다. `real.targets`·`real.scenarios`와 이름만 같고 모양과 뜻이 다르다. 웹은 둘을 섞지 않는다.

## 왜 필요한지(Why)

전세계·자산시장·가계 탭은 손으로 쓴 예시 수치(다른 나라의 금리 확률, 시나리오별 기대수익률, "20~30대 주담대 비중 41%" 등)를 보여 주고 있었다. 저장소에는 ECOS·FRED·BIS·ECB·OECD·World Bank 등에서 받은 지표가 100개 넘게 쌓여 있었지만 화면과 연결돼 있지 않았다. 모형이 없는 항목(다른 나라의 금리 전망, 자산 기대수익률)은 지어내지 않고, 있는 사실로 바꿔 보여 주기 위해 만들었다.

## 계산 규칙

- **기간 비교**: `pct_change`·`diff`는 "N일 전 이전의 마지막 값"과 비교한다. 그 값이 관측 간격에 맞춘 허용 오차(일간 10일, 월간 45일, 분기 100일, 연간 200일)보다 오래됐으면 `None`. 1년 전 값이 없는데 2년 전 값과 비교하는 일을 막는다.
- **표준점수** `zscore`: 마지막 값이 직전 최대 120개 값의 평균에서 몇 표준편차 떨어졌는지. 표본 12개 미만이거나 변동이 없으면 `None`.
- **정책 기조**: 최근 12개월 정책금리 변화가 +25bp 이상이면 `tightening`, −25bp 이하면 `easing`, 그 사이는 `neutral`. 실제 변화의 부호일 뿐 전망이 아니다.
- **월간 자산**(구리): 주간 변화는 내지 않고 1·3개월은 1·3개 시점 전과 비교한다.
- **결정 뒤 움직임** `after_decisions`: 기준금리가 바뀐 날을 인상·인하로, 회의일에 그대로면 동결로 본다(`decisions`). 결정 전날 종가에서 20거래일 뒤까지의 변화를 결정 종류별로 모아 중앙값·오른 비율·범위·사례 수를 낸다. 사례 3회 미만이면 통계를 내지 않는다. 자산마다 그 시세의 출처 기관(`source`)을 싣는다.
- **단계** `level_of`: 표준점수가 나쁜 방향으로 0.75σ 이상이면 주의, 1.5σ 이상이면 경고. 나쁜 방향이 없는 지표(투자자예탁금)는 항상 안정.
- **행동 패턴** `patterns`: `PATTERNS`의 기준(예: 주택가격전망 CSI 110 이상)을 지금 지표가 채웠는지 센다. 2개 이상이면서 전체에서 1개 이하만 빠지면 경고, 1개 이상이면 주의. 기준 문구·현재 값·충족 여부를 결과에 함께 싣는다.
- **스트레스** `stress`: 지표가 빠지면 남은 지표로 가중치를 다시 나눈다. 점수 계산은 웹의 `lib/policy.ts` `stressIndex`가 한다.

## Output

`build(obs, as_of, meeting_dates=(), configs=None, selections=None)` → `{"world", "markets", "household", "stress", "sectors", "targets", "transmission", "scenarios"}`. 만들 수 없는 부분은 `None`이고, 그 탭은 웹에서 예시 화면으로 남는다.

- `configs`는 기준선 설정 `{대상 id: {window, cond}}`다. API는 자기개선 루프가 등록한 운영 설정(`learning.active_configs(db)`)을 넘긴다. 없으면 기본 설정이다. `selections`는 점수로 고른 설정의 선택 정보 `{대상 id: {selectedOn, status}}`(`learning.active_selections(db)`)이고 `baselines.build_targets`로 그대로 넘긴다.
- 나중에 더한 네 묶음(`sectors`·`targets`·`transmission`·`scenarios`)은 하나가 만들다 실패해도 그 키만 `None`이 되고 나머지는 그대로 나간다(`_part`). 실패 사유는 예외 종류만 경고 로그에 남긴다.
- `diagnosis`·`learning`은 `build`가 아니라 `api.real_bundle`(정적 스냅샷은 `export._real`)이 붙인다. 진단이 없거나 학습 주기가 한 번도 돌지 않았으면 `null`이다.

아래는 기존 네 묶음의 예다. 새 묶음의 모양은 "새 묶음의 모양" 절에 있다.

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
- API는 같은 날·같은 예측이고 그 사이 새 관측값이 없으면 묶음을 다시 계산하지 않는다(`api.real_bundle`의 캐시, 열쇠에 `api.observation_stamp`). 매시 수집([ops-hourly.md](ops-hourly.md))이 새 값을 넣으면 다음 조회 때 다시 만든다. 기존 네 묶음의 계산이 실패하면 `real`은 `null`이다.
- 예외: 회의일 문자열이 날짜가 아니면 `ValueError`. 지표 값이 숫자가 아닌 행은 건너뛴다.
- 크기: 2026-11-29 운영 응답에서 `real`은 약 142KB(그중 `sectors` 63KB, `targets` 18KB), 화면 묶음 전체는 약 212KB(gzip 57KB)다. 새 키를 더하기 전의 정적 스냅샷은 111KB였다.

## 새 묶음의 모양

값은 2026-11-29 운영 응답 그대로다. `period`는 `YYYY-MM-DD`·`YYYY-MM`·`YYYYQn`·`YYYY` 중 하나다.

### `sectors` (직업군·산업별 금리 노출)

```json
{"asOf": "2026-11-29",
 "baseRate": {"value": 3.25, "unit": "%", "period": "2026-11-27", "source": "한국은행 ECOS"},
 "scenarios": [{"id": "cut25", "label": "기준금리 0.25%p 인하", "deltaPp": -0.25},
               {"id": "hold", "label": "동결", "deltaPp": 0.0},
               {"id": "hike25", "label": "기준금리 0.25%p 인상", "deltaPp": 0.25}],
 "assumption": "기준금리 변화폭만큼 대출·예금 금리가 바뀌고, 그 금리가 잔액 전체에 바로 적용된다고 가정한 계산입니다. …",
 "groups": [{"id": "construction", "name": "건설·부동산 개발", "classes": ["F 건설업", "L 부동산업"],
             "basis": "건설사는 F(건설업), 시행사·중개업은 L(부동산업)로 분류된다. …",
             "headline": "interestToSales.F",
             "facts": [{"id": "KR_INDLOAN_F", "label": "건설업 대출금 잔액", "stat": "예금취급기관 산업별대출금(한국은행)",
                        "kind": "level", "value": 100.4, "unit": "조원", "period": "2026Q2", "source": "한국은행 ECOS",
                        "change": {"kind": "pct", "value": -3.43, "from": "2025Q2"}, "formula": null}],
             "calcs": [{"id": "loanInterest.KR_INDLOAN_F", "label": "건설업 대출금 연 이자비용 변화", "unit": "억원",
                        "mode": "delta", "formula": "대출금 잔액 × 금리 변화폭",
                        "inputs": [{"id": "KR_INDLOAN_F", "label": "건설업 대출금 잔액", "value": 100.4, "unit": "조원",
                                    "period": "2026Q2", "source": "한국은행 ECOS"}],
                        "byScenario": {"cut25": -2510.0, "hold": 0.0, "hike25": 2510.0}}]}],
 "baseline": {"id": "all", "name": "전산업·전체 가구(비교 기준)", "…": "groups 의 원소와 같은 모양"},
 "note": "사실 카드는 각 기관이 발표한 통계이고, 변화율은 그 값으로 계산했습니다. …"}
```

- `groups`는 10개이고 순서가 고정이다: `bank`, `securities`, `construction`, `smallbiz`, `exporter`, `importer`, `startup`, `public`, `freelancer`, `retiree`(웹 `occupations`의 id와 같다).
- `facts[].kind`가 `level`이면 `change.kind`는 `pct`(1년 전 대비 %), `ratio`면 `pp`(1년 전 대비 %p)다. 자료가 없으면 `value`·`unit`·`period`·`source`·`change`가 `null`이다. 운영 응답에서는 사실 카드 124개가 모두 찼다.
- `calcs[].mode`가 `delta`면 `byScenario`는 지금 대비 변화분(`hold`는 0), `level`이면 그 시나리오에서의 값이다. 입력이 없거나 입력의 기준 시점이 서로 다르면 `byScenario`는 `null`이다.
- `headline`은 대표로 보여 줄 계산의 `id`다. 그 계산을 못 냈으면 `null`이고, `bank`·`securities`는 계산이 없어 항상 `null`이다.
- 예대금리차의 `id`만 지표 ID가 아니다(`KR_LOAN_RATE_STOCK-KR_DEPOSIT_RATE_STOCK`). 그 밖의 `facts[].id`는 `GET /v1/indicators/{id}/series`로 추이를 받을 수 있다.

### `targets` (통계적 기준선)

```json
{"asOf": "2026-11-29", "isBaseline": true, "horizonDays": {"1M": 30, "3M": 91, "6M": 182, "12M": 365},
 "rule": {"minSamples": 250, "smoothing": 1.0, "shrinkDays": 180, "recentDays": 182, "scoreStepDays": 7},
 "method": "통계적 기준선입니다. …", "scoreMethod": "워크포워드 채점: …", "caveats": ["…"],
 "targets": [{"id": "USDKRW", "name": "원/달러 환율", "indicator": "USDKRW", "kind": "price", "core": true,
              "modelCovered": false, "isBaseline": true, "method": "empirical_frequency",
              "config": {"window": 1825, "cond": "none"}, "version": "baseline:USDKRW@w1825",
              "current": "1,342.7원", "currentValue": 1342.7, "unit": "원", "period": "2026-11-27", "source": "한국은행 ECOS",
              "currentNote": "매매기준율 · 2026-11-27 기준",
              "labels": {"down": "하락(원화 강세)", "hold": "보합", "up": "상승(원화 약세)"},
              "shortLabels": {"down": "하락", "hold": "보합", "up": "상승"},
              "horizons": {"1M": {"down": 22, "hold": 47, "up": 31}, "3M": {"down": 26, "hold": 24, "up": 50},
                           "6M": {"down": 24, "hold": 17, "up": 59}, "12M": {"down": 12, "hold": 17, "up": 71}},
              "detail": {"3M": {"days": 91, "n": 1825, "nIndependent": 20, "changeUnit": "%", "p10": -5.56, "median": 1.44,
                                "p90": 6.4, "levelP10": 1267.9847, "levelMedian": 1362.0241, "levelP90": 1428.6613}},
              "score": {"3M": {"n": 299, "from": "2020-12-11", "to": "2026-08-28", "nIndependent": 23, "rps": 0.253,
                               "brier": 0.696, "outcomeShare": {"down": 23.4, "hold": 24.4, "up": 52.2},
                               "rpsNoChange": 0.3779, "brierNoChange": 1.5117, "skillVsNoChange": 0.3307, "beatsNoChange": true,
                               "rpsUniform": 0.2371, "brierUniform": 0.6667, "skillVsUniform": -0.067, "beatsUniform": false}},
              "verdict": "과거 워크포워드 채점(RPS): 무변화 기준보다 나은 기간 1M·3M·6M·12M, 못한 기간 없음. …",
              "confidence": null, "weeklyChange": {"label": "상승 확률", "horizon": "3M", "deltaPp": -0.3},
              "signal": "stable", "signalRule": "최근 30일 변화가 과거 30일 변화 분포의 10~90% 범위 밖이면 주의, …",
              "headline": "과거 3개월 구간에서 1.5% 넘게 오른 비율 50%, 내린 비율 26%, 그 사이 24%였습니다(통계적 기준선, 전망 모형 아님).",
              "outcomeRule": "기준일 값과 기간 말(달력 30·91·182·365일 뒤, …) 값을 비교합니다. …"}]}
```

- 대상은 `BOK`, `FED`, `USDKRW`, `KTB3Y`, `KOSPI` 순서다. `core`가 `true`인 것은 앞의 셋이다. `BOK`만 `modelCovered: true`(전망 모형이 따로 있고, 여기 값은 그 모형과 견줄 기준선)다.
- `horizons`·`detail`·`score`의 키는 `1M`·`3M`·`6M`·`12M`이고, 표본이 모자란 기간은 값이 `null`이다. `horizons`의 세 값은 합이 100인 정수 %다.
- `detail`은 `kind`에 따라 모양이 다르다. `price`는 위 예와 같고, `policy`는 `{"days": 91, "n": 2433, "nState": 917, "state": "직전 변경이 인상"}`이다.
- `confidence`는 항상 `null`이다. 기준선은 신뢰도 점수를 만들지 않는다. 화면은 `score`(무변화·무작위 기준 대비 성적)와 `verdict`를 보여 준다. 운영 값에서 원/달러 3·6·12개월은 무작위 기준보다 못하고, 그대로 `beatsUniform: false`로 나간다.
- `FED`의 `current`는 목표 범위 하단(`FED_LOWER`)을 같은 날 값으로 가지고 있을 때 `"3.75~4.00%"`처럼 범위로 적는다. `currentValue`는 상단 값이다.

### `transmission` (금리 전파 경로)

```json
{"asOf": "2026-11-29", "order": ["policy", "market", "lending", "credit", "housing", "consumption"],
 "lastChange": {"date": "2026-11-26", "label": "hike", "bp": 25, "from": 3.0, "to": 3.25},
 "cycle": {"start": "2026-07-16", "label": "hike", "changes": 3, "totalBp": 75, "from": 2.5, "to": 3.25},
 "decisions": [{"date": "2026-07-16", "label": "hike"}, {"date": "2026-10-22", "label": "hold"}],
 "sinceLastChange": {"since": "2026-11-26", "stages": [{"key": "lending", "label": "대출금리", "indicators": [
     {"id": "KR_LOAN_RATE_HH", "name": "가계대출 금리(신규)", "mode": "bp", "unit": "bp", "cycle": "M", "source": "한국은행 ECOS",
      "before": {"value": 5.02, "period": "2026-10"}, "latest": null, "change": null, "move": null, "status": "no_data_after"}]}]},
 "sinceCycleStart": {"since": "2026-07-16", "stages": [{"key": "lending", "label": "대출금리", "indicators": [
     {"id": "KR_LOAN_RATE_HH", "name": "가계대출 금리(신규)", "mode": "bp", "unit": "bp", "cycle": "M", "source": "한국은행 ECOS",
      "before": {"value": 4.5, "period": "2026-06"}, "latest": {"value": 5.02, "period": "2026-10"},
      "change": 52.0, "move": "up", "status": "ok"}]}]},
 "rule": "변경 전 값은 변경일 전에 끝난 마지막 기간의 값입니다. …", "note": "각 지표의 발표값을 변경 전후로 비교한 사실입니다. …"}
```

- 기준금리 변경 이력이 없으면 묶음 전체가 `null`이다. 같은 방향 변경이 한 번뿐이면 `sinceCycleStart`가 `null`이다.
- `change`의 단위는 `unit`(`bp`·`%`·`p`)이다. `before`·`latest`의 `value`는 지표 원래 단위의 값이고 단위는 싣지 않는다(금리는 %, 잔액은 십억원, 지수는 지수).
- `status`: `ok`(변화 있음), `no_data_after`(변경 뒤 값이 아직 발표되지 않음), `no_before`(변경 전 값 없음). `ok`가 아니면 `change`·`move`가 `null`이다. 2026-11-26 인상 뒤로는 일간 지표 4개만 `ok`이고 월·분기 지표 8개는 `no_data_after`다.

### `scenarios` (시나리오 가정 경로와 과거 자산 움직임)

```json
{"asOf": "2026-11-29", "currentRate": {"value": 3.25, "unit": "%", "period": "2026-11-27", "source": "한국은행 ECOS"},
 "scenarios": [{"id": "HAWKISH", "name": "Hawkish", "ko": "추가 인상",
                "ratePath": [3.25, 3.5, 3.5, 3.5, 3.75, 3.75, 3.75, 3.75, 3.75, 3.75, 3.75, 3.75, 3.75],
                "stepsBp": [25, 0, 0, 25, 0, 0, 0, 0, 0, 0, 0, 0], "isAssumption": true, "pathMethod": "assumption",
                "decision": "hike", "assumption": "1개월 뒤 +25bp, 4개월 뒤 +25bp (정의된 가정, 모형 예측 아님)"}],
 "assetImpacts": [{"id": "KR_KOSPI", "name": "코스피", "mode": "pct", "unit": "%", "from": "2020-01",
                   "impacts": {"BASE": {"decision": "hold", "n": 31, "median": 1.18, "upShare": 74, "move": "up"},
                               "HAWKISH": {"decision": "hike", "n": 12, "median": -2.05, "upShare": 33, "move": "down"},
                               "DOVISH": {"decision": "cut", "n": 6, "median": 2.65, "upShare": 50, "move": "up"},
                               "CRISIS": null}}],
 "impactDays": 20, "impactRule": {"flatBandPct": 0.5, "flatBandBp": 5.0, "minN": 3}, "note": "금리 경로는 시나리오 정의에 따른 가정이며 예측이 아닙니다. …"}
```

- `scenarios`는 `BASE`·`HAWKISH`·`DOVISH`·`CRISIS` 순서다. `ratePath`는 지금 값 + 12개월(13점)이고 `stepsBp`는 달마다의 변화(12개)다. 경로는 정의된 가정이다(`isAssumption`). 시나리오 확률은 여기 없고 최상위 `scenarios[].prob`(한국은행 금리 모형)에 있다.
- `assetImpacts`는 코스피·코스닥·원/달러·국고채 3년 4개다. `CRISIS`는 견줄 과거 사례가 없어 항상 `null`이고, 사례가 3회 미만인 결정도 `null`이다. `median`의 단위는 `unit`(`%` 또는 `bp`)이다.

### `learning` (자기개선 요약)

```json
{"asOf": "2026-11-29", "cycles": 1, "firstCycle": "2026-11-29",
 "models": [{"key": "BOK_ORD_LOGIT", "name": "한국은행 기준금리 순서형 로짓", "version": "ord_logit@loo-n47", "status": "seed",
             "since": "2026-11-29", "versions": 1, "promotions": 0, "rollbacks": 0,
             "lastDecision": {"date": "2026-11-29", "action": "hold",
                              "reason": "현 모형이 보지 못한 회의가 1회로 4회보다 적다(금통위는 연 8회)",
                              "candidate": "ord_logit@learn-n48-20261129",
                              "metrics": {"nTrain": 48, "nOos": 1, "championRps": 0.0817, "challengerRps": 0.0835,
                                          "improvement": -0.0222, "tStat": 0.0, "probShift": 0.0266,
                                          "walkForwardN": 24, "walkForwardRps": 0.0892}}}],
 "lastCycle": {"date": "2026-11-29", "recorded": 20, "scored": 1, "waiting": 0, "bokPending": 0,
               "promoted": [], "rolledBack": [], "errors": []},
 "scored": {"n": 1, "byTarget": {"BOK_RATE": {"n": 1, "rps": 0.1697, "rpsNoChange": 0.5, "rpsUniform": 0.2778}},
            "baseline": {"n": 0, "rps": null, "rpsNoChange": null, "rpsUniform": null},
            "bok": {"n": 1, "rps": 0.1697, "rpsNoChange": 0.5, "rpsUniform": 0.2778}},
 "trend": [{"date": "2026-11-29", "recorded": 20, "scored": 1, "totalScored": 1, "liveRps": null, "liveRpsNoChange": null,
            "bokLiveRps": 0.1697, "bokWalkForwardRps": 0.0892, "baselineWalkForwardRps": 0.274}],
 "lastPromotion": null,
 "nextScoring": {"baselineDue": "2026-12-27", "open": 20, "bokMeeting": null, "note": "기준선 예측은 기한 날의 값이 수집되면 채점합니다. …"},
 "rule": {"bokMinTrain": 24, "bokMinOos": 4, "bokMargin": 0.05, "baselineMargin": 0.02, "baselineMinOrigins": 52,
          "baselineMinBlocks": 4, "minT": 2.0, "maxProbShift": 0.25},
 "limits": ["금통위는 연 8회라 한국은행 모형은 1년에 8건만 새로 채점됩니다. …"], "note": "점수는 RPS(0이 완벽, 낮을수록 좋음)입니다. …"}
```

- `models`는 6개다: `BOK_ORD_LOGIT`과 `BASELINE:BOK`·`BASELINE:FED`·`BASELINE:USDKRW`·`BASELINE:KTB3Y`·`BASELINE:KOSPI`. `status`는 `seed`(처음 등록)·`promoted`(승격)·`rollback`(되돌림)이다.
- `lastDecision.metrics`의 키는 모형 종류에 따라 다르다(한국은행 모형과 기준선이 다르고, 판단을 미룬 경우 일부만 있다). 화면은 `action`과 `reason`을 쓰고, `metrics`는 있는 키만 읽는다.
- `trend`는 주기마다 한 줄이며 최근 60주기까지다. `liveRps`는 기록해 둔 기준선 예측을 실제 결과로 채점한 누적 평균이고, 첫 기한(2026-12-27)이 오기 전에는 `null`이다.
- 2026-11-29 첫 주기: 예측 20건 기록, 한국은행 모형의 2026-11-26 회의 예측 1건 채점(RPS 0.1697, 무변화 기준 0.5), 승격 0건.

## 사용 예시

```python
from macro import realviews, meetings
from macro.store import ObservationStore
dates = [m["meeting_date"] for m in meetings.DocStore(db).meetings()]
real = realviews.build(ObservationStore(db), "2026-11-29", dates)

# API 와 같은 묶음(운영 기준선 설정 + 진단 + 자기개선 요약)
from macro import api, diagnosis, learning
real = api.build_real(db, "2026-11-29")
real = {**real, "diagnosis": diagnosis.DiagnosisStore(db).latest("2026-11-29"),
        "learning": learning.build_learning(db, "2026-11-29")}
```

## 한계

- 국가별로 가진 지표가 다르다. 일본·중국·인도네시아·베트남의 물가·성장률은 World Bank 연간 통계(전년도 값)라 최신 월간 값이 아니다. 화면에 기준 연도를 함께 적는다.
- 결정 뒤 움직임은 2020년 이후 사례만 있다(인상 12회, 동결 31회, 인하 6회). 같은 기간의 다른 요인을 구분하지 않으므로 인과가 아니다.
- 단계·패턴의 기준값은 이 서비스가 정한 것이다. 공식 기준이 아니다.
- 20~30대 대출 비중, 변동금리 비중처럼 수집하지 않는 통계는 싣지 않는다.
- `sectors`의 값은 원자료 그대로라 크게 움직이는 것이 있다. 2026-11-29 값에서 제조업 이자보상비율은 2,987.78%(1년 전 대비 +2,597.75%p), 수출금액은 1,210.5억 달러(2026-09, 전년 대비 +83.68%)다. 수출금액은 월별 계열을 따로 받아 2025-09 659억 → 2026-03 874억 → 2026-06 1,020억 → 2026-09 1,211억 달러로 이어지는 것을 확인했고, 이자보상비율은 같은 분기 매출액영업이익률 23.99% ÷ 금융비용대매출액 0.80% × 100 = 2,999%와 반올림 범위에서 맞는다. 자릿수 오류가 아니라 발표값이다.
- `transmission`의 `before`·`latest` 값에는 단위가 없다. 화면은 `change`와 `unit`을 쓰고, 수준을 보여 주려면 지표 목록(`GET /v1/indicators`)의 단위를 찾아야 한다.
- 새 묶음 때문에 응답이 111KB에서 212KB로 늘었다. 웹은 gzip으로 받는다(57KB).
- `learning`의 판정 사유 문장은 반올림한 숫자를 쓴다. `BASELINE:BOK`의 사유가 "지금 확률이 25%p 바뀐다(한도 25%p)"로 나오는데, 실제 값은 25.16%p로 한도를 조금 넘는다(`metrics.probShift` 0.2516).

## 테스트

`macro/tests/test_macro_realviews.py`(기간 비교 허용 오차, 표준점수 표본 부족, 기조 분류, 월간 자산, 결정 분류, 사례 수 미달, 단계·패턴 규칙, 가중치 재배분, `source_url` 비노출, 새 묶음 합치기, 기준선 설정 전달, 새 묶음 하나가 실패해도 나머지가 나가는지). API 쪽 연결은 `macro/tests/test_macro_api.py`(새 키와 자기개선 요약, 새 관측값이 들어오면 캐시를 다시 만드는지, 일일 실행 뒤 작업의 순서와 실패 격리).

## 관련 문서

- 직업군·산업: [`sectors.md`](sectors.md), 기준선·전파 경로·시나리오: [`baselines.md`](baselines.md), 자기개선: [`learning.md`](learning.md)
- 진단 생성: [`diagnosis.md`](diagnosis.md)
- 매시 수집: [`ops-hourly.md`](ops-hourly.md)
- 웹 표시: [`../macro-intelligence-demo/live-data.md`](../macro-intelligence-demo/live-data.md)
