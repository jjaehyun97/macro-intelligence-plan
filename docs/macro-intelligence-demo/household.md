# 가계·개인 행동 진단 (`data/household.ts`, `components/Household.tsx`)

## 기능 (What)

`#household` 탭입니다. 가계와 개인이 지금 보이는 금융 행동 패턴을 지표 근거와 함께 보여주고, 금리 경로에 비춰 무엇을 피해야 하는지 알려줍니다.

화면 구성:

1. 현재 경향 요약: 12개월 인하 확률(`mock.ts`의 BOK 12M `down`)을 인용해 "인하를 전제로 계획하지 말 것"을 안내
2. 가계 행동 지표 6개: 가계대출·서울 아파트값(`mock.ts` 에이전트 지표 참조), 주택가격전망 CSI, 20~30대 주담대 비중, 변동금리 비중, 카드론·리볼빙
3. 행동 패턴 5개: 영끌 매수, 변동금리 쏠림, 빚투, 카드론·리볼빙 돌려막기, 갭투자. 각각 관측 신호, 행동 원인, 경계할 점(시나리오 확률 인용), 지양할 행동, 대안
4. 영끌 스트레스 테스트: 대출액·연소득·금리·기간 입력 → 금리 현재/+0.5/+1/+2%p별 월 상환액, 증가분, DSR과 단계
5. 대출 전 자가 점검 5문항

## 왜 필요한지 (Why)

정책 진단 탭은 정부·중앙은행이 무엇을 해야 하는지(거시), 직업군 탭은 어떤 직업이 유리한지를 다룹니다. 그런데 금리 변화의 피해는 "어떤 행동을 했느냐"에 따라 가장 크게 갈립니다. 같은 직장인이라도 영끌로 변동금리 대출을 받았다면 동결 장기화만으로도 부담이 커집니다. 이 탭은 그 미시적 행동을 짚어 줍니다.

스트레스 테스트를 넣은 이유는 "경계하라"는 문장보다 "금리가 1%p 오르면 매달 얼마를 더 내고 DSR이 몇 %가 되는지"가 행동을 바꾸는 데 더 직접적이기 때문입니다.

## Output

- `householdIndicators: HouseholdIndicator[]` — `{ name, value, note, level }`. 가계대출·서울 아파트값 값은 `mock.ts`에서 이름으로 찾으며, 없으면 모듈 로드 시 `Error`
- `behaviorPatterns: BehaviorPattern[]` — `{ id, title, level, who, signal[], psychology, risk, avoid[], instead[] }`
- `selfCheck: CheckItem[]` — `{ question, why }`
- 스트레스 테스트 계산: `monthlyPayment`(`lib/finance.ts`, 원리금균등) → `dsrPct`·`dsrLevel`(`lib/policy.ts`). 입력값은 컴포넌트 state에만 있고 서버로 보내지 않습니다. 입력 범위는 `NumberField`(Simulator와 공용)가 잘라 줍니다.

```ts
const payment = monthlyPayment(500_000_000, 4.2, 360) // 5억 원, 4.2%, 30년
dsrPct(payment, 70_000_000)  // 연소득 7,000만 원 → 약 42% → dsrLevel → 'warning'
```

## 테스트

`src/data/household.test.ts`: mock 지표 참조 일치, 패턴마다 신호·지양·대안 존재, 문장 속 확률(46%, 55%, 10%, 8%)과 예측 데이터 일치, "인하 확률 절반 미만" 문구가 데이터와 맞는지, 기본 입력값의 DSR 판정, 정부 정책 점검표 필수 항목. `App.test.tsx`에서 탭 SSR 렌더링과 면책 문구를 확인합니다.

## 한계

- 주택가격전망 CSI, 연령대·금리유형별 대출 비중, 카드론 증가율은 예시 값입니다. 실제 서비스에서는 ECOS·금융안정보고서·여신금융협회 통계로 바꿉니다(tasks 2.5a).
- DSR은 이 대출 하나만 계산합니다. 다른 대출 원리금, 스트레스 DSR 가산금리는 넣지 않았습니다.
- 매수·매도 권유가 아닌 일반 정보이며 화면에 고지합니다.

관련 문서: [policy.md](policy.md), [finance.md](finance.md), `.kiro/specs/macro-intelligence/requirements.md` 요구사항 21
