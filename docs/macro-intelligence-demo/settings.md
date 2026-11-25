# 화면 설정: 진단 국가·글로벌 기준·다국어·라이트/다크 (`components/Settings.tsx`)

## 기능 (What)

헤더 오른쪽의 설정 막대와, 모든 탭 맨 위의 "국가 진단 요약" 띠입니다.

- **진단 국가**: 한국, 미국, 일본, 중국, 유로존(`EU`), 터키, 브라질 (`data/countries.ts`)
- **글로벌 기준**: 미국, 중국, 유로존, 일본 중 선택. 예: 진단 국가 터키 + 기준 미국
- **언어**: 한국어, English, 日本語, 简体中文, Türkçe (`data/i18n.ts`)
- **화면 모드**: 라이트 / 다크 버튼

국가 진단 요약 띠는 진단 국가의 중앙은행, 정책금리, 물가, 성장률, 실업률, 경기 스트레스 점수와 단계, 그리고 기준 국가 대비 금리차와 통화 교차 변화율(1개월)을 보여줍니다.

## 왜 필요한지 (Why)

한국 외 국가도 같은 틀로 진단하는 서비스로 넓히기 위한 화면 구조입니다. 국가를 바꿔도 탭 구성과 계산 규칙은 같고 국가 프로필(데이터)만 바뀌는 구조를 데모에서 먼저 보여줍니다. 다국어와 테마는 해외 사용자와 다양한 사용 환경을 위한 기본 기능입니다.

## Output

### `lib/country.ts`

| 함수 | 입력 → 출력 | 예외 |
| --- | --- | --- |
| `countryStress(z)` | `{ inflation, growth, labor, credit, fx }` Z-score → `{ score 0~100, level }`. 가중치 0.25/0.25/0.2/0.15/0.15, 나쁜 방향(물가·신용 high, 성장·고용·통화가치 low)만 셈 (`stressIndex` 재사용) | 비유한 z |
| `rateGapPp(s, r)` | 진단 국가 − 기준 국가 정책금리(%p) | 비유한 값 |
| `crossFxChangePct(s, r)` | 두 통화의 대미 달러 변화율(%) → `(1+s)/(1+r) − 1` (%, 소수 첫째 자리). 양수 = 진단 국가 통화 강세 | −100% 이하, 비유한 값 |

```ts
rateGapPp(39.5, 4.25)          // 터키 vs 미국 → 35.25
crossFxChangePct(-2.1, -0.9)   // 원화 vs 유로 → −1.2
```

### `data/countries.ts`

- `CountryProfile { code, flag, currency, centralBank, policyRate, cpiPct, gdpPct, unemploymentPct, fxVsUsd1m, z, headline: { ko, en } }`. 한국·미국 정책금리는 `mock.ts`의 BOK·Fed 값을 파싱해 씁니다. 나머지 국가는 예시 값입니다.
- `countryName(code, htmlLang)`: `Intl.DisplayNames`로 화면 언어에 맞는 국가 이름. 실패하면 코드를 반환합니다.

### `data/i18n.ts`

- `LANGS`, `DICTS`(7개 언어 × 공통 UI 키. 국가·언어 추가 방법은 countries-and-languages.md), `translate(lang, key)`, `tabKey(id)`, `isLang()`
- 번역 범위: 헤더 소개, 면책 배너, 탭 이름, 푸터, 설정, 국가 요약, 관심 자산 UI. 탭 본문(분석 문장)은 데모에서 한국어 원문이며, 다른 언어를 고르면 그 사실을 국가 요약 띠에 표시합니다.

### `components/Settings.tsx`

- `SettingsContext`·`useSettings()`: `{ lang, country, reference, theme, t, htmlLang }`
- `readPref`/`writePref`: `localStorage`에 `mi.lang`, `mi.country`, `mi.reference`, `mi.theme`(그리고 `Markets.tsx`의 `mi.watchlist`)만 저장합니다. SSR이나 저장소 차단 환경에서는 예외를 삼키고 기본값을 씁니다.
- `App.tsx`의 `loadSettings`: 저장값을 `isLang`·`isCountryCode`·기준 국가 목록으로 검증하고, 테마 저장값이 없으면 `prefers-color-scheme`을 따릅니다. 선택이 바뀌면 `document.documentElement`의 `data-theme`과 `lang` 속성을 갱신합니다.
- 테마 CSS: `styles.css`의 `:root[data-theme='light']`가 색 변수와 배지·배너·코드 블록 등 하드코딩 색을 덮어씁니다.

## 테스트

`src/data/settings.test.tsx`, `src/lib/country.test.ts`

- 모든 언어에 모든 키가 비어 있지 않게 있는지, 모든 탭 이름 번역
- 국가 코드 중복·스트레스 입력 유효성, BOK·Fed 값 재사용, 잘못된 코드 거부, `Intl` 실패 시 코드 반환
- 영어 설정에서 영어 배너·관심 자산 버튼 렌더링, 터키+미국 선택 시 CBRT·39.5%·35.25%p와 "국가 조합의 예시(Mock) 데이터" 안내 표시
- 7개 언어 × 11개 탭 SSR 렌더링

## 한계

- 한국 외 국가 수치는 예시입니다. 국가를 바꾸면 모든 탭이 그 국가 조합의 예시 데이터로 바뀝니다([dataset.md](dataset.md)). 실제 국가별 파이프라인은 tasks 13.
- 테마 전환은 첫 렌더 후 적용되어, 라이트 모드 저장 사용자는 새로고침 시 잠깐 다크 화면이 보일 수 있습니다.
- 브라우저로 두 모드의 화면과 명암비를 직접 확인하지 않았습니다(요구사항 29의 자동 검사는 tasks 13.5).

관련 문서: [markets.md](markets.md), [README.md](README.md), 요구사항 26~29
