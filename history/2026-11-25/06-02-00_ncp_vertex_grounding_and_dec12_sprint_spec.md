# 작업 기록: 12월 12일 마감 스프린트 및 NCP + GCP Vertex Search Grounding 체리피킹 설계·실증·스펙 반영

- **작업 일시**: 2026-11-25 06:02 (KST)
- **대상 파일**:
  - `.kiro/specs/macro-intelligence/requirements.md`
  - `.kiro/specs/macro-intelligence/design.md`
  - `.kiro/specs/macro-intelligence/tasks.md`
  - `docs/ncp-vertex-grounding-architecture.md` (신규 아키텍처 가이드)

---

## 1. 목표 및 사용자 요청 프롬프트

- **목표**:
  1. 프로젝트 실제 마감일(**2026-12-12**)에 맞춰 **이번 주(11/25~11/30) 안에 Claude Ultra·Gemini를 집중 투입해 최소 MVP 전체(`M0`~`M4`)를 구현·검증 완주**하는 17일 초단기 스프린트 계획으로 재편한다.
  2. 선행 `court` 프로젝트(`C:\Users\전재현\Kiro folder\court\history`)의 구축 이력을 조사하고, **네이버 클라우드 플랫폼(NCP) 메인 호스팅 + GCP Vertex AI Google Search Grounding 체리피킹** 아키텍처를 설계한 뒤 실제 GCP 환경에서 작동 가능 여부와 잠재 장애 요인을 실측 검증하여 스펙에 반영한다.
- **사용자 프롬프트 원문**:
  > 사실 프로젝트가 12월 12일까지라서 나는 이번주 안에 클로드 울트라랑 제미나이 돌려서 일단 최소 mvp 다 만들어서 검증 및 끝내볼 생각이야. 그리고 추가로 아키텍쳐는 일단 네이버 클라우드에다가 띄울거고 google search grounding 기능만 google 클라우드 vertex ai 써서 체리피킹할까 하는데 그 부분도 한 번 설계해주고 작동에 문제 없는지 확인하고 검증해. 아마 이전에 내가 구글 클라우드 court 프로젝트 파일인가 거기 history 뒤져보면 썼던 내용이 있을거야 그거 확인해서 참고하고 진행해줘

---

## 2. STEP별 작업 내용

1. **STEP 1 — 선행 `court` 프로젝트 이력 및 코드 조사**
   - `C:\Users\전재현\Kiro folder\court\history\2026-11-24\00-33-00_vertex-ai-google-search-vercel-deploy.md`, `00-41-00_passcode-gate-and-gcp-budget-alert.md`, `docs/api/vertex-ai-integration.md`, `ai-판사---승소-확률-분석기/api/_lib/vertex.ts` 전수 확인.
   - 핵심 선행 경험 확보: ① GCP 정적 서비스 계정 키 발급 차단(`iam.disableServiceAccountKeyCreation`), ② Vercel OIDC + GCP Workload Identity Federation(`vercel-pool` / `vercel-provider`), ③ 환경변수 `\r\n` 개행 오염 시 STS `400` 에러, ④ `SHA-256 + timingSafeEqual` 상수 시간 인증, ⑤ KRW 결제 통화 예산(`14000KRW`) 설정.

2. **STEP 2 — 실제 GCP 프로젝트(`my-project-crypto-496705`) 대상 Search Grounding 작동성 실측 검증**
   - **조직 정책 확인**: `constraints/iam.disableServiceAccountKeyCreation: enforced: true` 활성 상태 실증 확인(정적 `key.json` 방식 사용 불가 확정).
   - **리전 및 모델 가용성 실측**: `asia-northeast3`(서울) 및 `gemini-2.5-flash`(`us-central1`/`global`)는 모두 `HTTP 404 Not Found` 반환 확인 → **`location="global"` + `model="gemini-3-flash-preview"`** 조합에서 `HTTP 200 OK` 정상 동작 확인.
   - **지연 시간 및 응답 스키마 실측**: 한국은행 기준금리 쿼리 실행 시 다중 검색(4쿼리) 포함 **`29.56초`** 소요 확인, `groundingChunks`(10건, `uri/title/domain`), `searchEntryPoint.renderedContent=True` 정상 반환 확인.
   - **WIF 허용 조건(`attributeCondition`) 잠금 발견**: 현재 `vercel-provider`가 `assertion.project_id=='prj_mngPQfokczrbDzbWSRf44Pr1szH3'`(`court1` 전용)으로 제한되어 있어, `macro-intelligence-demo`(`prj_XaZjGZMZ9ghq9cSwu6GjkqCa44aA`)에서 호출 시 `attribute-condition` 업데이트(또는 전용 provider 추가)가 필수임을 사전 포착함.

3. **STEP 3 — 스펙 3종(`requirements.md`, `design.md`, `tasks.md`) 및 가이드 문서(`docs/`) 반영**
   - **구성 N(NCP 메인 + AITestbed 추론 + GCP Vertex Search Grounding 체리피킹)**을 MVP 기본 확정 아키텍처로 승격 반영(Req 23.1~23.8, `design.md` 아키텍처 다이어그램 및 구성 N 상세, `tasks.md` `1.4`, `1.4a`, `11.4n`).
   - **12월 12일 마감 17일 스프린트 로드맵**: Sprint 1(이번 주 11/25~11/30 내 `M0`~`M4` 최소 MVP 전 과정 완주) + Sprint 2(12/01~12/12 실운영 L1 재보정·10~30명 검증·최종 보고서 `M5`)로 재구성.
   - `docs/ncp-vertex-grounding-architecture.md` 작성 및 `verify_specs.py` 무결성 검증(요구사항 35개, 태스크 87개, 오류 0건) 통과.

---

## 3. 시행착오 및 해결 과정

- **1차 실측 시 30초 타임아웃 발생 원인 규명**: 처음 `timeout=30` 및 `timeout=20`으로 호출했을 때 타임아웃이 발생해 원인을 추적한 결과, `gemini-3-flash-preview`가 Google Search 4개 쿼리를 연쇄 실행하고 종합 추론하는 데 약 **29.5초**가 걸리기 때문임을 확인함(`timeout=55`로 재실행하여 `29.56s` `HTTP 200 OK` 실증). 이를 통해 "29초 제한 동기 게이트웨이에 직결하면 운영 중 504 장애가 난다"는 핵심 사실을 구현 전에 발견하여 비동기 배치 사전 캐싱(타임아웃 75s) 구조로 선제 반영함.
- **서울 리전(`asia-northeast3`) 미지원 확인**: 문서상 추측으로 서울 리전을 가정하지 않고 실제 호출해 본 결과 `404`임을 확인하여 `global` 엔드포인트 고정 및 전송 전 한국형 PII 마스킹 요건을 결합함.

---

## 4. 3년차 개발자가 쉽게 이해할 수 있는 관련 핵심 지식 설명

### ① 멀티클라우드에서 서비스 계정 키 없이(Keyless) 연동하는 WIF 브리지 패턴
보안 수준이 높은 GCP 프로젝트에는 `constraints/iam.disableServiceAccountKeyCreation` 정책이 걸려 있어 `service-account.json` 키 파일을 아예 만들 수 없습니다. 이때 네이버 클라우드(NCP)처럼 GCP 외부에 있는 서버에서 Vertex AI를 부르는 실무 해법은 두 가지입니다.
1. **OIDC 브리지 재사용(단기 구축 최적)**: 이미 OIDC 토큰(`x-vercel-oidc-token`)을 자동 발급해 주는 Vercel에 얇은 프록시 API(`/api/grounding`) 하나를 두고, NCP 서버와 Vercel 사이만 `HMAC / SHA-256 + timingSafeEqual` 비밀 헤더로 잠그는 방식입니다. 기존 `vercel-pool`의 `attributeCondition`에 새 Vercel 프로젝트 ID만 추가하면 5분 만에 무키(Keyless) 연동이 끝납니다.
2. **Self-Hosted OIDC Issuer(직접 호출)**: NCP 서버의 HTTPS 도메인 아래에 공개키 목록(`/.well-known/jwks.json`)을 정적 파일로 올려두고 GCP WIF에 등록하면, NCP 서버가 스스로 서명한 JWT를 GCP STS에 제시해 임시 토큰을 직접 발급받을 수 있습니다.

### ② Search Grounding의 지연 시간(Latency)과 진실 원천(SSOT) 분리 원칙
LLM에 실시간 웹 검색(`googleSearch`)을 붙이면 일반 추론(2~4초)과 달리 **"검색어 생성 → 다중 웹 크롤링/검색 → 스니펫 독해 → 답변 합성"** 과정을 거치므로 25~35초가 걸립니다. 또한 웹 기사에는 과거 금리(예: 1년 전 수치)나 애널리스트 전망치가 섞여 있어 숫자가 오염될 수 있습니다. 따라서 금융 시스템에서는 **① 정량 숫자는 공식 통계 API(ECOS·FRED)만 믿고(Single Source of Truth), ② Search Grounding은 백그라운드 배치에서 미리 호출해 정성적 배경 설명과 출처 링크 보강용으로만 캐싱해 쓰는 아키텍처**가 속도와 정확도를 동시에 잡는 정석입니다.
