# macro-intelligence-demo

## 기능 (What)

Macro Intelligence 최종 결과물의 화면 시안을 보여주는 정적 웹 데모입니다. 백엔드 없이 예시(Mock) 데이터와 브라우저 안의 계산만으로 동작하고, Vercel에 정적 사이트로 배포합니다.

화면은 12개 탭으로 구성됩니다. URL 해시(`#simulator` 등)로 특정 탭을 바로 열 수 있습니다.

| 탭 | 해시 | 내용 |
| --- | --- | --- |
| 대시보드 | `#dashboard` | 예측 대상 3종(한국은행·Fed·원/달러), 조기경보 게이지, 1M~12M 확률, 6대 축 요약, 조기경보 카드, 브리핑, 시나리오 확률 |
| 전세계 전망·리포트 | `#global` | 7개 경제권 합산 요약(GDP 가중 스트레스·정책 기조 지수·기조 분포), 국가별 표, 주시 조건, 선택 국가 상세, PDF로 저장(브라우저 인쇄) (→ global.md) |
| 근거 탐색 | `#agents` | 정책 압력 지수, 6개 에이전트 카드(지표·스파크라인), What-if 판단 가정, 뉴스-지표 교차검증, 정형 JSON 예시 |
| 시나리오·전망 | `#scenarios` | Base·Hawkish·Dovish·Crisis 카드, 금리 경로 차트, 전파 경로, 자산 영향 방향표(요약) |
| 자산시장 영향 | `#markets` | 주식·코인·원자재 9종의 시나리오별 조건부 범위, 확률 가중 중앙값, 전파 경로·과거 사례·위험, 국내·미국 업종별 영향, 자산 간 연결 고리 (→ markets.md) |
| 정책 진단·제언 | `#advisory` | 국내·대외 경기 스트레스 점수, 원인 분석, 비판적 평가, 정부 정책 점검(한국·미국), 총재급 가상 연설(한국은행·연준), 우선순위별 해결 방안, 조건부 정책 경로 (→ policy.md) |
| 직업군별 영향 | `#occupations` | 현재 금리와 12개월 시나리오별로 유리·불리한 직업군, 변화 방향, 직업군별 대응 방법 (→ policy.md) |
| 가계·개인 행동 진단 | `#household` | 가계 행동 지표, 행동 패턴(영끌·변동금리 쏠림·빚투·카드론·갭투자)별 지양 행동과 대안, 영끌 스트레스 테스트(DSR), 자가 점검 (→ household.md) |
| 대출·자산 시뮬레이션 | `#simulator` | 대출·예금 조건 입력 → 시나리오별 12개월 이자, 기대값, 변동/고정 비교 |
| AI 질의응답 | `#ask` | 예시 질문과 직접 입력. 키워드 라우팅으로 근거 데이터 기반 답변 |
| 신뢰도 검증 | `#backtest` | 모델별 Brier Score, 확률 보정 도표, 샘플 예측 이력 채점 |
| 아키텍처 | `#architecture` | 레이어 구성, 클라우드-로컬 하이브리드, 인프라 구성 A~E별 기능 보장 표, 수집 현황, 로드맵, vintage 스키마 |

## 왜 필요한지 (Why)

본격 개발 전에 멘토와 주변 사람에게 "최종적으로 무엇을 만드는지"를 링크 하나로 보여주기 위해서입니다. 화면에서 쓰는 타입과 계산 함수는 이후 실제 서비스에서 그대로 이어 쓰도록 설계했습니다. 실제 구현과의 대응은 `.kiro/specs/macro-intelligence/design.md`의 "공개 데모 UI와 실제 구현의 대응" 표를 봅니다.

## Output

- `npm run build` → `dist/` 정적 파일(`index.html`, JS 약 312KB, CSS 약 14KB)
- 서버 통신, 쿠키 사용 없음. 브라우저 `localStorage`에는 화면 설정(언어·진단 국가·기준 국가·테마·관심 자산 id 목록)만 `mi.` 접두사로 저장합니다. 시뮬레이터·스트레스 테스트 입력값은 메모리에서만 계산합니다.
- 상단 설정: 진단 국가·글로벌 기준·언어(5개)·라이트/다크 (→ settings.md)
- 외부 요청은 Pretendard 웹폰트 CDN 하나뿐입니다. 폰트를 못 받으면 시스템 한글 폰트로 표시됩니다.
- `index.html`에 `noindex`를 넣어 검색엔진 노출을 막았습니다.

## 구조

```text
macro-intelligence-demo/
├─ index.html
├─ public/favicon.svg
├─ vite.config.ts          # React 플러그인, Vitest 설정(globals)
└─ src/
   ├─ main.tsx             # 진입점
   ├─ App.tsx              # 헤더·면책 배너·탭 전환(URL 해시)
   ├─ styles.css
   ├─ data/mock.ts         # 예시 데이터와 타입 (→ data.md)
   ├─ data/policy.ts       # 정책 진단·직업군 영향 예시 데이터 (→ policy.md)
   ├─ data/household.ts    # 가계·개인 행동 진단 예시 데이터 (→ household.md)
   ├─ data/markets.ts      # 자산시장 영향 예시 데이터, 관심 자산 카탈로그 (→ markets.md)
   ├─ data/countries.ts    # 국가 프로필 7개 (→ settings.md)
   ├─ data/countryPacks.ts # 국가별 서술 팩 (→ dataset.md)
   ├─ data/dataset.ts      # 국가 조합별 전 탭 데이터 조립, useData()로 사용 (→ dataset.md)
   ├─ data/global.ts       # 7개국 합산 전세계 리포트 (→ global.md)
   ├─ lib/global.ts        # 정책 기조 판정·GDP 가중 기조 지수 (→ global.md)
   ├─ data/i18n.ts         # UI 문구 7개 언어 사전 (→ settings.md)
   ├─ lib/country.ts       # 국가 스트레스·금리차·통화 교차 변화율 (→ settings.md)
   ├─ lib/markets.ts       # 확률 가중 중앙값·상승 확률 (→ markets.md)
   ├─ lib/finance.ts       # 결정론적 계산 (→ finance.md)
   ├─ lib/policy.ts        # 경기 스트레스 점수·직업군 기대 점수 (→ policy.md)
   ├─ lib/format.ts        # 숫자 표시 형식
   ├─ lib/qa.ts            # 데모 질의응답 라우터 (→ qa.md)
   └─ components/          # 탭별 화면, 공용 UI, SVG 차트
```

차트는 외부 라이브러리 없이 SVG와 CSS로 그립니다(`components/charts.tsx`). 의존성은 React와 빌드·테스트 도구뿐입니다.

## 실행 방법

```bash
cd macro-intelligence-demo
npm install
npm run dev       # 개발 서버
npm test          # Vitest 단위·계약·SSR 스모크 테스트
npm run build     # tsc 타입 검사 + 프로덕션 빌드
npm run preview   # dist 미리보기 (http://localhost:4173)
```

## 테스트

| 파일 | 대상 |
| --- | --- |
| `src/lib/finance.test.ts` | 상환액, 대출 시뮬레이션, 예금 이자, 기대값, Brier Score, 퍼센트 반올림, 압력 지수, 확률 변환, 시나리오 비교 (정상·경계·잘못된 입력) |
| `src/lib/format.test.ts` | 원화·퍼센트·부호 표시 |
| `src/lib/qa.test.ts` | 주제별 라우팅, 투자 권유 차단 우선순위, 길이 제한 |
| `src/data/mock.test.ts` | 확률 합 100%, 시나리오 경로와 3M 확률 일치, 가중치 합 1 |
| `src/App.test.tsx` | 7개 탭 SSR 렌더링, 면책 문구 표시, 연락처 미포함 |

주의: Vitest 5.0.5를 이 Windows 환경에서 쓰면 테스트 파일에서 `import { describe } from 'vitest'`를 할 때 `Cannot read properties of undefined (reading 'config')`로 실패합니다. 그래서 `globals: true`로 전역 API를 씁니다(`tsconfig.json`의 `types`에 `vitest/globals` 포함).

## 관련 문서

- [data.md](./data.md): 예시 데이터 계약
- [finance.md](./finance.md): 계산 함수
- [qa.md](./qa.md): 데모 질의응답
- [live-data.md](./live-data.md): 실데이터 연결 계층, 탭별 실데이터·예시 구분, `real` 묶음 전체 연결
- [real-dashboard.md](./real-dashboard.md): 대시보드·시나리오·시뮬레이션·질의응답의 실데이터 화면(통계적 기준선, 가정 경로, 전파 경로, 자기개선 현황)
- [real-occupations.md](./real-occupations.md): 직업군별 영향 탭의 실데이터 화면(발표 통계와 공식을 밝힌 계산)
- [deploy.md](./deploy.md): Vercel 배포
