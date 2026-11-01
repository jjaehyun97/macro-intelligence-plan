# 정책 진단·제언 / 직업군별 영향 (`lib/policy.ts`, `data/policy.ts`)

## 기능 (What)

데모의 두 탭을 구성하는 계산과 예시 데이터입니다.

- **정책 진단·제언** (`#advisory`, `components/Advisory.tsx`): 수집한 지표로 국내·대외 경기 스트레스 점수를 계산하고, 원인 분석 → 비판적 평가 → 총재급 정책 메시지(한국은행 총재 / 연준 의장 관점의 가상 연설) → 우선순위별 해결 방안 → 조건부 정책 경로 순서로 보여줍니다.
- **직업군별 영향** (`#occupations`, `components/Occupations.tsx`): 10개 직업군이 현재 기준금리(3.00%)에서 유리한지 불리한지, 12개월 뒤 시나리오(동결·인상·인하·위기)나 확률 가중 기대에서 어떻게 바뀌는지, 직업군별로 어떻게 대응할지 보여줍니다.

`lib/policy.ts`는 점수 계산만 하는 순수 함수이고, `data/policy.ts`는 화면에 쓰는 문장과 점수입니다. 지표 값과 Z-score는 `data/mock.ts`의 에이전트 지표를 이름으로 찾아 참조하므로, 같은 수치를 두 곳에 따로 적지 않습니다.

## 왜 필요한지 (Why)

예측 확률만으로는 "그래서 지금 무엇이 문제이고 무엇을 해야 하나"에 답하지 못합니다. 두 탭은 예측 결과를 정책 판단(원인과 해법)과 개인의 직업 상황(유불리와 대응)으로 번역합니다.

설계 원칙("확률은 코드, 해석은 LLM")을 그대로 지킵니다. 경기 스트레스 점수, 유리·불리 판정, 확률 가중 기대 점수는 코드가 계산합니다. 실제 서비스에서 LLM(Policy Advisor 단계)은 이 결과와 근거 지표를 인용해 원인·제언 문장만 씁니다. 그래야 같은 데이터에서 같은 판정이 나오고, 문장에 근거 없는 수치가 들어가는지 검사할 수 있습니다.

## Output

### `lib/policy.ts`

| 함수 | 입력 → 출력 | 예외 |
| --- | --- | --- |
| `adverseZ(input)` | `{ z, badWhen, weight }` → 나쁜 방향 이탈 크기 0~2. 좋은 방향 이탈은 0, 2σ 초과는 2로 자름 | `z`가 유한수가 아니면 throw |
| `stressIndex(inputs)` | 지표 목록 → 0~100 정수. `Σ(weight × adverseZ) / Σweight / 2 × 100` | 빈 배열, 음수 weight, weight 합 0이면 throw |
| `stressLevel(score)` | 0~29 `stable`(안정), 30~59 `watch`(주의), 60 이상 `warning`(경보) | 없음 |
| `impactLabel(score)` | −2~+2 점수 → +0.75 이상 `favorable`, −0.75 이하 `unfavorable`, 그 사이 `neutral` | 없음 |
| `expectedImpact(scores, probs)` | 시나리오별 점수와 확률(%) → 확률 가중 평균(소수 둘째 자리) | 확률 합 ≠ 100, 음수 확률, 점수가 −2~+2 밖이거나 없으면 throw |
| `dsrPct(monthlyPayment, annualIncome)` | 월 상환액·연소득 → DSR(%) 소수 첫째 자리. 가계 탭 스트레스 테스트에서 사용 | 음수·비유한 상환액, 0 이하 소득이면 throw |
| `dsrLevel(dsr)` | 30% 미만 `stable`, 30~40% 미만 `watch`, 40% 이상 `warning`(은행권 DSR 규제 기준) | 없음 |

`badWhen`은 그 지표가 어느 쪽으로 움직일 때 경기에 나쁜지를 뜻합니다. 가계대출·환율·유가는 `high`, 소매판매·취업자·수출은 `low`입니다.

### `data/policy.ts`

- `domesticStress`, `globalStress`: 스트레스 입력(지표명, 값, Z-score, 가중치). 현재 예시 데이터로 국내 57점(주의), 대외 64점(경보)
- `diagnosis`, `causes`, `critiques`: 현재 국면 요약, 원인 5개(국내·대외, 근거 지표 포함), 비판적 평가 4개
- `statements`: 한국은행 총재·연준 의장 관점 가상 연설. `speaker`에 "AI가 쓴 가상 연설"을 반드시 넣음
- `prescriptions`: 우선순위 1~5 해결 방안(분야, 주체, 기대 효과, 부작용, 확인 지표, 시점)
- `policyTriggers`: "이 조건이 보이면 제언을 이렇게 바꾼다" 규칙과 연결 시나리오
- `govPolicies`: 정부 정책 점검표(한국 4건·미국 2건). 진행 중 정책, 평가(`effective`·`needs-fix`·`backfire`), 개선 방향, 좋아질 지표, 경기로 이어지는 경로. 정책 진단 탭에서 국가를 바꿔 봅니다. 비판·해법과 한 흐름이라 별도 탭으로 나누지 않았습니다.
- `occupations`: 직업군 10개. `now`(현재 점수), `scenarios`(시나리오별 12개월 후 점수), 이유, 대응 조언, 확인 지표

### 예시

```ts
stressIndex([
  { z: 2, badWhen: 'high', weight: 0.75 }, // 2σ 악화
  { z: 0, badWhen: 'high', weight: 0.25 }, // 변화 없음
]) // → 75 → stressLevel(75) === 'warning'

expectedImpact({ BASE: 1.3, HAWKISH: 1.7, DOVISH: 0.6, CRISIS: -1.0 }, { BASE: 55, HAWKISH: 10, DOVISH: 27, CRISIS: 8 })
// → 0.97 (은행·보험) → impactLabel → 'favorable'
```

## 테스트

- `src/lib/policy.test.ts`: 방향 처리, 2σ 상한, 가중치, 경계값(29/30, 59/60, ±0.75), 잘못된 입력 예외
- `src/data/policy.test.ts`: 가중치 합 1, mock 지표 참조 일치, 화면 문구의 주의·경보 판정과 계산 결과 일치, 연설의 "가상" 표기, 점수 범위, 조언 문장 속 확률(55%, 46%)과 예측 데이터 일치
- `src/App.test.tsx`: 두 탭 SSR 렌더링, 면책 문구 포함

## 한계

- 직업군 점수는 전문가 판단을 가정한 예시 값입니다. 실제 서비스에서는 업종별 고용·임금·대출 통계와 금리 민감도 회귀로 보정해야 합니다.
- 연설 문장은 실제 한국은행 총재나 연준 의장의 발언이 아니며, 화면에 그렇게 표시합니다.
- 조언은 직업군 단위의 일반적 경향이며 특정 금융상품 가입이나 매매 권유가 아닙니다.

관련 문서: [data.md](data.md), [finance.md](finance.md), `.kiro/specs/macro-intelligence/requirements.md` 요구사항 19·20
