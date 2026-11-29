# 직업군별 영향: 실데이터 화면 (`lib/liveSectors.ts`, `components/RealOccupations.tsx`)

## 기능 (What)

`#occupations` 탭을 발표 통계 기반 화면으로 그린다. 서버가 `GET /v1/dashboard/KR`의 `real.sectors`로 내려 주는 직업군·산업 묶음([`../macro/sectors.md`](../macro/sectors.md), 모양은 [`../macro/realviews.md`](../macro/realviews.md)의 "새 묶음의 모양")을 읽어 다음을 보여 준다.

- 직업군 10개와 비교 기준(전산업·전체 가구)의 발표 통계. 값마다 기준 시점, 수집처, 원통계 이름을 함께 적는다.
- 기준금리가 0.25%p 내리거나 오를 때의 이자 변화 계산. 계산마다 공식과 입력값(기준 시점·출처 포함)을 적는다.
- 인하·동결·인상 가정마다 한국은행 기준금리 모형의 다음 회의 확률(실시간 예측 값).

파일은 세 개다.

| 파일 | 역할 |
| --- | --- |
| `src/lib/liveSectors.ts` | `real.sectors` 파서와 타입, 화면이 쓰는 단순 계산(확률 가중, 비교 기준 찾기) |
| `src/components/RealOccupations.tsx` | 화면. 파싱된 값을 prop으로 받는다 |
| `src/components/Occupations.tsx` | 래퍼. `sectors`가 있으면 실데이터 화면, 없으면 기존 예시 화면 |

## 왜 필요한지 (Why)

기존 직업군 탭은 직업군마다 손으로 정한 점수(−2~+2)와 조언 문구를 보여 줬다. 시나리오 확률만 실시간이고 나머지는 이 서비스가 정한 가정이라, 탭 출처 표시가 "일부 실데이터"(주황)에 머물렀다. 모형이 없는 영역에서 숫자를 지어내지 않는다는 원칙에 맞추려면 점수 대신 사실(발표 통계)과 공식을 밝힌 단순 계산으로 바꿔야 한다.

그래서 실데이터 화면에는 점수, 유리·불리 배지, 조언 문구를 싣지 않는다. 직업군끼리 순위도 매기지 않는다. 대신 같은 공식으로 계산한 전산업·전체 가구 값을 옆에 두어 읽는 사람이 직접 견주게 한다.

## Output

### `lib/liveSectors.ts`

`parseSectors(v: unknown): RealSectors | null`

서버 값을 신뢰하지 않고 형식·범위를 검사한다. 예외를 던지지 않는다.

| 대상 | 규칙 |
| --- | --- |
| 묶음 전체 | `asOf`가 날짜 형식이 아니거나, 가정 세 개(`cut25`·`hold`·`hike25`)가 모두 있지 않거나, 남는 직업군이 없으면 `null` |
| 가정 | 인하는 음수, 동결은 0, 인상은 양수여야 하고 폭은 5%p 이내. 어긋나면 묶음 전체가 `null` |
| 현재 기준금리 | 값과 기준 시점이 있고 −5~100% 범위일 때만. 아니면 `baseRate: null`(화면은 금리 수준 대신 변화폭을 적는다) |
| 통계(`facts`) | 값·기준 시점이 없거나 원통계와 수집처가 둘 다 없으면 싣지 않고 이름을 `missingFacts`에 남긴다. 한 묶음 60개까지 |
| 통계의 변화 | 수준 값(`level`)은 `pct`, 비율 값(`ratio`)은 `pp`여야 한다. 어긋나면 `change: null` |
| 계산(`calcs`) | 공식이 없거나, 입력이 하나라도 값·기준 시점이 없거나, 결과가 전부 없거나, "지금 대비 변화"(`delta`)인데 동결 값이 0이 아니면 싣지 않고 이름을 `skippedCalcs`에 남긴다 |
| 대표 계산 | `headline`이 남은 계산의 `id`일 때만 유지 |
| 직업군 | `id`·이름이 없거나 통계와 계산이 모두 비면 버린다. 같은 `id`는 처음 것만 |
| 비교 기준 | 직업군과 같은 규칙. 못 쓰면 `baseline: null` |
| 문자열 | 길이를 자른다(이름 60, 근거 600, 공식 200). `id`는 영문·숫자·`_.:-`만 |

`source_url`은 서버가 보내지 않고 파서도 읽지 않는다.

화면이 쓰는 계산은 모두 순수 함수다.

| 함수 | 입력 → 출력 |
| --- | --- |
| `scenarioProb(id, probs)` | 가정 → 모형 확률. `cut25`→`down`, `hold`→`hold`, `hike25`→`up` |
| `weighted(byScenario, probs)` | `Σ(확률 × 그 가정의 값) ÷ Σ확률`. 확률이 0보다 큰 가정의 값이 없으면 `null` |
| `calcValue(calc, view, probs)` | 보는 기준(`cut25`·`hold`·`hike25`·`expected`)의 값. `expected`인데 확률이 없으면 `null` |
| `headlineCalc(group)` | 대표 계산 또는 `null` |
| `baselineCalc(calc, baseline)` | 비교 기준에서 공식 종류(`id`의 점 앞부분)·단위·방식·공식 문장이 모두 같은 계산. 합계 금액(`억원`·`조원`)은 집단 크기에 따라 달라지므로 견주지 않고 `null` |
| `defaultView(probs)` | 처음 보여 줄 가정. 인하 확률이 인상 확률보다 높으면 `cut25`, 아니면 `hike25` |
| `impliedRate(sectors, id)` | 그 가정에서의 기준금리(%). 현재 금리를 모르면 `null` |

```ts
const s = parseSectors(json.real.sectors)            // 2026-11-29 스냅샷: 직업군 10개 + 비교 기준, 통계 124개, 계산 38개
const head = headlineCalc(s.groups[2])               // 건설·부동산 개발 → interestToSales.F
calcValue(head, 'hike25', null)                      // 0.087  (%p, 차입금대매출액 34.74% × 0.25%p)
calcValue(head, 'expected', { up: 39, hold: 61, down: 0 }) // 0.0339 = 0.39 × 0.087
baselineCalc(head, s.baseline)?.byScenario.hike25    // 0.066  (전산업 매출액 대비 이자비용 변화)
```

### `components/RealOccupations.tsx`

```tsx
<RealOccupations sectors={sectors} probs={live.target.horizons['1M']} meetingDate={live.meetingDate} />
```

| prop | 뜻 |
| --- | --- |
| `sectors` | `parseSectors` 결과 |
| `probs` | 다음 회의 모형 확률 `{up, hold, down}`(%). `null`이면 확률과 "확률 가중"을 표시하지 않는다 |
| `meetingDate` | 다음 금통위 날짜. 없으면 "일정 미정"으로 적는다 |
| `initialView` | 처음 보여 줄 기준. 생략하면 `defaultView(probs)` |

화면 구성은 위에서부터 다음과 같다.

1. **기준금리 변화 가정**(`sector-scenarios`): 현재 기준금리(기준 시점·출처), 가정 세 개의 금리 수준과 다음 회의 모형 확률(`sector-scenario`), 볼 기준을 고르는 단추(인하·동결·인상·확률 가중). 서버가 준 가정 문장과 "변경 폭 0.25%p는 계산의 가정이지 모형의 예측이 아니다"는 안내를 적는다.
2. **직업군별 대표 계산**(`sector-overview`, 줄마다 `sector-row`): 직업군, 대응 분류, 대표 계산의 이름과 공식, 고른 기준의 값, 같은 공식의 비교 기준 값. 넓은 화면에서는 세 칸이 나란히, 좁은 화면에서는 세로로 쌓인다. 대표 계산이 없는 묶음(금융업, 증권)은 없다고 적는다.
3. **직업군별 발표 통계와 계산**(카드마다 `sector-group`, `data-group`에 직업군 id): 통계 분류와의 대응 근거, 계산(`sector-calc`: 공식, 입력, 가정별 값, 확률 가중, 비교 기준), 통계(`sector-fact`: 값, 기준 시점 · 수집처 · 원통계, 과거 시점 대비 변화, 계산식이 있으면 계산식). 계산은 대표 계산부터 3개, 통계는 4개를 먼저 보여 주고 나머지는 접어 둔다. 파서가 싣지 않은 통계·계산은 이름을 적는다(`sector-missing`, `sector-skipped`).
4. **비교 기준** 카드와 맺음 안내(`sector-note`): 서버 안내문, 실은 개수, 수집처, 개인·개별 기업과 다르다는 점.

값 표기는 `unitText(value, unit, lang, sign)`가 맡는다. 값은 바꾸지 않고 자릿수만 옮긴다.

| 통계 단위 | 한국어 | 영어 |
| --- | --- | --- |
| `조원` 100.4 | `100.4조원` | `KRW 100.4tn` |
| `억원` 2510 | `2,510억원` | `KRW 251bn` |
| `만원` 24.6 | `24.6만원` | `KRW 0.246m` |
| `천명` 1895 | `189.5만 명` | `1,895k people` |
| `천달러` 121050000 | `1,210.5억 달러` | `USD 121.1bn` |
| `원` 90235105872258 | `90.2조원` | `KRW 90.2tn` |
| `%p` 0.087 (변화분) | `+0.087%p` | `+0.087pp` |

"지금 대비 변화"(`delta`)에는 부호를 붙이고 오르면 `move-up`, 내리면 `move-down` 색을 쓴다. 색은 방향만 뜻하고 좋고 나쁨을 뜻하지 않는다. 반올림해서 0이면 부호 없이 0으로 적는다.

### `components/Occupations.tsx`

`Occupations()`는 `useReal()`이 준 `real`에 `sectors`가 있고 실데이터가 켜져 있으면 `RealOccupations`를, 아니면 기존 예시 화면(`OccupationsSample`, 내용 변경 없음)을 그린다. 다른 나라를 고르면 `useReal()`이 `null`이라 예시 화면이다.

## 연결 (2026-11-29 통합 완료)

실데이터 화면은 아래 세 군데로 이어져 있다. 묶음 전체의 연결과 다른 탭의 조건은 [live-data.md](live-data.md)의 "real 묶음 전체 연결" 절에 있다.

1. `src/lib/liveReal.ts`
   - `LiveReal`에 `sectors: RealSectors | null`이 있고, `parseReal`이 `sectors: parseSectors(v.sectors)`로 채운다. `EMPTY_REAL`에서는 `null`이다.
   - `liveSectors.ts`는 `liveReal.ts`에서 `Point` 타입만 가져온다(`import type`). 실행 시 순환 참조는 없다.
2. `src/lib/dataSource.ts`
   - `fromReal`의 `occupations` 조건이 `real.sectors !== null`이다. 스냅샷 기준으로 탭 출처가 "일부 실데이터"(주황)에서 "실데이터"(초록)로 바뀌었다.
   - `LIVE_NOTE.occupations`(7개 언어): "직업군에 대응하는 산업·가구 분류의 발표 통계와, 기준금리 인하·인상을 가정해 공식 그대로 계산한 값입니다. 가정별 확률은 한국은행 금리 모형의 다음 회의 확률입니다. 유리·불리 점수나 전망이 아닙니다."
   - `WHEN_LIVE.occupations`의 `'mixed'`는 그대로다. `sectors`가 `null`인 날에는 예시 화면과 예전 안내("민감도 점수는 이 서비스가 정한 값")가 나온다.
3. `src/components/Occupations.tsx`
   - 래퍼가 `useReal()?.sectors`를 바로 읽는다. 통합 전에 쓰던 `LiveReal & { sectors?: … }` 표기는 없앴다.

## 테스트

- `src/lib/liveSectors.test.ts`(14건): 정상 묶음, 묶음 전체가 `null`이 되는 경우, 가정의 부호·폭 경계(5%p), 값·기준 시점·출처가 없는 통계, 변화 종류 불일치, 공식·입력·결과가 없는 계산, 반복 `id`, 길이 자르기, 확률 가중과 비교 기준 찾기, 실제 응답 스냅샷 파싱.
- `src/components/RealOccupations.test.tsx`(17건): 단위 표기(한국어·영어, 부호, 0), 가정별 확률과 처음 고르는 가정, 보는 기준에 따른 값, 확률이 없을 때, 계산의 공식·입력·비교 기준, 통계의 기준 시점·출처·변화, 예시 화면의 점수·조언이 없는 것, 기준금리·비교 기준·안내문이 없을 때, 서버 문자열 이스케이프, 실제 스냅샷 전체 그리기, 탭 래퍼의 분기(묶음 있음·없음·다른 나라·실데이터 꺼짐).
- 통합 뒤의 동작(`parseReal`로 읽은 묶음에서 탭이 실데이터 화면과 초록 표시로 나오는지, `sectors`가 빠진 날 예시로 돌아가는지)은 `src/App.real.test.tsx`, `src/lib/dataSource.test.tsx`, `e2e/flow.spec.ts`가 본다.

```bash
npx tsc --noEmit -p .
npx vitest run src/lib/liveSectors.test.ts src/components/RealOccupations.test.tsx
```

## 한계

- 계산은 서버가 한 것을 그대로 보여 준다. 기준금리 변화폭만큼 대출·예금 금리가 바뀌고 잔액 전체에 바로 적용된다는 가정이며, 고정금리 대출·만기가 남은 예금·가산금리 변화는 빠져 있다. 전망이 아니다.
- 확률은 다음 회의의 결정 방향(인하·동결·인상)에 대한 모형 확률이다. 변경 폭이 0.25%p라는 것은 계산의 가정이라, "확률 가중" 값은 모형 확률과 가정을 곱한 참고값이다.
- 직업군과 통계 분류의 대응은 근사다. 근거와 빠진 부분은 서버가 준 문장을 카드마다 적는다. 프리랜서·스타트업처럼 통계 분류가 없는 직업군은 가까운 분류로 대신한다.
- 대표 계산은 직업군마다 종류가 다르다(매출액 대비, 소득 대비, 금액). 종류가 다른 값끼리는 견줄 수 없어 정렬하지 않는다.
- 통계 이름·대응 근거·공식 문장은 서버가 한국어로만 준다. 영어 화면에서도 그 부분은 한국어로 남고, 한국어 밖의 언어는 영어 문구를 쓴다.
- 통계의 시계열(`GET /v1/indicators/{id}/series`)은 아직 그리지 않는다. 카드에는 최신 값과 과거 시점 대비 변화만 있다.
- 가정을 고르는 단추의 클릭 동작은 `e2e/flow.spec.ts`의 직업군 시험이 브라우저에서 확인한다(인상·인하·동결·확률 가중을 차례로 눌러 눌린 상태, 설명 문장, 대표 계산 값이 바뀌는지와 접힌 통계 펼치기).
