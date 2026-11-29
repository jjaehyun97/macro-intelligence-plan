# 대시보드·시나리오·시뮬레이션·질의응답의 실데이터 화면

대상 소스(`macro-intelligence-demo/src`)

| 파일 | 역할 |
| --- | --- |
| `lib/liveTargets.ts` | `real` 묶음의 새 블록 4개(targets, transmission, scenarios, learning) 파서와 타입 |
| `components/RealDashboardParts.tsx` | 대시보드의 기준선 대상 카드·상세, 모형과 기준선 비교, 자기개선 현황 카드(`LearningCard`), `useRealMore` 훅 |
| `components/RealScenarioParts.tsx` | 시나리오 탭의 실데이터 화면(가정 경로, 전파 경로, 과거 자산 움직임) |
| `lib/realAnswers.ts` | 질의응답 탭의 화면 내 답변을 실데이터로 대신하는 함수 |
| `components/Dashboard.tsx`, `Scenarios.tsx`, `Simulator.tsx`, `Ask.tsx` | 위 부품으로 가는 분기 |

관련 문서: [live-data.md](live-data.md)(실데이터 연결 계층), [qa.md](qa.md)(화면 내 답변기), `docs/macro/realviews.md`(서버가 만드는 묶음의 모양).

## 기능 (What)

한국(KR)을 보고 있고 서버가 `real` 묶음에 새 블록을 실어 주면, 세 탭과 질의응답의 예시 부분을 그 값으로 바꾼다.

- **대시보드**: 한국은행 기준금리는 전망 모형의 확률 그대로다(모형이 직접 예측하는 것은 다음 회의=1M 이고, 3M 이상은 가정 누적값이라고 화면에 적는다). 미국 금리·환율·국고채 3년·코스피는 예시 전망 대신 **통계적 기준선**(과거 같은 길이 구간의 빈도로 만든 값)과 그 과거 채점 결과를 그린다. 맨 아래에 자기개선 현황 카드를 둔다.
- **시나리오**: 금리 경로는 시나리오 정의에 따른 **가정 경로**, 전파 경로는 기준금리 변경 전후의 **실제 발표값 차이**, 자산 영향은 **과거 같은 결정 뒤 실제 움직임의 중앙값**으로 바꾼다.
- **시뮬레이션**: 금리 칸의 시작값을 실제 대출 금리 통계에서, 금리 경로를 가정 경로에서 가져온다. 계산은 그대로 사용자가 넣은 값으로 하는 단순 계산이다.
- **질의응답**: 서버 답변을 못 쓸 때 나오는 화면 내 답변을 실데이터로 답한다. 한국은행 금리 답변도 모형의 다음 회의 확률과 에이전트의 실제 판단 방향으로 다시 만든다.

블록이 없거나(서버가 그 블록을 못 만든 날, 서버 실패, 다른 나라) 검사에서 떨어지면 그 화면은 기존 예시 화면 그대로다.

## 왜 필요한지 (Why)

네 탭은 "일부 실데이터"(주황)였다. 실제인 것은 한국은행 확률과 시나리오 확률뿐이고, 나머지는 화면 시안용 예시였다.
모형이 없는 대상에 숫자를 지어낼 수는 없으므로, 그 자리를 사실(발표값, 시세, 과거 집계)이나 화면에 공식을 밝힌 계산으로 채운다.
그러면서 다음을 화면에 적는다.

- 기준선은 **기준선**이라고 적는다. 신뢰도 숫자는 만들지 않고, 과거 워크포워드 채점(RPS)과 무변화·무작위 기준 대비 판정을 보여 준다. 기준선이 무변화 기준보다 못한 기간도 숨기지 않는다.
- 금리 경로는 **가정**이라고 적는다.
- 시나리오 확률은 "모형의 값"이라고만 적지 않는다. **다음 회의 결정 확률 × (1 − 금융 불안 확률)** 이고 금융 불안 확률은 조건 충족 개수로 정한 규칙값(0개 5%, 1개 20%, 2개 이상 60%)이라고 식을 적는다. 3개월 확률이 아니다.
- 한국은행 대상의 `confidence` 는 예측 신뢰도가 아니라 신호 품질(판단을 낸 에이전트의 가중치 비중)이다. 실데이터 화면에서는 "신호 품질"이라고 적고 뜻을 한 줄 붙인다.
- 값마다 기준 시점과 출처 기관을 적는다.
- 예시 수치와 실제 수치를 한 화면에 섞지 않는다. 실데이터 화면에서는 예시 대상·예시 전파 경로·예시 자산 영향을 내린다.

## Output

### 파서 (`lib/liveTargets.ts`)

| 함수 | 입력 → 출력 |
| --- | --- |
| `parseRealMore(real)` | 서버 응답의 `real` 원본 → `RealMore = { targets, transmission, scenarios, learning }`(각각 `null` 가능) |
| `parseTargets` / `parseTransmission` / `parseScenarios` / `parseLearning` | 블록 하나 → 검사된 값 또는 `null` |
| `moreOf(real)` | 이미 검사된 `LiveReal` → `RealMore`(네 키만 꺼낸다). 묶음이 없으면 전부 `null` |
| `withRealPaths(scenarios, real)` | 시나리오 목록의 `ratePath` 만 가정 경로로 바꾼 새 배열(확률·이름·색은 그대로) |
| `realLoanRate(real, transmission)` | 가계 지표의 주택담보대출 금리(신규), 없으면 전파 경로의 같은 지표, 그것도 없으면 `null` |
| `scenarioProbText(rule, ko)` | 시나리오 확률의 계산식 문장(한국어·영어). 시나리오·대시보드·시뮬레이션·질의응답이 같은 문장을 쓴다. 규칙값(`RealScenarios.crisisRule`)을 못 받았으면 숫자 없이 식만 적는다 |

검사 규칙

- `isBaseline: true` 가 없는 기준선, `isAssumption: true` 가 없는 시나리오 경로는 받지 않는다.
- 기준선 확률은 정수 %이고 합이 100이어야 한다. 어긋난 기간은 `null`, 네 기간이 모두 `null` 인 대상은 뺀다.
- 채점의 `beatsNoChange`·`beatsUniform` 은 서버 값을 쓰지 않고 `rps < rpsNoChange`, `rps < rpsUniform` 으로 다시 정한다.
- 기준선의 `confidence` 는 읽지 않는다.
- 전파 경로의 지표는 변경 전 값·변경 뒤 값·변화가 모두 있을 때만 `ok` 다. 서버가 `ok` 라고 해도 값이 비면 `no_data_after` 나 `no_before` 로 바꾼다. 단계 순서는 `policy → market → lending → credit → housing → consumption` 로 고정한다.
- 마지막 변경의 방향과 변동폭 부호가 어긋나면 전파 경로 전체를 버린다.
- 시나리오 경로는 길이 13이고 첫 값이 `currentRate.value` 와 같아야 한다. 네 시나리오 중 하나라도 어긋나면 블록 전체가 `null` 이다. `stepsBp` 는 경로에서 다시 계산한다.
- 학습 현황의 `metrics`·`rule` 은 숫자 값만 남긴다. 오류 문구는 160자로 자른다.
- 학습 현황의 **건수**(`scored.n`, `bok.n`, `lastCycle.recorded`·`scored`·`waiting`·`bokPending`, 모형의 `versions`·`promotions`·`rollbacks`, 추이의 `recorded`·`scored`·`totalScored`)는 값이 없거나 형식이 틀리면 `0` 이 아니라 `null` 이다. 화면은 `–` 로 적고, "0건"·"아직 채점된 예측이 없습니다"는 서버가 실제로 0 을 줬을 때만 쓴다.
- 전파 경로 지표의 방향(`move`)은 서버 값을 쓰지 않고 변화(`change`)의 부호로 정한다. 자산 영향 통계는 방향과 중앙값의 부호가 어긋나면(`up` 인데 중앙값 ≤ 0, `down` 인데 ≥ 0) 버린다. `flat` 은 부호와 무관하다.
- 정책금리 기준선의 `detail` 에서 실제로 센 비율(`share`), 금리 변경 횟수(`changes`), 방향 전환 횟수(`turns`)를 받는다. 없으면 `null`. `headlineHorizon` 은 요약 문장이 어느 기간의 값인지다.
- `selection`(자기개선 루프가 점수로 고른 설정일 때만): 선택일(`selectedOn`)이 날짜 형식이어야 받는다. `scoreAfter` 는 선택일 뒤 시점만의 점수다.
- 시나리오 블록의 `probMethod.crisisByCount` 세 값이 모두 0~1 이어야 `crisisRule` 로 받는다. 자산 영향의 `source`(시세 출처 기관)를 받는다.

### 대시보드 (`RealDashboardParts.tsx`, `Dashboard.tsx`)

| 부품 | 내용 | `data-testid` |
| --- | --- | --- |
| `RealTargetGrid` | 한국은행(전망 모형) 카드 1개 + 기준선 카드. 모형 카드는 **다음 회의 모형 확률**과 현재 금리의 기준 시점·출처(기준선 묶음의 한국은행 항목에서)를, 기준선 카드는 값, 기준 시점, 출처, 3M 과거 빈도를 적는다 | `real-targets`, `model-card`, `model-card-ref`, `baseline-card` |
| `BaselinePanel` | 고른 기준선 대상의 기간별 빈도, 과거 채점 표(기준선·무변화·무작위 RPS와 판정), 과거 변화 분포, 한계. 요약 문장 앞에 그 문장의 기간(`3M 요약:`)을 붙인다. 정책금리는 실제로 센 비율과 독립 사례 수(금리 변경·방향 전환 횟수)를 따로 적는다. 점수로 고른 설정이면 전체 이력 점수가 표본 외 점수가 아니라는 것과 선택일 뒤 점수를 적는다 | `baseline-panel`, `baseline-score`, `baseline-verdict`, `baseline-headline`, `baseline-detail`, `baseline-selection` |
| `BaselineCompare` | 한국은행을 골랐을 때 전망 모형 확률과 기준선을 나란히 놓은 표. 모형 줄에 1M 이면 "다음 회의 예측", 그 밖이면 "가정 누적값"이라고 적고 서버의 `horizonMethod` 문장을 붙인다 | `baseline-compare`, `compare-horizon-method` |
| `LearningCard` | 학습 주기 수, 최근 주기의 기록·채점 수, 누적 채점 수, 점수 추이, 모형별 버전과 최근 판단·사유, 마지막 승격, 다음 채점, 승격 기준, 한계 | `learning-card`, `learning-trend`, `learning-model`, `learning-promotion`, `learning-limits` |

`Dashboard.tsx` 의 동작

- `real.targets` 가 있으면 대상 카드를 `RealTargetGrid` 로 그린다. 전망 모형 화면은 한국은행만 쓴다.
- 고른 대상이 기준선이면 `BaselinePanel`, 한국은행이면 기존 모형 화면 + `BaselineCompare` 를 그린다.
- 국고채 3년·코스피는 `App` 의 `targetId`(BOK/FED/USDKRW)에 없으므로 `Dashboard` 안의 상태(`extra`)로 기억한다.
- 고른 대상의 기준선이 검사에서 빠졌으면 예시가 아니라 한국은행 모형 화면으로 돌아간다.
- `real.learning` 이 있으면 맨 아래에 `LearningCard` 를 둔다.
- 시나리오 확률 카드의 시나리오 이름은 서버 정의(`real.scenarios`)가 있으면 그 이름을 쓴다.
- 한국·실데이터일 때(`useReal() !== null`) 모형 화면에서 바뀌는 것: "신뢰도" 대신 "신호 품질"과 그 뜻(`signal-quality-note`), 게이지 아래 `horizonMethod`(`horizon-method`), 현재 값의 기준 시점·출처(`model-current-ref`), 판정 기준은 서버의 `outcomeRule`(`outcome-rule`. 서버가 주지 않으면 줄을 내린다), 시나리오 확률 카드 제목에서 "(한국은행 3M)"을 빼고 계산식을 적는다(`dash-scenario-method`).

### 시나리오 (`RealScenarioParts.tsx`, `Scenarios.tsx`)

`Scenarios` 는 `real.scenarios` 가 있으면 `RealScenarios`, 없으면 기존 예시 화면(`ScenariosSample`)을 그린다.

- 맨 위에 시나리오 확률의 계산식(`scenario-prob-method`, `scenarioProbText`)
- 시나리오 카드 4개: 확률, 요약, **가정 경로** 설명, 가정 경로의 12개월 뒤 금리 (`real-scenario`)
- 금리 경로 그림: 실제 현재 금리에서 출발하는 계단형 경로. 선 두께만 확률을 따른다 (`real-paths`)
- `TransmissionCard`: 마지막 변경과 사이클 요약, 단계별 지표의 변경 전·뒤 시점과 변화. "마지막 변경 뒤"와 "사이클 시작 뒤"를 고를 수 있고, 처음에는 값이 더 많이 모인 쪽을 보여 준다. 변경 뒤 발표값이 없는 통계는 변화를 비워 둔다 (`real-transmission`, `chain-row`)
- 자산 움직임 표: 시나리오의 첫 결정과 같은 종류의 과거 결정 뒤 중앙값, 사례 수, 상승 비율, 시세의 출처 기관. 위기 시나리오는 "견줄 과거 사례 없음" (`real-impacts`, `impact-row`)
- `real.transmission` 이 `null` 이면 예시 경로 대신 "전파 경로 값을 받지 못했습니다"라고 적는다. 사유는 단정하지 않는다(서버가 못 만든 날과 파서가 버린 경우를 화면은 구분할 수 없다) (`real-transmission-missing`)

### 시뮬레이션 (`Simulator.tsx`)

`real.scenarios` 가 있으면

- "계산의 출발점" 카드에 현재 기준금리, 금리 칸의 시작값과 그 출처, 시나리오별 가정, 시나리오 확률의 계산식(`sim-prob-method`)을 적는다 (`sim-real-basis`).
- "기대 이자"와 "변동금리가 유리한 시나리오 확률"은 다음 회의 확률로 만든 시나리오 확률을 12개월 가정 경로에 곱한 단순 계산이고 12개월 금리 전망이 아니라고 적는다(`sim-expected-note`).
- 변동·고정 금리 칸은 주택담보대출 금리(신규)에서 시작한다. 고정과 변동을 나눈 통계는 수집하지 않으므로 두 칸 모두 같은 값이고, 화면에 그렇게 적는다. 통계가 없으면 입력 예시값이라고 적는다.
- 금리 경로는 `withRealPaths` 로 바꾼 가정 경로다. 대출 잔액·기간·예금 잔액은 입력 예시값이다.
- 시작값이 바뀌면(실데이터 도착, 새 통계) 입력 칸이 그 값으로 다시 시작한다.

### 질의응답 (`realAnswers.ts`, `Ask.tsx`)

질의응답 탭이 주황인 이유: 서버 답변(`POST /v1/ask`, 근거 카드가 붙는다)은 실데이터지만, 서버를 못 쓸 때(서버 미연결, 한국어가 아닌 언어, 서버 오류) 나오는 화면 내 답변(`lib/qa.ts`)이 예시 수치를 섞어 썼기 때문이다.

`realLocalAnswer(question, ds, lang, real, more, live)` 가 그 주제를 실데이터로 답한다. 돌려주는 값은 `{ text, cards, asOf }` 이고, 못 하면 `null`(기존 답변 사용)이다. `live`(`LivePayload`)는 한국은행 금리 답변에 쓴다. 생략하면 그 주제는 기존 답변으로 남는다.

| 주제 | 기존 화면 내 답변 | 바뀐 답변 |
| --- | --- | --- |
| 미국 금리 | 예시 전망 확률과 예시 신뢰도 | 미국 연방기금금리 기준선(3M 과거 빈도)과 과거 채점 |
| 환율 | 예시 전파 경로와 예시 전망 | 원/달러 기준선. 유가와의 인과는 모형이 없다고 답한다 |
| 대출 비교 | 예시 금리와 대표 경로 | 실제 대출 금리 통계와 가정 경로로 같은 계산 |
| 뉴스와 지표 | 예시 교차검증 판정 | 실제 지표로 계산한 경기 스트레스 점수. 교차검증 판정은 싣지 않는다 |
| 한국 금리 | 3M 확률과, **손으로 정한 자리**에 붙인 지표(에이전트의 실제 방향과 반대쪽에 붙기도 했다), "신뢰도 100%" | 다음 회의 모형 확률, 3M 은 가정 누적값이라는 설명, 에이전트를 **실제 판단 방향**으로 묶고 그 에이전트의 지표만(기준 시점·출처 기관과 함께), 신호 품질과 그 뜻 |
| 기준 국가(미국이 아닐 때)의 중앙은행 | 미국 연방기금금리 기준선으로 답했다 | 그 중앙은행의 모형·기준선은 없다고 답하고, 세계 현황에 실제 정책금리가 있으면 기준 시점·출처와 함께 적는다. 질문이 연준을 직접 가리키면 연준 기준선 |
| 코스피, 국고채 | 주제가 없어 안내 문구나 한국은행 금리 답 | 코스피·국고채 3년 기준선(3M)과 과거 채점 |
| 종목 추천 | 수치 없는 거절 문구 | 그대로 |
| 그 밖(주제에 없는 질문) | "데모 버전은 미리 준비한 근거 데이터로…정식 버전에서는…" | 받은 블록으로 실제로 답할 수 있는 주제만 안내한다("데모"·"미리 준비한"·"정식 버전" 문구 없음) |

- `localTopic` 은 질문이 어느 주제인지 알아낸다. `qa.ts` 의 `questionTopic` 을 그대로 부른다(같은 키워드·같은 우선순위. 예전의 탐침 질문 비교는 없앴다).
- 대출 비교 답변은 본문과 근거 카드가 같은 시나리오 이름(서버 정의의 이름. 한국어 `ko`, 그 밖 `name`)을 쓴다. 근거 카드의 시나리오 확률 항목에는 계산식(`scenarioProbText`)을 적는다.
- 경기 스트레스 답변은 지표마다 기준 시점과 출처 기관을 적고, 점수의 계산식(나쁜 방향 표준점수 0~2σ × 가중치의 합 ÷ 가중치 합 ÷ 2σ × 100)을 한 줄 적는다.
- 수치가 든 답변의 근거 카드는 모두 `source` 에 출처와 기준 시점이 있다. 거절과 안내에는 수치가 없어 카드가 없다.
- `localAnswersAreReal(real, more)` 는 화면 내 답변이 모두 실데이터에 근거하는 조건을 알려 준다: 미국 금리·환율 기준선(3M), 가정 경로, 대출 금리 통계(`realLoanRate`), 스트레스 지표가 모두 있음. 질의응답 탭의 출처 표시와 첫 인사말이 이 값을 쓴다.
- 대출 금리 통계가 없으면 대출 비교 답변의 금리는 입력 예시값이다. 이때 답변 끝 문장은 "대출 잔액·기간과 대출 금리는 입력 예시값이고(대출 금리 통계를 받지 못했습니다), 금리 경로만 정의된 가정 경로를 썼습니다."로 바뀌고, `localAnswersAreReal` 은 `false` 다.

## 사용 예시

```ts
import { parseRealMore } from './lib/liveTargets'

const more = parseRealMore(json.real)
more.targets?.targets.map((t) => t.id)         // ['BOK', 'FED', 'USDKRW', 'KTB3Y', 'KOSPI']
more.targets?.targets[2].score['3M']           // { rps: 0.253, rpsNoChange: 0.3779, beatsNoChange: true, beatsUniform: false, ... }
more.scenarios?.scenarios[1].ratePath          // [3.25, 3.5, 3.5, 3.5, 3.75, ...] (가정)
more.transmission?.sinceLastChange.ok          // 4 (12개 가운데 변경 뒤 값이 있는 지표 수)
more.learning?.scored.bok                      // { n: 1, rps: 0.1697, rpsNoChange: 0.5, rpsUniform: 0.2778 }
```

## 연결 (2026-11-29 통합 완료)

화면은 `useRealMore()` 로 값을 받는다. 이 훅은 `useReal()`(한국 + 실데이터)이 준 `LiveReal` 에서 `moreOf` 로 네 키를 꺼낸다.
`lib/liveReal.ts` 의 `LiveReal` 이 `RealMore` 를 잇고, `parseReal` 이 `parseRealMore(v)` 로 네 블록을 채운다. `EMPTY_REAL` 에서는 네 키가 모두 `null` 이다.

```ts
export interface LiveReal extends RealMore { world, markets, household, stress, diagnosis, sectors }
export const EMPTY_REAL: LiveReal = { ...EMPTY_MORE, world: null, /* ... */ sectors: null }
// parseReal: { ...parseRealMore(v), world: world(v.world), /* ... */ sectors: parseSectors(v.sectors) }
```

`liveTargets.ts` 는 `liveReal.ts` 에서 타입만 가져오므로 순환 참조가 생기지 않는다.

탭 색(`lib/dataSource.ts` 의 `fromReal`)에 들어간 조건. 거짓이면 그 탭은 "일부 실데이터"(주황)로 남는다.

| 탭 | 실데이터 조건 |
| --- | --- |
| dashboard | `real.targets !== null` |
| scenarios | `real.scenarios !== null` |
| simulator | `real.scenarios !== null` 이고 `realLoanRate(real, real.transmission) !== null`(통계가 없으면 금리 칸이 입력 예시값이다) |
| ask | `localAnswersAreReal(real, moreOf(real))` |

초록일 때 탭 맨 위 출처 줄(`LIVE_NOTE`, 7개 언어)이 무엇이 모형·기준선·가정·입력 예시값인지 적는다. 묶음 전체의 연결과 시험은 [live-data.md](live-data.md)의 "real 묶음 전체 연결" 절에 있다.

통합하면서 화면에서 고친 것

- 대시보드: 조기경보가 없는 날 빈 카드 대신 "지금 조건에 걸린 조기경보가 없습니다"를 적는다(`alerts-empty`). 붙일 항목이 없으면 "리스크 요인" 이름표를 내린다.
- 시나리오: 금리 경로 카드가 옆의 전파 경로 카드 높이만큼 늘어나지 않게 위쪽 정렬로 바꿨다.
- 시뮬레이션: "시나리오별 결과" 표(`sim-results`)의 칸 여백을 줄여 1280px 에서 마지막 칸이 가로 스크롤 뒤로 숨지 않게 했다. 제목 옆 배지는 좁은 화면에서 줄바꿈된다.
- 질의응답: `localAnswersAreReal` 이 참이면 첫 인사말이 "실제 수집 데이터와 모형 결과를 근거로 합니다"로 바뀐다. 거짓이면 예전 문구("미리 준비한 근거 데이터로만 답합니다") 그대로다. 참일 때는 탭 설명에서 "교차검증 결과"를 빼고, "정식 버전의 답변 순서" 카드 대신 이 화면이 실제로 답을 만드는 순서(`ask-how`)를 적는다.

## 검증

- 단위 시험: `liveTargets.test.ts`, `RealDashboardParts.test.tsx`, `RealScenarioParts.test.tsx`, `Simulator.real.test.tsx`, `realAnswers.test.ts`. 운영 응답 스냅샷(`public/data/dashboard-KR.json`)을 그대로 넣어 확인한다.
- 화면 시험은 `real` 묶음에 새 블록을 실은 상태를 `setLive` 로 만들어 통합 뒤의 동작을 본다.
- 통합 시험: `src/App.real.test.tsx`(스냅샷을 `parseLive` 로 읽어 앱 전체를 그림), `src/lib/dataSource.test.tsx`(탭 색 조건의 경계), `e2e/flow.spec.ts`(브라우저에서 기준선 선택·기간 전환, 전파 경로 구간 전환, 시뮬레이션 입력, 화면 내 실데이터 답변).

## 한계

- 서버 문장(`headline`, `verdict`, 판단 사유, 한계 목록)은 한국어로만 온다. 영어 화면에서는 틀 문구만 영어다.
- 전파 경로의 변경 전·뒤 값에는 단위가 없다. 금리(bp 로 견주는 지표)만 %를 붙여 적고, 나머지는 기준 시점과 변화만 적는다.
- 전파 경로와 자산 움직임은 전후 비교일 뿐이다. 같은 기간의 다른 요인을 구분하지 않으므로 기준금리 변경의 효과라고 볼 수 없다.
- 시뮬레이션의 고정금리 시작값은 변동금리와 같은 통계다. 고정·변동을 나눈 통계를 수집하지 않기 때문이다.
- 질의응답의 대출 비교 답변은 대출 잔액·기간이 입력 예시값이다(답변 첫 줄에 적혀 있다).
- 한국은행 금리 답변의 에이전트 지표는 에이전트마다 앞의 2개만 적는다. 지표의 출처 기관은 서버가 줄 때만 붙는다(여러 지표로 계산한 스프레드처럼 출처가 하나로 정해지지 않는 값에는 없다).
- 실데이터 화면의 새 문구(신호 품질, 계산식, 답변 순서 등)는 한국어와 영어만 있다. 그 밖의 언어 화면에는 영어 문구가 나온다. 탭 맨 위 출처 줄(`LIVE_NOTE`)만 7개 언어다.
- 파서 파일마다 `isObj`·`str`·`num` 같은 도우미가 따로 있고, 파싱만 하고 화면에 쓰지 않는 필드(`brier`, `skillVsNoChange`, `horizonDays` 등)가 남아 있다. 동작에는 영향이 없어 이번에 고치지 않았다(공용 파서 도우미로 묶는 일은 별도 작업).
- 기준선 대상 5개의 ID(`BOK`, `FED`, `USDKRW`, `KTB3Y`, `KOSPI`)는 파서에 고정돼 있다. 서버가 대상을 늘리면 `BASELINE_IDS` 에 더해야 한다.
