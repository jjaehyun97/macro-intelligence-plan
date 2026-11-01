# src/lib/finance.ts — 결정론적 계산 함수

## 기능 (What)

데모 화면에 나오는 모든 계산을 담당하는 순수 함수 모음입니다. 대출 상환, 시나리오별 이자 비교, 예금 이자 변화, 정책 압력 지수, 압력 지수 → 확률 변환, Brier Score, 합 100% 퍼센트 반올림을 제공합니다.

## 왜 필요한지 (Why)

설계 원칙이 "수치 계산은 LLM이 아니라 코드가 한다"입니다. LLM에게 계산을 맡기면 결과가 매번 달라지고 틀려도 알기 어렵습니다. 계산을 순수 함수로 분리하면 테스트로 검증할 수 있고, 데모와 실제 서비스가 같은 코드를 쓸 수 있습니다.

## Output

| 함수 | 입력 | 반환 |
| --- | --- | --- |
| `monthlyPayment(principal, annualRatePct, months)` | 원금, 연 %, 개월 | 원리금균등 월 상환액. 금리 0이면 원금 ÷ 개월 |
| `simulateLoan(input)` | 원금, 연 %, 잔여 개월, 월별 변동폭(%p) 배열, 기간 | `{ totalInterest, totalPayment, firstPayment, lastPayment, endingBalance }` |
| `depositInterestChange(balance, rateDeltas, horizon)` | 예금, 변동폭 경로 | 기간 이자 변화(세전, 단리) |
| `expectedValue(items)` | `{ weight, value }[]` | 가중 평균 |
| `compareLoanScenarios(input, scenarios)` | 대출·예금 조건, 시나리오 경로·확률 | 고정금리 결과, 시나리오별 변동금리 결과, 기대 이자, 변동금리 유리 확률 |
| `policyPressureIndex(signals)` | 에이전트 방향·강도·신뢰도·가중치 | −1(완화) ~ +1(긴축) |
| `pressureToProbabilities(p, anchor, sensitivity)` | 압력 지수, 기준점 확률 | `{ up, hold, down }` (합 1) |
| `pressureLabel(p)` | 압력 지수 | "중립", "약한 완화 우위" 등 문구 |
| `brierScore(records)` | 범주별 확률과 실제 결과 index | 0(완벽) ~ 2(최악) 평균 |
| `toPercentages(weights)` | 비율 | 합이 정확히 100인 정수 배열 |

### 예외

잘못된 입력은 조용히 보정하지 않고 `RangeError`를 던집니다. 예: 음수 원금, 0개월, `NaN`, 합이 1이 아닌 확률, 범위를 벗어난 결과 index, 빈 배열, 가중치 합 0.

### 계산 가정 (시뮬레이터 화면에도 표시)

- 원리금균등상환이며 변동금리는 매달 그 달 금리로 남은 기간에 대해 상환액을 다시 계산합니다.
- 기준금리 변동폭이 대출·예금 금리에 1:1로 반영됩니다(가산금리 고정). 금리는 0% 아래로 내려가지 않습니다.
- 변동폭 배열이 기간보다 짧으면 마지막 값을 유지합니다.

## 예시

```ts
policyPressureIndex([
  { direction: 'HAWKISH', strength: 1, confidence: 1, weight: 3 },
  { direction: 'DOVISH', strength: 1, confidence: 1, weight: 1 },
]) // 0.5

pressureToProbabilities(-0.05, { p0: -0.05, probs: { up: 10, hold: 55, down: 35 } })
// { up: 0.10, hold: 0.55, down: 0.35 }  기준점에서는 그대로 재현

toPercentages([1, 1, 1]) // [34, 33, 33]
```

`pressureToProbabilities`는 다항 로지스틱입니다. 압력 지수가 기준점(p0)보다 긴축 쪽이면 인상 확률이, 완화 쪽이면 인하 확률이 커집니다. 근거 탐색 탭의 What-if 기능이 이 함수를 씁니다. 실제 서비스에서는 `sensitivity`와 절편을 백테스트 데이터로 다시 적합합니다.
