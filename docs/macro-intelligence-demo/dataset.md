# 국가 조합별 데이터셋 (`data/dataset.ts`, `data/countryPacks.ts`)

## 기능 (What)

상단에서 고른 **진단 국가 × 글로벌 기준** 조합마다 모든 탭이 쓰는 데이터(`Dataset`)를 한 번에 만듭니다. 화면 컴포넌트는 데이터 모듈을 직접 import하지 않고 `useData()`(`components/Settings.tsx`)로만 읽습니다. 그래서 국가를 바꾸면 대시보드, 근거 탐색, 시나리오, 자산시장, 정책 진단, 직업군, 가계, 시뮬레이터, 질의응답이 함께 바뀝니다.

- **한국 + 미국**: 기존 원본(`mock.ts`, `policy.ts`, `household.ts`, `markets.ts`)을 그대로 씁니다(`isBase: true`). 기존 화면·테스트가 바뀌지 않습니다.
- **그 밖의 조합**: 국가 프로필 수치(`countries.ts`)와 국가 서술 팩(`countryPacks.ts`)을 합쳐 같은 모양의 데이터를 만듭니다.

## 왜 필요한지 (Why)

이전에는 국가를 바꿔도 맨 위 국가 진단 요약만 바뀌고 나머지 탭은 한국 데이터였습니다. 멘토와 다국가 구조를 논의하려면 예시 데이터로라도 "국가를 바꾸면 모든 판단이 그 나라 기준으로 다시 계산된다"는 것을 화면에서 보여줘야 합니다. 또 정식 서비스에서도 어느 부분이 진단 국가에, 어느 부분이 기준 국가에 달렸는지 경계를 미리 정해 두면 국가 추가 비용이 줄어듭니다.

## Output

### 조립 규칙

| 부분 | 달린 대상 | 만드는 방법 |
| --- | --- | --- |
| `getTarget('BOK')` 국내 정책금리, `scenarios`, 국내 에이전트 5개, `domesticStress`, `diagnosis`·`causes`·`critiques`·`prescriptions`·`policyTriggers`, 국내 `govPolicies`, 국내 연설, `householdIndicators`, 대표 지수, `loan` | 진단 국가 | 팩의 시나리오 확률 → 3M 확률, `horizonsFrom()`로 1M·6M·12M, `ratePath()`로 금리 경로. 에이전트 방향은 국가 Z-score 부호 |
| `getTarget('FED')` 대외 정책금리, 대외 에이전트, `globalStress`, 대외 원인 1개, 기준국 연설, 기준국 `govPolicies`, 전파 경로 1개 | 글로벌 기준 | 기준 국가 팩의 `reference` + 기준 국가 프로필 |
| `getTarget('USDKRW')` 환율, 금리차 | 두 나라 조합 | `usdLevel` 비율, 통화 Z-score 차이로 상승·하락 확률 |
| 직업군·가계 행동 문장 | 진단 국가 확률 | 한국 원문 템플릿 + `localizeProbText()`. 직업군 현재 점수는 실질금리(정책금리 − 물가)로 크기 조정 |

- 진단 국가 = 기준 국가(예: 미국 + 미국)이면 대외 원인·두 번째 연설·기준국 정책 점검을 빼고 환율은 "달러 대비 가치"로 표시합니다.
- 튀르키예처럼 통화위기형 국가는 `crisisUp: true`라 위기 시나리오에서 금리가 올라갑니다.
- 결과는 `"KR-US"` 같은 키로 캐시합니다. `App.tsx`는 `<main key={country-reference}>`로 탭을 다시 마운트해 시뮬레이터 입력 기본값도 그 나라 값으로 바뀝니다.
- 금액은 `formatMoney(value, currency)`(`lib/format.ts`)로 통화별 표시합니다. KRW는 기존 "1,234원" 형식을 유지합니다.

```ts
const ds = buildDataset('TR', 'CN')
ds.getTarget('BOK').name   // '튀르키예 중앙은행 1주 레포 금리'
ds.getTarget('FED').name   // '인민은행 7일 역레포 금리'
ds.getTarget('USDKRW').name // 'TRY/CNY 환율'
ds.statements.map((s) => s.speaker) // ['튀르키예 중앙은행 총재 관점 · AI가 쓴 가상 연설', '인민은행 총재 관점 · ...']
```

### 예외

- 알 수 없는 국가 코드는 `getCountry()`가 `Error`를 던집니다(설정값은 읽을 때 검증해 기본값으로 대체).
- `ds.getTarget(id)`는 없는 id에 `Error`를 던집니다.

## 테스트

`src/data/dataset.test.tsx`

- 보조 함수: 기간별 합 100·동결 10% 이상, 금리 경로 13개·음수 없음, 확률 문구 치환
- 7개 진단 국가 × 4개 기준 = 28개 조합 모두: 확률 합, 국내 3M = 시나리오 확률, 에이전트 6개·가중치 합 1, 스트레스 입력 유효, 연설 "AI가 쓴 가상 연설" 표기, 국가·기준국 정책 점검 포함, 자산 범위 유효, 직업군 점수 −2~+2, 전 탭 SSR 렌더링
- 기준 전환: 한국 + 유로존이면 대외 금리가 ECB 2.00%, 대외 에이전트·연설·환율 이름이 바뀌고 국내 금리는 그대로
- 질의응답이 선택한 국가 데이터로 답하는지(유로존: "ECB 예금금리", "동결 60%")

## 한계

- 한국 외 국가 수치·서술은 예시입니다. 직업군·가계 행동 문장은 한국 원문 템플릿이라 일부 표현(PF, 정책자금 등)이 한국 상황 기준입니다(화면에 고지).
- 신뢰도 검증 탭은 한국 모델 예시 성적을 그대로 보여주고 국가별 백테스트가 아직 없다고 표시합니다.
- 튀르키예·브라질은 글로벌 기준으로 고를 수 없습니다(`reference: null`).

관련 문서: [settings.md](settings.md), [policy.md](policy.md), [household.md](household.md), [markets.md](markets.md), 요구사항 27.7·27.8
