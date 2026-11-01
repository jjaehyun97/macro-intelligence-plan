# 자산시장 영향 (`lib/markets.ts`, `data/markets.ts`, `components/Markets.tsx`)

## 기능 (What)

`#markets` 탭입니다. 기준금리 시나리오에 따라 주식·코인·원자재가 어떻게 움직일 수 있는지 보여줍니다.

- 자산 9종: 코스피, 코스닥, S&P 500, 나스닥, 비트코인, 이더리움, WTI 원유, 금, 구리
- 자산군 필터(전체·주식·코인·원자재)와 시나리오 선택(확률 가중 / 동결·인상·인하·위기)
- 자산 카드: 선택한 기준의 예상 변동(%), 상승 시나리오 확률 합, 4개 시나리오 범위, 금리·달러·위험선호 민감도, 펼쳐 보는 전파 경로·주요 변수·과거 비슷한 국면·위험·확인 지표
- 업종별 영향(국내 7·미국 4)과 자산 간 연결 고리 5개

시나리오·전망 탭의 방향표는 요약으로 그대로 두고, 그 아래 안내 문구로 이 탭을 가리킵니다.

## 왜 필요한지 (Why)

시나리오 탭은 자산마다 화살표 하나만 보여줘서 "얼마나, 왜 움직이는지"를 알 수 없었습니다. 자산마다 범위·경로·위험·업종 차이까지 넣으면 시나리오 탭이 너무 길어지므로 탭을 분리했습니다.

## Output

### `lib/markets.ts`

| 함수 | 입력 → 출력 | 예외 |
| --- | --- | --- |
| `midpoint([lo, hi])` | 범위 → 중앙값 | `lo > hi`, 비유한수 |
| `weightedMidpoint(ranges, probs)` | 시나리오별 범위·확률(%) → `Σ p·mid / 100`, 소수 첫째 자리 | 확률 합 ≠ 100, 음수 확률, 범위 누락 |
| `upProbability(ranges, probs)` | 중앙값이 0보다 큰 시나리오들의 확률 합(%) | 위와 같음 |
| `formatRange([lo, hi])` | `[-8, -2]` → `"−8~−2%"` | 없음 |

### `data/markets.ts`

- `marketAssets: MarketAsset[]` — `{ id, cls, name, current, sensitivity, scenarios: Record<ScenarioId, [lo, hi]>, channel, drivers[], history, watch[], risk }`. WTI 현재값은 `mock.ts` 대외 에이전트 지표(`$86.4`)를 참조합니다. 나머지 현재값은 "(예시)"로 표시합니다.
- `sectorImpacts` — `{ region, sector, why, impacts: Record<ScenarioId, Move> }`
- `linkages` — `{ pair, relation, meaning }`

```ts
// 코스피: BASE [-3,4], HAWKISH [-10,-3], DOVISH [3,10], CRISIS [-20,-10], 확률 55/10/27/8
weightedMidpoint(kospi.scenarios, { BASE: 55, HAWKISH: 10, DOVISH: 27, CRISIS: 8 }) // → 0.55×0.5 + 0.10×(−6.5) + 0.27×6.5 + 0.08×(−15) = 0.18 → 0.2
upProbability(kospi.scenarios, ...) // → 82 (BASE 중앙값 +0.5 → 상승으로 셈 55 + DOVISH 27)
```

## 관심 자산 추가 (Watchlist)

탭 상단의 "＋ 관심 자산 추가" 버튼으로 검색 패널을 열고 닫습니다. 데모 카탈로그 16개(삼성전자, SK하이닉스, 현대차, NAVER, 에코프로비엠, Apple, Microsoft, NVIDIA, Tesla, SOL, XRP, DOGE, 은, 백금, 브렌트유, 천연가스)를 이름·티커로 검색해 최대 6개까지 추가합니다.

- `searchCatalog(query)`: 공백 제거·소문자 비교, 입력 40자 제한. 결과가 없으면 "실제 서비스에서는 티커 검색 API로 연동" 안내
- `buildWatchAsset(item)`: 기준 자산(`base`)의 범위에 `deriveRanges(range, β, extra)` → `[lo·β − extra, hi·β + extra]`를 적용해 `MarketAsset`을 만듭니다. 카드에 "추정" 배지를 붙입니다.
- 저장: id 목록만 `localStorage`의 `mi.watchlist`에 저장. 읽을 때 카탈로그에 없는 값과 6개 초과분을 버립니다.
- 한계: β 모델은 기준 자산과 방향이 같다고 가정합니다. 실제 서비스는 개별 시세 회귀로 β를 구하고 업종 기준 자산을 씁니다(tasks 8.7a).

```ts
deriveRange([-10, 4], 1.5, 2) // → [-17, 8]
```

## 테스트

- `src/lib/markets.test.ts`: 가중 평균, 0은 상승으로 세지 않음, 잘못된 확률·범위 예외, 부호 표시
- `src/data/markets.test.ts`: id 중복, 세 자산군 포함, 모든 범위 유효, WTI 참조 일치, 시나리오 탭 요약표(코스피·금)와 방향 일치, 업종·연결 고리 필수 항목
- `src/App.test.tsx`: 탭 SSR 렌더링과 면책 문구

## 한계

- 범위·현재값·상관값은 예시입니다. 실제 서비스는 과거 금리 국면의 이벤트 스터디로 범위를 계산하고 사후 커버리지를 공개합니다(tasks 8.7).
- 범위는 목표 가격이 아니며 매수·매도 권유가 아닙니다. 공개 수준은 유사투자자문업 경계 검토 후 조정합니다.

관련 문서: [data.md](data.md), [policy.md](policy.md), 데이터 출처는 루트 `Macro_Intelligence_데이터소스_목록.txt`, 요구사항 24
