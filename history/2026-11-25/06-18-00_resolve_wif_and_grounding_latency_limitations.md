# 작업 기록: GCP WIF 프로젝트 허용 실반영 및 Vertex Search Grounding 초저지연(`29.6s → 4.7s` / 캐시 `2.5ms`) 브리지 구축·배포 완료

- **작업 일시**: 2026-11-25 06:18 (KST)
- **구현 및 수정 파일**:
  - `macro-intelligence-demo/api/grounding.ts` (신규 Keyless WIF + 초저지연 Search Grounding 서버리스 브리지)
  - `macro-intelligence-demo/vercel.json` (신규 API 함수 `maxDuration: 30` 및 SPA 리라이트)
  - `vertex_grounding_client.py` (신규 NCP용 Python 클라이언트 + SQLite WAL 2계층 SWR 캐시 + PII 마스킹 + 일일 하드캡)
  - `tests/test_vertex_grounding_client.py` (신규 단위·엣지·Windows 파일 핸들 해제 테스트 6건)
  - `.env.example` (브리지 환경변수 템플릿 추가)
  - `.kiro/specs/macro-intelligence/{requirements.md, design.md, tasks.md}`, `docs/ncp-vertex-grounding-architecture.md` (완료 상태 및 실측 수치 반영)

---

## 1. 목표 및 사용자 요청 프롬프트

- **목표**: 직전 검증의 `Known Limitations` 2가지를 문서 수준이 아니라 실제 클라우드 설정·코드 구현·프로덕션 배포·E2E 검증으로 완전히 해소한다:
  1. `macro-intelligence-demo` Vercel 프로젝트(`prj_XaZjGZMZ9ghq9cSwu6GjkqCa44aA`)를 GCP WIF(`vercel-pool`) 및 서비스 계정 IAM 바인딩에 실제 등록하고 프로덕션 브리지를 가동한다.
  2. `gemini-3-flash-preview + googleSearch` 단건 호출 지연(`29.56초`)의 원인을 찾아 실시간 동기 직결이 가능한 수준(`~3.5~4.7초`)으로 단축하고 SWR 캐시를 결합한다.
- **사용자 프롬프트 원문**:
  > Known Limitations:                                                               
  >     - macro-intelligence-demo의 Vercel 프로젝트                                      
  >     ID(prj_XaZjGZMZ9ghq9cSwu6GjkqCa44aA)를 기존 GCP vercel-provider의                
  >     attributeCondition에 추가(또는 별도 provider 생성)하는 1회 명령 실행이 1.4a 구현 
  >     시 필요함                                                                        
  >     - gemini-3-flash-preview + googleSearch 단건 호출에 약 25~35초가 소요되므로      
  >     실시간 동기 직결 대신 배치 사전 캐싱을 기본 경로로 사용해야 함 그래 이 부분 좀 해결해줘

---

## 2. STEP별 작업 내용

1. **STEP 1 — 지연 시간(`29.56초`) 원인 규명 및 초저지연(`3.54초`) 설정 도출**
   - `gemini-3-flash-preview`가 기본적으로 `thinkingLevel="HIGH"`로 동작하면서 수천 토큰의 내부 추론과 4회 연쇄 검색을 수행해 30초 가까이 걸렸음을 규명함.
   - `generationConfig: { thinkingConfig: { thinkingLevel: "MINIMAL" }, maxOutputTokens: 512, temperature: 0.1 }` + 단건 핵심 검색 시스템 지시문을 적용해 재측정한 결과, 동일 한국은행 금통위 질의에서 **`3.54초`** 만에 `groundingChunks` 및 `searchEntryPoint` 위젯까지 정상 반환됨을 실증함.

2. **STEP 2 — GCP Workload Identity Federation 2중 잠금 해제 (`court1` 무중단 보존)**
   - `court1`(`prj_mngPQfokczrbDzbWSRf44Pr1szH3`)과 `macro-intelligence-demo`(`prj_XaZjGZMZ9ghq9cSwu6GjkqCa44aA`)가 동일 Vercel 팀(`jaes-projects-c1a03e94`) 소속임을 확인.
   - ① `vercel-provider`의 `attributeCondition`을 두 프로젝트 ID 모두 허용하도록 업데이트.
   - ② `vertex-ai-client@my-project-crypto-496705.iam.gserviceaccount.com`의 `roles/iam.workloadIdentityUser` 바인딩에도 `prj_XaZjGZMZ9ghq9cSwu6GjkqCa44aA` `principalSet`을 추가(이를 빠뜨리면 IAM Credentials 2단계에서 `403`이 발생하는 함정을 사전 예방).

3. **STEP 3 — Vercel Keyless 브리지(`api/grounding.ts`) & NCP Python 클라이언트(`vertex_grounding_client.py`) 구현**
   - `api/grounding.ts`: 상수 시간 시크릿 검증(`SHA-256 + timingSafeEqual`, 시크릿 미설정 시 `503` Fail-Closed), 한국형 PII 마스킹, Vercel OIDC → GCP STS → IAM Credentials 토큰 교환, `thinkingLevel="MINIMAL"` 기본 적용, `groundingMetadata` 전체 추출 구현.
   - `vertex_grounding_client.py`: SQLite WAL 2계층 캐시(Fresh 6h `< 5ms` + Stale-While-Revalidate 48h 백그라운드 자동 갱신), 일일 20회 하드캡, 실패 호출 시 쿼터 자동 환불, 공식 통계 덮어쓰기 금지 플래그(`officialStatsOverrideAllowed=False`) 구현.

4. **STEP 4 — Vercel 프로덕션 배포 및 실환경 E2E·단위 테스트 검증**
   - `macro-intelligence-demo` 프로젝트에 `oidcTokenConfig: { enabled: true, issuerMode: "team" }` 및 암호화 시크릿 환경변수를 등록하고 `https://macro-intelligence-demo.vercel.app/api/grounding` 프로덕션 배포 완료.
   - 실서비스 E2E 검증 통과: `GET -> 405`, 무인증 `POST -> 401`, 오인증 `POST -> 401`, 빈 쿼리 `POST -> 400`, 실호출 `POST -> 200 OK` (**왕복 `4,962ms` / 브리지 내부 `4,676ms`, `chunks=3`, `searchEntryPoint=True`**), 캐시 재호출 **`2.51ms`**.
   - `pytest` 단위 테스트 6건 및 프론트엔드 `vitest` 394건 전수 통과 확인 후 `tasks.md` `1.4a`를 `[x]` 완료 처리.

---

## 3. 시행착오 및 해결 과정

- **Windows SQLite 임시 디렉터리 삭제 잠금(`WinError 32`) 해결**: E2E 스크립트 종료 시 `TemporaryDirectory` 정리 과정에서 `with sqlite3.connect(...) as conn:`이 트랜잭션만 종료하고 파일 핸들은 닫지 않아 Windows에서 `WinError 32`가 발생하는 현상을 발견함. `GroundingCacheStore`에 `@contextlib.contextmanager` 기반 `_session()`(`finally: conn.close()`)을 도입하고 Windows 핸들 해제 회귀 테스트(`test_sqlite_handle_releases_cleanly_on_windows`)를 추가하여 완벽히 해결함.

---

## 4. 3년차 개발자가 쉽게 이해할 수 있는 관련 핵심 지식 설명

### ① Gemini 3 계열 모델의 `thinkingLevel`과 Search Grounding 지연 시간의 관계
최신 추론형 모델(`gemini-3-flash-preview` 등)은 기본값으로 깊은 사고(`thinkingLevel: "HIGH"`)가 켜져 있습니다. 여기에 `googleSearch` 도구를 붙이면 모델이 *"생각 → 1차 검색 → 결과 읽고 다시 생각 → 2차·3차 검색 → 종합 추론"* 루프를 돌아 단순 사실 확인에도 30초가 걸립니다.
반면 거시경제 뉴스·정책 사실 확인처럼 빠른 검색 요약이 목적일 때 `thinkingConfig: { thinkingLevel: "MINIMAL" }`로 사고 오버헤드를 끄고 시스템 프롬프트에서 단일 핵심 검색을 지시하면, **정확한 검색 출처(`groundingChunks`)는 그대로 얻으면서 응답 속도는 30초에서 3.5~4.6초로 약 7~8배 빨라집니다.**

### ② Stale-While-Revalidate (SWR) 캐시 패턴
HTTP RFC 5861에서 유래한 **SWR**은 "캐시가 약간 오래되었더라도(`fresh_ttl` 경과, `stale_ttl` 이내) 사용자에게는 일단 2ms 만에 기존 캐시 데이터를 즉시 돌려주고, 뒤에서 백그라운드 스레드가 조용히 새 데이터를 받아와 캐시를 갈아끼우는 기법"입니다. 이를 적용하면 첫 호출자조차 느린 응답을 겪을 확률이 극도로 낮아져 실시간 UX와 외부 API 비용 절감을 동시에 달성할 수 있습니다.
