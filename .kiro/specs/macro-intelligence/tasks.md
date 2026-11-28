# Implementation Plan — Macro Intelligence

`requirements.md`와 `design.md`를 구현하는 작업 목록이다. 본격 착수 시 Kiro CLI에서 `/spec macro-intelligence`(한 작업씩) 또는 `/spec run macro-intelligence`(범위 선택 실행)로 진행한다. 각 작업은 "구현 → 테스트 → 검증"이 끝나야 완료로 체크한다.

## 일정 개요 및 마일스톤 (2026-12-12 최종 마감 · 이번 주 MVP 조기 완주 17일 스프린트)

최종 마감일(**2026-12-12**, 잔여 약 17일)과 연내 마지막 금통위(11월 말)에 맞추어, **Sprint 1(이번 주 11/25~11/30, 6일) 안에 Claude Ultra·Gemini 병렬 투입으로 수집→추론→백테스트→NCP 배포→웹 연결까지 최소 MVP 전 과정(`M0`~`M4`)을 조기 완주**하고, **Sprint 2(12/01~12/12, 12일)**는 실운영 Live 검증·L1 재보정·10~30명 사용자 검증·최종 보고서 마감(`M5`)에 전념한다.

| 구간 / 일자 | 단계 | 마일스톤 및 완료 판정 기준 |
| --- | --- | --- |
| **Sprint 1 · D1 (11/25~11/26)** | `0.1` 금통위 Live 선동결 + `1` 기반·7대 도구 부트스트랩(`1.1a`) + `1.4a`(완료) + `2` 수집(Airbyte/Python)·SQLite·Elastic 색인 | **M0·M1**: 11월 말 금통위 T-1 스냅샷 동결 기록 + 7대 aitestbed 도구 연결 검증 + ECOS·FRED·의결문(Elastic/FTS5) 수집 완료 |
| **Sprint 1 · D2~D3 (11/27~11/28)** | `3` 결정론 연산 + `4` 6대 에이전트(`aitestbed` + `Sim AI` 비교 실험) + `5` 교차검증 + `6` 순서형 로지스틱·LOO 보정·2축 투영 | **M2**: 6대 `AgentSignal` 추출 + Grounding/뉴스 교차검증 + 3구간·Crisis 확률 산출 및 LOO Temperature Scaling 완료 |
| **Sprint 1 · D4 (11/29)** | `7` 금통위 스냅샷(24~40회) 백테스트 & 4층 지표 + `7.4a` **Superset BI 대시보드** + 자체점검표 1차 | **M3**: 스냅샷 백테스트 리포트 v1 및 Superset 4층 지표·감리 품질 대시보드 완성(RPS, B1·B2 대비 BSS·부트스트랩 신뢰구간 공개) |
| **Sprint 1 · D5 (11/30)** | `8.1~8.3` 핵심 API·`n8n` 경보 + `11.4n` **NCP 배포·Grafana 관제** + `11.4a` **Appsmith 백오피스** + `9.1~9.8` 웹 MVP 연결 | **M4 (이번 주 완주 목표)**: NCP 실서버 + Vercel 대국민 웹 + Appsmith 운영자 콘솔 + Grafana/n8n 관제·알림 End-to-End 가동 |
| **Sprint 2 · W2 (12/01~12/05)** | `10` 비용 계측·캐시·L1 재보정(`w_i`, `T`) + `11.1~11.6` 보안 레드팀·백업 복원 리허설 (+ 여유 시 Should 탭) | 11월 금통위 결과 대조 L1 재보정(Appsmith 승인·포인터 반영) 실증, 인젝션·PII·권유 차단·레이트리밋 전수 통과 |
| **Sprint 2 · W3 (12/06~12/12 마감)** | `12.1~12.4` 소규모 사용자 검증(10~30명) + 피드백 반영 + `Sim AI` 독립 Judge 검증 + 감리 자체점검표 2차·최종 보고서 | **M5 (12/12 최종 마감)**: 과업 완료율 80%+ 달성, 7대 도구 통합 운영 증빙·백테스트·품질 감리 보고서 최종 완료 |

- **인프라 및 7대 개발지원도구 확정안 (구성 N)**: 메인 백엔드·코어 수식·DB(`SQLite WAL + NCP Object Storage 백업`)는 **네이버 클라우드 플랫폼(NCP)**에 배포하고, 에이전트 추론은 **`aitestbed` 게이트웨이**, 실시간 웹 검색 근거는 **GCP Vertex AI(`4.68s` Keyless WIF 브리지 완료)**에서 체리피킹하며, 수집(`Airbyte`)·문서/감사 색인(`Elasticsearch/ELK`)·2계층 스케줄/경보(`n8n`)·에이전트 A/B 실험 및 독립 Judge(`Sim AI`)·백테스트/품질 BI(`Superset`)·운영자 어드민(`Appsmith`)·실시간 관제(`Grafana`)에 **기연동된 7대 aitestbed 개발지원도구를 전면 활용**한다.
- **Post-MVP 공식 이연**: Electron 데스크톱 앱 패키징, 외부 서드파티용 유료 B2B Public API 포털, AWS/GCP 전면 IaC 마이그레이션, 일별 5개년 전수 백테스트, 50~100명 대규모 CBT, RSI L2~L5 무인 자동화는 본 과제 범위(12/12 마감)에서 제외하고 Post-MVP로 공식 이연한다.

## 범위 우선순위 (요구사항 36개 전체 매핑 · 12월 12일 마감 기준)

데모 단계에서 확장된 **전체 요구사항 36개(Requirement 1~36)**를 논문의 성과 관점 "실현성(3-1)"과 **이번 주 MVP 완주 → 12월 12일 마감** 일정에 맞춰 4단계로 구분한다. 데모 화면은 모두 유지하되, 실데이터 백엔드 연결은 반드시 Must(M0~M4) 완주 후에만 다음 단계로 넘어간다.

| 구분 | 범위 | 요구사항 |
| --- | --- | --- |
| **Must (이번 주 M0~M4 구현 + 12/12 M5 검증)** | 한국은행 기준금리 수직 슬라이스(구성 N + 7대 aitestbed 도구 통합): 11월 금통위 Live 스냅샷 선동결 → 수집(`Airbyte`/Python)·vintage 큐레이션 → 결정론 연산 → 의결문 `Elastic`/FTS5 색인·`aitestbed` 6대 에이전트·`Sim AI` 비교/Judge·**GCP Vertex Search Grounding(완료)**·교차검증 → 순서형 로지스틱·LOO 보정·2축 투영 → 4층 백테스트·`Superset` BI → **NCP 실서버 배포**·`n8n` 스케줄/경보·`Grafana` 관제·`Appsmith` 운영자 콘솔·핵심 웹 MVP·BYOK 세션 보안 → L1 재보정·10~30명 검증·감리 대응 | 1~13, 14(14.1~14.5), 15, 16, 17(10~30명), 18, 23(구성 N + 23.1~23.8), 25(25.1~25.2, 25.4 L1), 27.8, 31, 32(웹·질의 보호), 33, 34, **36(36.1~36.8)** |
| **Should (12/01~12/05 여유 시)** | Fed·원/달러 보조 대상, 정책 진단·직업군·가계 행동(한국), 자산시장 영향(기본 9종), 모델 변경 이력 화면 | 19~21, 24, 25.6 |
| **Could (Post-MVP 1차)** | Deep Research 자동화, AWS/GCP 전면 전환(구성 A~D), 관심 자산 실시세·계정 보호, 전세계 리포트 서버 PDF, 테마 자동 검사, RSI L2~L5 승인 루프, 서드파티 Public API 키 포털 | 22, 25.3, 25.5, 26, 29, 30, 32.3, 35 |
| **Later (정식 오픈 이후)** | 다국가 실데이터(미·일·유로존·중국 → 신흥국), 본문 다국어 생성 | 27(27.1~27.7), 28 |

- 원칙: 아래 단계(Should 이하)를 시작하기 전에 **Must의 M3 백테스트 리포트(RPS·BSS)**와 **M4 핵심 웹 MVP**가 먼저 완주되어야 한다. 검증되지 않은 예측 위에 부가 해석·조언 기능을 쌓지 않는다.
- Should·Could·Later 미연결 화면은 데모의 예시 데이터와 `data_source: mock`("예시 데이터") 배지를 상시 표시한다(요구사항 27.8).

## 구현 작업

- [ ] 0. [긴급 · 11월 말 금통위 T-1] 전향적(Live) 예측 스냅샷 1호 선(先)동결
  - [x] 0.1 2026년 마지막 금통위 본회의 직전(T-1) 사전 예측 스냅샷 동결 기록 (체크포인트 M0)
    - 전체 웹 배포 전이라도 현재 확보된 공식 통계(ECOS·FRED 최신 발표치)와 프롬프트·결정론 집계 스크립트로 금통위 T-1 기준 3구간 확률·Crisis 확률을 산출한다.
    - 예측 생성 시각(UTC), 입력 데이터 원본 JSON 및 SHA-256 해시, 모델·프롬프트 버전을 append-only 저장소(및 Git 태그/커밋)에 사후 수정 불가능한 형태로 동결 기록한다.
    - **진행 상태(2026-11-25 06:54 KST)**: 로컬 동결 완료 — `docs/live-track-record/snap_BOK_20261126.json`(`macro/live_snapshot.py`, 문서 `docs/macro/README.md`). 확률 모형은 백테스트 전이라 사전 계수(`prior_ord_logit@v0-uncalibrated`)로 기록했다. 원격 push 완료(`origin/main` 커밋 `fe05775`, 2026-11-25 07:04 KST) — 금통위 발표 전 사전 기록으로 증빙된다.
    - **발견 사항**: 같은 입력(`inputs_hash` 동일)으로 두 번 실행했을 때 에이전트 강도 차이로 인상 확률이 38% → 50%로 달라졌다. 다음 스냅샷부터는 에이전트를 k회(예: 5회) 실행해 `strength` 중앙값을 쓰고 실행 간 편차를 함께 기록한다(tasks 4.1에 반영).
    - _Requirements: 8.3, 13.3, 13.4_

- [ ] 1. 착수 준비와 기존 프로토타입 인벤토리
  - [ ] 1.1 securefin-ai-public 및 워크스페이스 기구축 모듈 인벤토리 작성
    - 수행계획서 2-2 구현 항목(MCP 서버, 가드레일, `gate_eval.py`)과 루트에 기구축된 7대 aitestbed 클라이언트(`airbyte`, `elastic`, `n8n`, `sim`, `superset`, `appsmith`, `grafana`)를 대조해 "재사용 / 수정 / 신규" 표를 만든다.
    - 기존 테스트 전체를 실행해 현재 통과 상태를 기록한다.
    - _Requirements: 전체_
  - [x] 1.1a [Must · 7대 지원도구 통합] aitestbed 7대 개발지원도구 부트스트랩 검증 및 비차단(Non-blocking) 어댑터 연결
    - **완료(2026-11-25)**: `macro/integrations.py`(`call`·`health`) + `tests/test_macro_integrations.py`. 래퍼는 `macro/integrations/` 폴더 대신 단일 모듈로 뒀다(도구별 코드가 아직 없어 폴더가 불필요).
    - **진단에서 드러난 계획과의 차이**(상세: `docs/macro/README.md`): ① Airbyte는 서버 미가동·토큰 만료라 실제로는 사용 불가(진단 스크립트는 "정상"으로 표시) → 수집은 Python 직접 수집이 기본 경로다. ② n8n·Superset·Grafana·Appsmith 클라이언트는 조회 기능만 있어, 워크플로우·대시보드·백오피스는 각 도구 화면에서 만들거나 쓰기 코드를 추가해야 한다. ③ Elasticsearch 클라이언트에 색인 기능이 없어 Dual-Write(`5.2`, `11.3`) 전에 추가가 필요하다. ④ 원격 Superset·Grafana는 NCP의 SQLite 파일을 읽을 수 없으므로 `7.4a`·`11.4n` 전에 데이터 소스 경로(예: Elasticsearch 색인 또는 읽기 전용 API)를 정해야 한다. ⑤ `elk.aitestbed.kr` 연결은 TLS 인증서 검증이 꺼져 있어, 감사 로그를 보내기 전에 켜야 한다. ⑥ n8n Webhook이 NCP 파이프라인을 깨울 때는 공유 시크릿 검증이 필요하다(무인증이면 누구나 LLM 비용을 유발).
    - `python scripts/verify_all_tools.py`로 7대 도구 연결·인증·로컬 ES 데몬(`local_es_server.py`) 자가복구를 검증하고, `macro/integrations/` 아래에 7대 클라이언트 비차단 래퍼(개별 도구 점검·토큰 만료 시 코어 파이프라인 중단 없이 내장 폴백 동작)와 단위 테스트를 구축한다.
    - _Requirements: 36.1~36.8_
  - [x] 1.2 Macro Intelligence 모듈 골격과 설정 분리
    - **완료(2026-11-25)**: `macro/` 패키지 구성, `macro/.env.example`, `macro/requirements.txt`. 설정은 환경변수와 `catalog.yaml`로 분리.
    - `macro/` 패키지(`ingest`, `analytics`, `agents`, `forecast`, `report`, `backtest`)를 만들고 모델 ID·스케줄·임계값을 설정 파일로 뺀다. `.env.example`을 작성한다.
    - _Requirements: 15.1_
  - [x] 1.3 지표 카탈로그 v1 (BOK 대상)
    - **완료(2026-11-25)**: `macro/catalog.yaml`(55개, 활성 51) + `macro/catalog.py` 검증. 실제 조회로 51개 확보 확인(`docs/macro/data.md`).
    - 지표 ID, 원천, 원천 코드, 주기, 단위, 담당 에이전트를 YAML로 정의하고 카탈로그 검증 테스트를 둔다.
    - _Requirements: 1.1, 5.1_
  - [x] 1.4 인프라 구성 N(NCP 메인 + AITestbed 추론 + GCP Vertex 체리피킹) 확정과 LLM Provider 골격
    - **완료(2026-11-25)**: `macro/llm.py`(`AITestbedProvider`, `make_llm`) + `macro/rules.py`(RuleBasedProvider). LLM 없이 끝까지 도는 것을 테스트로 확인. `routing.yaml`은 만들지 않았다(공급자가 하나라 불필요).
    - 기본 구성을 구성 N(NCP Server + SQLite WAL/FTS5 + `AITestbedProvider` + `VertexGroundingProvider`)으로 확정하고 대체 순서를 `routing.yaml`에 정의한다.
    - `LLMProvider` 인터페이스, `AITestbedProvider`(`aitestbed_client.py` 래핑), `RuleBasedProvider`를 구현하고 외부 LLM 없이도 결정론 파이프라인이 끝까지 도는지 테스트한다.
    - _Requirements: 14.5, 23.1, 23.3, 23.4_
  - [x] 1.4a [Must · 체리피킹 핵심 · 배포/검증 완료] GCP Vertex AI Search Grounding Keyless WIF 브리지 및 초저지연 `VertexGroundingClient` 구현
    - GCP `vercel-provider` `attributeCondition` 및 `vertex-ai-client` IAM `workloadIdentityUser` 바인딩에 `prj_XaZjGZMZ9ghq9cSwu6GjkqCa44aA` 등록 완료, Vercel 프로덕션(`https://macro-intelligence-demo.vercel.app/api/grounding`) 배포 및 실호출 검증 완료.
    - `thinkingConfig: { thinkingLevel: "MINIMAL" }` + 단건 검색 지시문으로 콜드 지연을 `29.56초 → 4.68초`(Vertex 단독 `3.54초`)로 단축하고, `vertex_grounding_client.py`에 SQLite WAL 2계층 SWR 캐시(적중 `2.51ms`), 한국형 PII 마스킹, 일일 20회 하드캡·실패 쿼터 환불, 공식 통계 덮어쓰기 차단을 구현·테스트(`tests/test_vertex_grounding_client.py` 6건 + E2E 6건 통과) 완료.
    - _Requirements: 23.1, 23.3, 23.5, 23.6, 23.8_
  - [ ] 1.5 안정성 기반 작업 (참고 자료 검토 반영, design.md "참고 자료 검토 반영"·"운영 안정성과 비용 보호")
    - **진행 상태(2026-11-25)**: 소스별 실호출 점검(`python -m macro.sources`)과 `data_source: live` 필드는 완료. 예산 알림, CI 게이트, 환경 분리는 미착수.
    - 예산 알림(80%)·자동 중지(100%), 에이전트 `limits`, Graph 타임아웃을 1주차에 먼저 설정한다.
    - 공공 API 키(ECOS·KOSIS·FRED·OpenDART 등)를 실제로 한 번씩 호출해 승인 상태를 확인한다(과거 403 승인 실패 이력).
    - 응답 스키마에 `data_source: live | mock | template` 필드를 넣고, 운영 배포에서 mock이면 실패하는 점검을 둔다.
    - "LLM 모듈 → 계산 모듈 import 금지" 정적 검사를 CI에 넣는다.
    - CI 게이트 한 명령(`make check`)을 만든다: 시크릿 스캔(gitleaks 등), pytest·Vitest, lint, typecheck, import 정적 검사. 하나라도 실패하면 PR·배포를 막는다. 의존성은 잠금 파일로 고정한다.
    - Bedrock 모델별 RPM·TPM 쿼터를 확인하고, `ThrottlingException` 지터 백오프와 6노드 동시 호출 상한을 둔다.
    - 환경 분리 뼈대: dev/prod 테이블·버킷 접두사와 IAM Role 분리, AI 코딩 도구 세션에 운영 자격증명 미제공. 위험 명령 차단용 Kiro PreToolUse 훅(`rm -rf`, `Remove-Item -Recurse`, `aws dynamodb delete-table`, `aws s3 rb` 등).
    - 시각 저장 규칙(UTC 저장·KST 표시)과 `schema_version` 필드를 데이터 명세서에 적는다.
    - _Requirements: 14.2, 15.1, 15.6, 27.8, 32.6, 33.1, 33.2, 33.5_
  - [ ] 1.6 품질관리계획서·데이터 명세서 v1과 자체점검표 v0 (감리 대응)
    - **진행 상태(2026-11-25)**: `docs/macro/quality-plan.md` 작성, 자체점검표 판정 갱신(충족 5, 부분 충족 6, 진행 중 13, 미충족 5, 미흡 3, 해당 시점 아님 2). 목표값은 잠정이라 합의 필요. 카탈로그의 이용조건(`terms`)은 114개 중 3개만 기입, 품질 규칙 필드는 없음.
    - 품질 목표·지표(신선도 SLA, 결측, 교차검증 CONFLICT, Brier), 조직·역할(1인이면 역할별 책임과 검토 시점), 점검 주기를 정한다.
    - 지표 카탈로그(1.3)를 데이터 명세서로 겸하고, 이용조건·품질 규칙 필드를 추가한다.
    - `mentor/MacroIntelligence_감리_자체점검표.md`의 판정을 착수 시점 기준으로 갱신한다.
    - _Requirements: 31.1, 31.8_

- [ ] 2. Data Foundation (수집·vintage 저장)
  - [x] 2.1 Observation 저장소와 as-of 조회 — 완료(2026-11-25): `macro/store.py`, `tests/test_macro_store.py`(구성 N이라 SQLite만 구현)
    - 저장소 인터페이스(로컬 SQLite, 운영 DynamoDB), vintage 추가 규칙, `get_as_of(indicator, T)`를 구현한다.
    - 테스트: 수정치가 들어와도 기존 값을 덮어쓰지 않음, as-of 경계 시각, 결측 period.
    - _Requirements: 1.2, 1.3, 1.5_
  - [x] 2.2 ECOS 수집기 (기준금리, CPI, 국고채 3Y·10Y, 원/달러, 가계신용) 및 Airbyte ELT 동기화 어댑터
    - **완료(2026-11-25)**: `macro/collect.py`. ECOS 30개 지표를 2018-06부터 백필. Airbyte는 미가동이라 `trigger_airbyte()`가 비차단으로 건너뛰고 직접 수집이 기본 경로다.
    - 기존 `bok_server` MCP 및 `airbyte_client.py`(`airbyte_trigger_sync` / `airbyte_get_job_status`)를 연동하고, Airbyte 인스턴스 비가동·만료 시 Python 직접 수집기가 동일 vintage 스키마로 수집하도록 재시도·`stale` 처리를 붙인다.
    - _Requirements: 1.1, 1.4, 4.1, 36.1_
  - [x] 2.3 KOSIS 수집기 (고용, 산업생산, 소매판매)
    - **완료(2026-11-25)**: KOSIS 키가 없어 ECOS 재수록 통계로 대체(실업률·취업자 901Y027, 산업생산 901Y033, 소매판매 901Y100).
    - _Requirements: 1.1, 1.4_
  - [x] 2.4 FRED/ALFRED 수집기 (미 CPI·PCE·고용·국채 2Y·10Y), vintage 포함
    - **완료(2026-11-25)**: FRED 공개 CSV로 16개 시리즈 수집. ALFRED vintage는 `FRED_API_KEY`가 없어 미확보 → `revised_fallback` 표시.
    - _Requirements: 1.1, 1.3, 4.1_
  - [ ] 2.4a 한국 과거 금통위 스냅샷(24~40회) 최초 발표치 큐레이션 및 수정치 플래그
    - **진행 상태(2026-11-25)**: 발표 시점은 추정 발표일(`lag_days`)로 맞췄다. 최초 발표치 큐레이션은 하지 않았고 전부 `revised_fallback`으로 표시했다.
    - ECOS·KOSIS API는 과거 시점 조회 시 사후 수정치를 반환하므로, 금통위 24~40회 직전 시점의 핵심 지표(CPI·GDP·고용)를 보도자료/의결문 당시 수치로 보완하고 미확보 항목은 `revised_fallback: true` 플래그로 격리 기록한다.
    - _Requirements: 1.3, 1.5, 13.1_
  - [ ] 2.5 `n8n` 연동 2계층 스케줄 실행기(일일 경량 시세·헬스체크 + 발표 캘린더 Webhook 트리거)와 실행 로그
    - **진행 상태(2026-11-25)**: `python -m macro.pipeline --collect`(일일 실행기), n8n 워크플로우 템플릿(`macro/ops/n8n_daily_workflow.json`), cron 대체 경로 문서화. n8n 등록과 서버 cron 설정은 배포 후 수행.
    - `n8n.aitestbed.kr`(`n8n_client.py`)에 일일 시세 Heartbeat 스케줄과 금통위·CPI 발표 캘린더 Webhook 워크플로우를 등록하고, n8n 장애 시 NCP 내장 스케줄러(APScheduler/Cron)가 자동 대체하도록 구현한다. 단계별 성공·실패·소요 시간을 기록한다.
    - _Requirements: 1.1, 16.1, 16.2, 36.3_
  - [ ] 2.5a 가계 행동 지표 수집 (가계신용, 주택가격전망 CSI, 연령대·금리유형별 대출, 카드론·리볼빙)
    - **진행 상태(2026-11-25)**: 가계신용, 주택가격전망 CSI, 가계대출·주담대 금리 수집. 카드론(FISIS 키 필요)은 `planned`.
    - 월·분기 지표라 vintage·발표일 규칙을 그대로 적용한다. 수집 불가 항목은 카탈로그에 `planned`로 둔다.
    - _Requirements: 21.1, 1.2_
  - [ ] 2.5b Research Ingest: Deep Research 보고서 수동 업로드 경로
    - 업로드 폴더/S3·GCS → 원문 저장(vintage, 프롬프트 버전) → 주장 추출 → 공식 통계 대조. 보고서 속 지시문 무시 테스트, 출처 없는 수치 폐기 테스트.
    - _Requirements: 22.1~22.5_
  - [ ] 2.5c 시장 데이터 수집기 (지수·업종·외국인 순매수, BTC·ETH, WTI·금·구리, 신용융자)
    - **진행 상태(2026-11-25)**: KOSPI·KOSDAQ·외국인 순매수, S&P 500·나스닥, BTC·ETH, WTI·브렌트·구리 수집. 금·신용융자는 `planned`.
    - KRX·FRED·EIA·업비트·거래소 공개 시세·World Bank 순으로 연결하고, 유료 원본은 무료 대체 지표로 시작한다. 소스 목록은 `Macro_Intelligence_데이터소스_목록.txt`.
    - _Requirements: 4.1, 24.1_
  - [ ] 2.6 체크포인트 M1: 금통위 스냅샷(24~40회) vintage 데이터셋 및 2계층 수집 검증 완료
    - **진행 상태(2026-11-25)**: 수집·vintage 저장은 검증. 최초 발표치 미확보(2.4a)로 M1은 조건부.

- [ ] 3. Macro Analytics (결정론적 연산)
  - [x] 3.1 YoY·MoM·추세·가속도·Z-score 함수
    - **완료(2026-11-25)**: `macro/analytics.py`.
    - 테스트: 결측값, 기간 부족, 0으로 나누기, 주기 혼합.
    - _Requirements: 2.1_
  - [x] 3.2 Surprise와 `model_surprise` (컨센서스가 없을 때 처리)
    - **완료(2026-11-25)**: `analytics.surprise`, `model_surprise`.
    - _Requirements: 2.2_
  - [x] 3.3 Feature 생성기
    - **완료(2026-11-25)**: `macro/features.py`(as-of 조회, 재현성 테스트 포함).
    - 대상별 feature 묶음을 입력 vintage ID와 함께 저장하고, 같은 입력이면 같은 출력이 나오는지 재현성 테스트를 둔다.
    - _Requirements: 2.3_

- [ ] 4. 6대 Analyst Agents 및 정책결정자 행동 패턴 모델링 (선행: `5.1`~`5.2` 의결문 수집·색인)
  - [x] 4.1 `AgentSignal` JSON Schema 및 4대 안전장치 구현
    - **완료(2026-11-25)**: `macro/agents.py` v2: 스키마·수치 근거 검증, 재시도 후 결측, 입력 텍스트 격리, `run_agent_k`(k회 실행 중앙값).
    - `direction`, `strength`, `trend`, `key_drivers`, `rationale` 공통 규격 강제.
    - 4대 안전장치: ① 도메인 격리(에이전트별 전용 도구만 접근), ② 수치 Grounding 검증(미인용 수치 거부), ③ 스키마 재시도 2회 후 결측(`abstain=true`) 처리, ④ 뉴스 교차검증 연동 인터페이스(`5.5`에서 규칙 결합).
    - _Requirements: 5.1, 5.2, 5.3_
  - [x] 4.2 물가(inflation, 25%) & 성장(growth, 15%) 에이전트 프롬프트 v2
    - **완료(2026-11-25)**: 프롬프트 v2(`AGENT_ROLES`).
    - 물가: CPI/Core CPI 목표치(2%) 안착 여부 및 서프라이즈 분석.
    - 성장: 반도체·수출 경기와 민간소비 양극화(K자형) 및 내수 모멘텀 진단.
    - _Requirements: 5.1_
  - [x] 4.3 고용(labor, 15%) & 금융환경(financial, 20%) 에이전트 프롬프트 v2
    - **완료(2026-11-25)**: 프롬프트 v2(`AGENT_ROLES`).
    - 고용: 완전고용 및 서비스업 임금발 2차 인플레 압력 점검.
    - 금융환경: **정책결정자 핵심 고민 반영** (가계부채 누증, 수도권 부동산 매매가격 불안, 환율 급등에 따른 금리 인하 제약 HAWKISH 압력 포착).
    - _Requirements: 5.1_
  - [x] 4.4 대외지정학(global, 10%) & 중앙은행 커뮤니케이션(centralbank, 15%) 에이전트
    - **완료(2026-11-25)**: 프롬프트 v2. 중앙은행 에이전트에 직전 의결문을 `<documents>`로 넣는다.
    - 대외지정학: 유가 공급 쇼크, 미-한 금리 역전차(자본유출 리스크) 점검.
    - 중앙은행: **정책결정자 행동/사회적 패턴 포착** (의결문 톤 분석, '금융안정' vs '성장' 키워드 빈도, 기자회견 질의응답 뉘앙스, 금통위원 소수의견 파악).
    - _Requirements: 5.1_
  - [ ] 4.5 에이전트 계약 테스트 및 `Sim AI` 기반 단일 프롬프트 A/B 비교·독립 Judge 검증
    - Mock LLM 기반 정상/결측/할루시네이션 검증을 수행한다.
    - `sim_client.py`(`sim.ai`, `Jae's Workspace`) 워크플로우를 활용해 ① 6대 전문 에이전트 vs 단일 프롬프트 정확도·토큰 효율성 A/B 비교 실험 및 ② 감리 요구사항(31.5)의 제3자 독립 모델 Judge 품질 검증 파이프라인을 구축한다.
    - _Requirements: 5.1~5.3, 31.5, 36.4_

- [ ] 5. News Engine과 교차검증 (`5.1`~`5.2`는 `4.4` 착수 전 선행 완료)
  - [x] 5.1 소스 레지스트리 (이용조건 확인된 소스만 허용)
    - **완료(2026-11-25)**: `macro/sources.py` 소스 레지스트리와 점검(33개).
    - _Requirements: 3.4_
  - [x] 5.2 `Elasticsearch` + SQLite FTS5 기반 중앙은행 의결문·의사록·보도자료 수집(금통위 24~40회 포함), 원문 보관, 전문 검색 색인
    - **완료(2026-11-25)**: `macro/meetings.py`: 금통위 48회 일정, 의결문 47건 수집, SQLite FTS5 색인. Elasticsearch 색인은 `macro/sink.py`가 담당(의결문 본문은 아직 ES로 보내지 않음).
    - 기구축 `elastic_client.py`(`local_es_server.py` 영구 데몬 및 `elk.aitestbed.kr` 호환)의 `macro_news_docs` 인덱스에 도큐먼트를 색인해 Query DSL 검색을 지원하고, SQLite FTS5와 이중 호환 폴백을 유지한다.
    - _Requirements: 3.1, 5.1, 36.2_
  - [ ] 5.3 중복 제거와 이벤트 추출 (로컬 LLM 1차 → 클라우드 검수), `NewsEvent` 스키마 검증
    - _Requirements: 3.2_
  - [ ] 5.4 인젝션 방어 테스트
    - 지시문이 들어간 기사 샘플이 도구 호출이나 출력 변경을 일으키지 않는지 확인한다.
    - _Requirements: 3.3_
  - [ ] 5.5 Cross Validation 규칙
    - 서술-지표 매핑표, `CONSISTENT | PARTIAL | CONFLICT` 판정, 가중치 조정 기록.
    - _Requirements: 6.1~6.3_

- [ ] 6. Scenario·Forecast Engine (역할 분리 및 저자유도 확률 모형화)
  - [x] 6.1 정책 압력 지수(Pressure Index) 계산 모듈 (Python)
    - **완료(2026-11-25)**: `forecast.pressure_index`.
    - 6대 에이전트 신호($s_i = \mathrm{direction} \times \mathrm{strength}$) 정규화 가중 합산($\sum w_i \cdot s_i / \sum w_i$, 결측 에이전트 제외) 및 단위 테스트.
    - _Requirements: 7.2_
  - [x] 6.2 Python 저자유도 정규화 로지스틱 확률 산출기, LOO Temperature Scaling 및 2축 투영기
    - **완료(2026-11-25)**: `macro/model.py`: 정규화 순서형 로짓, LOO, Temperature, 2축 투영은 `forecast.project_scenarios`.
    - 소표본(24~40회) 과적합 방지를 위해 압축 피처(`Pressure Index` + 핵심 정량 지표 2~3개) 기반 **순서형 로지스틱 회귀(Ordinal Logistic)**(및 비교용 저차원 $L_2$ 다항 로지스틱: $p(k|x) = \mathrm{softmax}((Wx+b)/T)$)로 3구간(인하·동결·인상, 합 100%) 확률 산출.
    - **Leave-One-Out(또는 Expanding Window Out-of-fold) 예측 로짓** 위에서 단일 파라미터 $T$ 최적화(NLL 최소화) 구현.
    - Crisis 국면 확률은 VIX·환율 변동성·단기 스프레드 임계값 규칙 기반으로 별도 축 분리 산출하고, 프론트엔드 4시나리오 호환 뷰(`scenarios`: $P_3(k) \times (1 - P_{\text{crisis}})$)를 결정론적으로 파생.
    - _Requirements: 7.1, 7.2, 7.3_
  - [x] 6.3 정답 정의서(금리 3구간 + Crisis 사후 판정) 및 스냅샷 append-only 저장소
    - **완료(2026-11-25)**: 정답 판정 `meetings.outcome`(ECOS 기준금리 변화), 예측 이력 `freeze.SnapshotStore`(추가 전용).
    - 한국은행 기준금리 결정 정답 정의(인하 ≤ -25bp, 동결 0bp, 인상 ≥ +25bp) 및 Crisis 사후 정답 판정 규칙 구현.
    - 회차별 입력 vintage·SHA-256 해시, 에이전트 신호, 산출 확률, 온도 $T$ 동결 저장.
    - _Requirements: 8.1, 8.2, 8.3_
  - [x] 6.4 체크포인트 M2: BOK 스냅샷 기반 3구간+Crisis 확률 산출 및 LOO Temperature Scaling 검증 완료
    - **완료(2026-11-25)**: M2 달성: 47회 스냅샷으로 LOO 적합. `theta_cut=-2.18, theta_hold=4.47, beta=10.40, T=1.04`.

- [ ] 7. 금통위 스냅샷 백테스트 및 4층 성과 지표 평가
  - [x] 7.1 금통위 스냅샷(24~40회) vintage 데이터셋 및 베이스라인 2종(B1·B2) 구축
    - **완료(2026-11-25)**: 47회(2021-01~2026-10) 데이터셋, B1·B2 구축. 한국 지표는 수정치(`revised_fallback`)다.
    - 금통위 결정 직전 시점 스냅샷 구축 (as-of 통제, 라벨 누수 원천 차단, LOO / Expanding Window 분할).
    - 베이스라인 B1(과거 경험 빈도 스무딩 동결 기준선) 및 B2(국고채 3Y·통안채 − 기준금리 스프레드 기반 단변량 순서형 로짓 확률 변환기) 모듈 구현.
    - _Requirements: 4.2, 13.1, 13.2_
  - [x] 7.2 4층 성과 지표 산출기 구현
    - **완료(2026-11-25)**: `model.rps/brier/log_loss/skill/bootstrap_ci/calibration`.
    - 1층(정확도): **RPS (주지표)**, Brier Score, Log Loss.
    - 2층(보정): Temperature Scaling 보정 전후 3구간 신뢰도 표 및 ECE.
    - 3층(상대 우위): **Brier Skill Score ($BSS = 1 - BS_{model} / BS_{baseline}$)** 산출 (BSS > 0 판정).
    - 4층(경제적 가치): 변동/고정금리 대출자 관점의 이자비용 차이 계산.
    - _Requirements: 13.2_
  - [ ] 7.3 전향적 예측(Live Track Record) 체계 및 모델 기억 누수 통제
    - **진행 상태(2026-11-25)**: `pipeline --freeze`로 회의 전 스냅샷 기록. 원격 push는 사용자 요청 시 수행.
    - **진행 상태(2026-11-28)**: 최근 결정 배경(`meetings.statement_brief`), 뉴스 근거·전문가 설문(`macro/newsfeed.py`), `POST /v1/refresh`, 웹의 새로 조회 버튼·다음 회의 카드·뉴스 근거 탭 추가 후 운영 배포(코어 `b8ba538`, 데모 `f17d208`). NCP VM에서 테스트 458건과 API 기동 확인(`docs/macro/ncp-vm.md`). 11월 의결문 수집 완료. 평가는 `docs/project-eval-2026-11-28.md`. **남은 일**: ECOS 11-27 값 반영 후 채점 확정·48회 재적합, VM 상시 실행·HTTPS·`VITE_API_BASE` 연결(11.4n), 2027년 일정 공개 후 스냅샷 동결.
    - **진행 상태(2026-11-27)**: 채점기 `macro/live_score.py` 추가(문서 `docs/macro/live-score.md`, 테스트 12건). 2026-11-26 회의 결과는 인상(3.00→3.25%). 잠정 채점: 1호 RPS 0.1254(적중), 2호 RPS 0.1697(빗나감), B1 0.2788. **남은 일**: ECOS에 11-27 값이 들어오면 `python -m macro.live_score` 재실행(확정), `python -m macro.meetings`로 11월 의결문 수집, `python -m macro.backtest`로 48회 재적합, 한국은행이 2027년 일정을 공개하면 다음 회의 스냅샷 동결.
    - 사전학습 컷오프 이후 구간 우선 평가 및 도래하는 금통위 사전 스냅샷 동결 기록 파이프라인.
    - _Requirements: 13.3, 13.4_
  - [x] 7.3a 기억 누수 분리 보고
    - **완료(2026-11-25)**: 주 성적은 규칙 기반 결정론 경로로 채점. LLM 경로는 Live 스냅샷으로만 쌓는다.
    - 과거 금통위 대부분이 LLM 사전학습 컷오프 이전이므로, 백테스트 주 성적은 **에이전트 피처를 뺀 결정론 경로**(정량 지표만)로 보고하고, 에이전트 피처를 넣은 성적은 "기억 누수 가능" 표시를 붙인 참고 수치로만 공개한다.
    - _Requirements: 13.3_
  - [x] 7.4 체크포인트 M3: 백테스트 리포트 v1 산출 및 BSS 판정 완료 (멘토링 리뷰 준비)
    - **완료(2026-11-25)**: M3: `docs/macro/backtest-report.md`. RPS 0.083. B1 대비 RPS Skill +0.41(95% CI +0.15~+0.61, 유의). **B2(시장 내재) 대비 −0.18(CI −0.76~+0.23, 유의하지 않음) — 시장 내재 기준선을 넘지 못했다.**
    - 완료 기준은 "BSS > 0 달성"이 아니라 "RPS·BSS와 부트스트랩 신뢰구간을 산출해 보고"다. 유리한 결과가 나올 때까지 피처·구간을 바꿔 다시 돌리지 않는다(변경 시 사유와 이전 결과를 함께 남긴다).
  - [ ] 7.4a [Must · BI 증빙] `Apache Superset` 백테스트 4층 성과 지표 및 데이터 품질 감리 BI 대시보드 구축
    - `superset_client.py`(`https://superset.aitestbed.kr`)를 연동하여 금통위 24~40회 스냅샷 백테스트 결과(RPS·Brier·3구간 신뢰도 표·B1/B2 대비 BSS), 에이전트별 오차 기여도, 원천별 데이터 신선도·결측률 감리 지표를 대시보드로 시각화한다.
    - _Requirements: 13.2, 25.1, 31.2, 31.8, 36.5_

- [ ] 8. 리포트·조기경보·API
  - [x] 8.1 Report Generator와 Output Validator
    - **완료(2026-11-25)**: `macro/report.py`(결정론적 리포트, 근거 없는 수치·투자 권유 차단, 면책 고지), `GET /v1/reports/latest`. LLM 서술 요약은 검증 통과 시에만 붙는 선택 기능이며 API에서는 꺼져 있다.
    - 근거 없는 수치·투자 권유 문구를 막고 면책 고지를 넣는다.
    - _Requirements: 9.1, 9.3, 12.2, 15.3_
  - [ ] 8.2 조기경보 규칙 및 `n8n` 멀티채널 알림 웹훅 연동 (직전 스냅샷 대비 10%p 이상 변화 및 일일 시세 급변 규칙)
    - **진행 상태(2026-11-25)**: `pipeline.alerts`(10%p 변화, Crisis 조건). n8n 알림 노드 연결은 미완.
    - 경보 조건 충족 시 조기경보 카드를 생성하고 `n8n.aitestbed.kr` 웹훅 워크플로우를 통해 운영자·구독 채널(Discord/Slack/Email)로 즉시 알림을 발송한다.
    - _Requirements: 9.2, 36.3_
  - [x] 8.3 핵심 REST API `/v1/...` 구현과 응답 스키마·레이트리밋 테스트
    - **완료(2026-11-25)**: `macro/api.py`(FastAPI, 13개 경로, 레이트리밋, 실행 훅 시크릿). `POST /v1/ask`는 2026-11-25 추가(LLM 미사용 근거 기반 답변, IP당 분당 한도). `POST /v1/simulations/loan`은 미구현(웹이 자체 계산). 세션·일일 상한, 서킷 브레이커, Grounding 연동, 답변 신고는 2026-11-25 추가(`macro/guard.py`, `macro/grounding.py`; 실제 브리지 호출은 미검증).
    - 구성 N에서는 API Gateway usage plan 대신 Nginx `limit_req`(IP 단위)와 FastAPI 미들웨어(세션·일일 상한, SQLite 카운터)로 `/v1/ask`의 IP·세션 한도, 질의 길이·토큰 상한, 예산 중지 전 질의 우선 차단(서킷 브레이커)을 둔다. CORS는 허용 출처 목록으로 고정한다.
    - `/v1/ask` 실패 경로: 타임아웃(통합 한계 안), 429·5xx 재시도 2회, 최종 실패 시 근거 카드 안내, 실패 호출 사용량 차감, 중복 제출 잠금. (외부 B2B 유료 API 키 발급·폐기 포털은 Post-MVP로 분리하고 MVP는 내부/헤더 키 검증만 적용).
    - _Requirements: 10.1, 12.1, 12.6, 32.1, 32.2, 32.4, 32.5, 32.6_
  - [ ] 8.4 [Should · M4 완주 후] Policy Advisor (정책 진단·제언)
    - 경기 스트레스 점수(국내·대외)를 Python으로 옮기고 데모 `lib/policy.ts`와 같은 결과가 나오는지 테스트한다.
    - 원인·비판·총재급 메시지·해법을 `Prescription` 스키마로 생성하고, 근거 없는 수치와 실제 인물 발언처럼 꾸민 문장을 Output Validator로 차단한다.
    - 조건부 정책 경로를 임계값 규칙으로 저장하고 일일 배치에서 충족 여부를 점검해 조기경보와 연결한다.
    - 정부 정책 점검표: News Engine의 정부·중앙은행 발표에서 "진행 중 정책"을 만들고, 시행 전후 지표 변화로 평가를 1차 판정한다(한국·미국).
    - _Requirements: 19.1~19.7, 9.2_
  - [ ] 8.5 [Should · M4 완주 후] Occupation Impact (직업군별 영향)
    - 직업군 민감도 표 v1(전문가 판단) 작성 → 업종별 취업자·임금·연체율 통계로 금리 민감도 회귀 보정(v2), 버전 기록.
    - 기대 점수·유불리 판정은 코드로 계산하고, 이유·조언 문장만 LLM이 쓴다. 상품 권유 문구 차단 테스트를 붙인다.
    - _Requirements: 20.1~20.6, 15.4_
  - [ ] 8.6 [Should · M4 완주 후] Household Behavior (가계·개인 행동 진단)
    - 행동 패턴 규칙(신호 임계값 → 단계)을 코드로 판정하고, 원인·위험 문장 속 확률이 Forecast와 일치하는지 Output Validator로 검사한다.
    - DSR 스트레스 테스트 계산을 데모 `lib/policy.ts`와 같은 결과로 맞춘다. 매수·매도 권유 문구 차단 테스트.
    - _Requirements: 21.1~21.5_
  - [ ] 8.7 [Should · M4 완주 후] Market Impact (자산시장 영향)
    - 과거 금리 국면 라벨링 → 자산별 3개월 실현 변동률 이벤트 스터디로 조건부 범위 산출(표본 수·기간 기록). 금리·달러·위험선호 민감도 회귀, 90일 상관.
    - 확률 가중 중앙값·상승 확률을 데모 `lib/markets.ts`와 같은 결과로 맞추고, 시나리오 요약표와의 방향 일관성 검사, 사후 커버리지 기록, 목표가·매매 권유 문구 차단 테스트.
    - _Requirements: 24.1~24.7_
  - [ ] 8.7a [Could · Post-MVP] 관심 자산(Watchlist) 백엔드
    - 시세 API 티커 검색 → `instrument_id` 정규화 → 일간 수익률로 기준 자산 대비 β·잔차 변동성 회귀 → 시나리오 범위. 이력 부족 시 업종 기준 자산으로 추정하고 "추정" 표시.
    - 다음 배치부터 수집 대상 포함, 개수 상한, 계정별 저장(로그인 시). 데모 `deriveRange`와 같은 결과 테스트.
    - _Requirements: 26.1~26.6_
  - [ ] 8.8 [Could · Post-MVP] Global Report와 PDF
    - 국가별 결과 집계(GDP 가중 스트레스·기조 지수·기조 분포), 요약 문장 수치 대조, GDP 가중치 출처·연도 기록.
    - 배치 마지막 단계에서 Playwright로 A4 PDF 생성(한글 폰트 내장) → S3 `reports/{run_id}/` 저장 → 서명 URL 제공, 다운로드 감사 로그. 데모 `data/global.ts`와 같은 결과 테스트.
    - _Requirements: 30.1~30.6_

- [ ] 9. 웹 MVP (공개 데모 UI 실데이터 연결 — `8.1`~`8.3` 완료 즉시 착수)
  - [ ] 9.1 데모의 mock 데이터 계층을 API 클라이언트로 교체 (2축 확률 `probs`+`crisis_prob` 및 4시나리오 투영 `scenarios` 동시 연동)
    - **진행 상태(2026-11-25)**: `src/lib/liveData.ts`로 대시보드·근거 탐색·시나리오·신뢰도 검증을 실데이터에 연결(정적 스냅샷 또는 API). 정책 진단·직업군·가계·자산시장·전세계 탭은 아직 예시 데이터.
    - `macro-intelligence-demo/src/data/mock.ts`의 타입에 `probs`(3구간)·`crisis_prob`·`data_source`를 확장하여 API 응답 계약으로 쓴다.
    - _Requirements: 7.1, 10.1, 27.8_
  - [x] 9.2 `stale`·로딩·오류 상태 화면 및 5대 면책고지 상시 노출 검증
    - **완료(2026-11-25)**: 실데이터 배너, `stale` 표시, 로딩·실패 안내 줄(`useLiveStatus`). 실패 시 예시 데이터로 대체.
    - _Requirements: 10.3, 15.3_
  - [x] 9.3 대출·자산 시뮬레이터를 최신 시나리오 확률과 연결
    - **완료(2026-11-25)**: 시뮬레이터가 `useData().scenarios`를 쓰므로 실데이터 로드 시 실제 확률이 적용된다.
    - _Requirements: 11.1~11.4_
  - [ ] 9.4 질의응답을 `/v1/ask`와 연결하고 근거 카드·AI 생성 고지·Google 검색 제안 위젯(`searchEntryPoint`) 표시
    - **진행 상태(2026-11-25)**: `src/lib/askApi.ts`로 연결(한국·한국어·API 주소가 있을 때), 근거 카드와 자동 응답 고지 표시. Google 검색 제안 위젯은 2026-11-25 추가(sandbox iframe, `WebEvidence`). API 서버와 Grounding 브리지가 배포돼야 실제로 쓰이며, 실제 응답으로는 확인하지 못했다.
    - 캐시된 근거로 기본 즉시 응답(2~5초)하고, Vertex Search Grounding 결과가 쓰인 응답에는 출처 도메인·링크와 Google 검색 제안 영역을 함께 렌더링한다.
    - _Requirements: 12.1~12.6, 23.5_
  - [x] 9.5 신뢰도 검증 화면을 실제 백테스트 결과(4층 지표 RPS·BSS 및 Live 동결 이력)로 교체
    - **완료(2026-11-25)**: 신뢰도 검증 탭이 실제 백테스트 결과를 표시(`liveData.ts`, `Backtest.tsx`).
    - _Requirements: 13.2, 13.3_
  - [x] 9.6 E2E 테스트 (Playwright): 대시보드 → 근거 → 시뮬레이션 흐름
    - **완료(2026-11-25)**: `e2e/flow.spec.ts` 6건, 로컬·운영 사이트 통과.
    - _Requirements: 10.1, 10.2_
  - [ ] 9.7 BYOK(Bring Your Own Key) 세션 보안(`sessionStorage` 기본) 전환 및 실시간 시나리오 시뮬레이션 연동
    - **진행 상태(2026-11-25)**: 저장소를 `sessionStorage`로 전환하고 예전 `localStorage` 평문 키를 삭제(`src/lib/apiKey.ts`). 실시간 시뮬레이션의 게이트웨이 호출·폴백은 기존 구현을 다시 검증하지 않았다.
    - 상단 헤더 API Key 모달의 기본 저장소를 `localStorage` 평문에서 탭 종료 시 파기되는 `sessionStorage`(또는 메모리)로 전환하고 화면 마스킹을 유지한다.
    - 시나리오 탭 '실시간 시나리오 시뮬레이션 시작' 실행 시 CORS 허용 게이트웨이(AITESTBED 등) 실제 호출 및 미연결/실패 시 결정론적 로지스틱·Temperature Scaling 폴백을 연동한다.
    - _Requirements: 18.3, 18.5_
  - [ ] 9.8 체크포인트 M4: 핵심 실데이터 웹 MVP 완주 (`8.1`~`8.3` + `9.1`~`9.7`)
  - [ ] 9.9a [Should · M4 완주 후] 정책 진단·직업군 영향·가계 행동 진단·자산시장 영향 탭을 `/v1/advisory/latest`, `/v1/occupations/latest`, `/v1/household/latest`, `/v1/markets/latest`와 연결
    - 데모의 `src/data/policy.ts`, `src/data/household.ts`, `src/data/markets.ts` 타입을 응답 계약으로 쓴다. 시나리오 전환 시 직업군 순서 재계산 E2E 포함.
    - _Requirements: 19.3, 20.3, 21.3, 24.1_
  - [ ] 9.9b [Could · Post-MVP] 외부 리서치 보조 근거 표시와 그라운딩 검색 제안 영역
    - 보고서·그라운딩 근거를 쓴 문장에 출처 표시, 그라운딩 결과를 직접 보여주는 질의응답에는 검색 제안 영역을 둔다.
    - _Requirements: 22.5, 23.5_

- [ ] 10. 하이브리드 추론과 비용 최적화
  - [ ] 10.1 단계별 토큰·비용 계측으로 기준선 측정
    - _Requirements: 14.2_
  - [ ] 10.2 경량 전처리 라우팅 연결 (`aitestbed` `gemini-3.8-flash` / `claude-haiku` 기본 + 선택적 로컬 LLM 워커)
    - 뉴스 1차 중복 제거·3줄 요약·톤 분류를 `aitestbed` 경량 모델로 기본 처리하고, 일일 토큰 상한 초과 또는 장애 시 규칙 기반 전처리로 자동 폴백한다.
    - _Requirements: 14.1, 14.4, 14.5_
  - [ ] 10.2a [Could · 선택 전환] NCP Self-OIDC(`/.well-known/jwks.json`) → GCP WIF(`ncp-pool`) 직접 교환 어댑터
    - Vercel 브리지를 거치지 않고 NCP 단독으로 Vertex Search Grounding을 호출할 때 사용하는 직접 WIF 교환 어댑터(`1.4a`와 동일 인터페이스).
    - _Requirements: 23.1, 23.8_
  - [ ] 10.2b Deep Research API 자동 실행 (선택)
    - 일일 배치에서 Interactions API로 실행 → 2.5b와 같은 처리. 실패·예산 초과 시 수동 업로드 경로로 돌아간다.
    - 백테스트·실시간 기록으로 "보고서 없음 / 있음" Brier Score를 비교해 기본 경로 편입을 결정한다.
    - _Requirements: 22.1, 22.6_
  - [ ] 10.3 캐시 정책 (run_id 단위 재사용, 질의응답은 캐시된 근거 사용)
    - _Requirements: 14.1_
  - [ ] 10.4 오차 피드백 재보정 워커 (MVP: L1 가중치·온도 $T$ 보정 중심)
    - 금통위 결과 확정 시 오차(RPS·Brier) 및 에이전트 기여도 산출 → L1(`w_i`, `T`) `ChangeProposal` → 학습·평가 분리 평가 게이트 → 반영/폐기 → 포인터 롤백 및 감사 로그 기록.
    - L2 프롬프트 수정안은 참고용 제안으로만 저장하고 자동 반영하지 않는다.
    - 마감 전에 새로 확정되는 결과는 11월 금통위 1건뿐이다. 1건으로 `w_i`·`T`를 바꾸면 잡음에 맞추는 것이므로, 12월에는 채점 → 제안 → 게이트 → 반영/기각 기록까지의 **절차 실증**을 목표로 하고, 게이트가 기각하면 기각 결과를 그대로 남긴다.
    - _Requirements: 25.1, 25.2, 25.4_
  - [ ] 10.4a [Could · Post-MVP] 데이터 소스 기여도 평가 (RSI L3) 및 프롬프트 승인 루프 (L2)
    - 소스별 신선도·오류율·제거 시 RPS/Brier 변화(ablation)를 계산하고 카탈로그 변경 제안으로 만든다. L2~L4 승인 게이트 연동.
    - _Requirements: 25.3, 25.5_
  - [ ] 10.4b [Could · Post-MVP] 지식표 재추정 (RSI L4)
    - 분기마다 직업군 민감도(업종 고용·연체율), 자산 범위(커버리지), 행동 패턴 임계값, 정책 평가 규칙을 실현값으로 다시 추정하고 변경 제안을 만든다.
    - _Requirements: 20.5, 24.6, 25.3_
  - [ ] 10.4c [Should · M4 완주 후] 모델 변경 이력 화면
    - 제안·섀도 성적·반영·롤백 이력을 신뢰도 검증 탭에 공개한다.
    - _Requirements: 25.6_
  - [ ] 10.5 호출량 95% 절감(상시 대비) 및 토큰 비용 70% 절감(단일 클라우드 일일 배치 대비) 측정 결과 기록
    - _Requirements: 14.2_

- [ ] 11. 보안·컴플라이언스 강화와 네이버 클라우드(NCP) 배포
  - [x] 11.1 환경변수·시크릿 격리(`.strip()` 정규화 포함)와 로그 마스킹 테스트
    - **완료(2026-11-25)**: `macro/guard.py`(`mask`, `install_log_masking`, `env_str`, `env_int`), `tests/test_macro_guard.py`. 문서 `docs/macro/guard.md`.
    - _Requirements: 15.1, 23.6_
  - [ ] 11.2 NCP ACG(방화벽 최소 포트 80/443)·객체 스토리지 최소 권한 및 GCP 서비스 계정(`roles/aiplatform.user` 단일 권한) 점검
    - _Requirements: 15.2, 23.8_
  - [x] 11.3 감사 로그 Dual-Write (`SQLite` 불변 트리거 + `Elasticsearch` `macro_audit_logs` 색인)
    - **완료(2026-11-25)**: `macro/sink.py`: SQLite `audit_log`(불변 트리거) + Elasticsearch `macro_audit_logs` 색인. 실제 ES 전송은 `MACRO_ES_URL` 설정 후 확인 필요.
    - 예측 생성, 모델 버전, 비식별 질의, Grounding 검색 쿼리 및 운영자 행위(승인·거부·업로드·롤백·원본 질의 열람)를 SQLite(`BEFORE UPDATE/DELETE RAISE(ABORT)`)와 Elasticsearch(`elastic_client.py`)에 동시 기록하여 무결성과 고속 검색을 함께 확보한다(보존 1년 이상, NCP Object Storage 일일 백업).
    - _Requirements: 15.5, 15.7, 33.3, 34.4, 36.2_
  - [ ] 11.4n [Must · 이번 주 D5] 네이버 클라우드(NCP) 운영 서버 배포 및 `Grafana`·`n8n` 실시간 관제·알람 구축
    - **진행 상태(2026-11-25)**: 배포 절차 문서화(`docs/macro/ops.md`). 서버 배포는 미실행. ncloud CLI 인증은 동작하나 KR 리전에 VPC·서브넷·ACG·서버·로그인 키가 하나도 없다(생성은 과금이라 승인 대기).
    - NCP Server(Ubuntu LTS) Docker Compose(`Nginx TLS(proxy_read_timeout 90s)` + `FastAPI` + `2계층 스케줄 워커` + `SQLite WAL/FTS5` + `local_es_server.py`) 배포 및 dev/prod 경로·환경변수 완전 분리.
    - 운영 데이터 보호: 예측 이력·감사 로그 불변 트리거, NCP Object Storage(`kr.object.ncloudstorage.com`) 버전 관리 버킷 일일 증분 백업 및 복원 리허설 1회.
    - **`Grafana`(`grafana_client.py`, `https://grafana.aitestbed.kr`) 실시간 관제 타워 연동**: API Latency(P95/P99), Vertex Grounding 응답 시간·일일 쿼터 사용률, `aitestbed` 단계별 토큰·비용 패널 구성 및 2계층 알람(① 07시 Heartbeat 미완료, ② 발표 캘린더 이벤트 발화 30분 내 스냅샷 미생성)을 `n8n`·Discord 웹훅으로 연결한다.
    - 긴급 중단·정정 기능 플래그(최신 결과 "점검 중" 전환·직전 run_id 포인터 복귀, 정정 이력 공개).
    - _Requirements: 14.2, 16.1, 16.2, 33.1, 33.3, 33.4, 33.6, 34.5, 36.3, 36.7_
  - [ ] 11.4 [Could · Post-MVP 이식 옵션] AWS 배포 템플릿(SAM/CDK) 갱신
    - AWS 이전 필요 시에만 수행(Step Functions·DynamoDB·S3 IaC).
    - _Requirements: 33.1, 33.4_
  - [ ] 11.4a [Must · 이번 주 D5] `Appsmith` 운영자 전용 백오피스 콘솔 구축 및 접근 통제
    - 별도 React 어드민 화면을 수제 코딩하는 대신 `appsmith_client.py`(`https://appsmith.aitestbed.kr`, SSO 내장) 청사진을 활용해 **운영자 전용 백오피스 웹앱**(재보정 `ChangeProposal` 섀도 성적 비교·승인·포인터 롤백, Deep Research 업로드, 긴급 "점검 중" 전환 플래그, 사용자 답변 신고 검토 큐)을 구축하여 대국민 웹과 권한을 물리적으로 분리한다.
    - 백엔드 운영자 API는 상수 시간 `timingSafeEqual` 관리자 토큰 검사를 요청마다 강제하고, 되돌리기 어려운 조작 전 영향 요약·사유 입력·재확인을 거친다("미인증/타 계정 요청 거부" 테스트 및 긴급 롤백 CLI 폴백 포함).
    - _Requirements: 12.7, 22.1, 25.5, 34.1~34.5, 36.6_
  - [ ] 11.5 보안 테스트 묶음 (인젝션, PII, 투자 권유 거절)
    - **진행 상태(2026-11-25)**: 인젝션 탐지·PII 마스킹·투자 권유 거절·이탈 시도 감사 기록·답변 신고 큐(`POST /v1/ask/report`) 구현과 테스트 53건. 업로드 파일 검사와 관심 자산 IDOR는 대상 기능이 없어 미작성. 신고 검토 화면 없음.
    - 질의 주제 범위 제한과 이탈 시도 로그, 답변 신고·검토 큐. 업로드 파일 형식·크기·매직바이트 검사와 악성 PDF·파싱 실패 격리 테스트. 관심 자산 IDOR 거부 테스트.
    - _Requirements: 12.3, 12.4, 12.7, 15.4, 22.7, 35.2_
  - [ ] 11.6 구성별 기능 보장 회귀 테스트
    - 구성 A~E를 설정으로 바꿔 가며 일일 배치와 전체 탭 API 응답을 확인한다. 공급자 강제 실패 시 `stale` 스냅샷 제공 테스트. 클라우드별 Secret 관리 연동.
    - _Requirements: 23.2~23.7_

- [ ] 12. CBT와 정식 오픈 준비
  - [ ] 12.1 CBT 피드백 수집 기능 (동의, 비식별화)
    - _Requirements: 11.3, 17.1_
  - [ ] 12.2 사용 로그 기반 과업 완료율 측정
    - _Requirements: 17.1_
  - [ ] 12.3 피드백 반영 내역 정리와 정식 오픈 체크리스트 (M5)
    - _Requirements: 17.2_
  - [ ] 12.4 자체점검표 2차 판정과 품질 보고서 (M5)
    - 운영 단계 항목(하자·유지보수, 사용자 의견 반영)까지 판정하고, 인공지능 기본법 등 확인 결과를 반영한다. 결과물을 멘토와 공동 사례 연구(LLM 에이전트 서비스 감리 점검 적용 사례) 초안으로 쓸 수 있는지 논의한다.
    - _Requirements: 31.6, 31.8, 31.9_

- [ ] 13. 글로벌 확장 (다국가·다국어·테마)
  - [x] 13.0 데모: 국가 조합별 데이터셋 조립과 전 탭 연동 (`dataset.ts`, `countryPacks.ts`, `useData()`) — 7개국 × 4개 기준 28개 조합 테스트
    - _Requirements: 27.7_
  - [x] 13.0a 데모: 전세계 전망·리포트 탭과 브라우저 인쇄 PDF (`Global.tsx`, `data/global.ts`)
    - _Requirements: 30.1~30.4_
  - [ ] 13.1 국가 프로필 스키마와 파이프라인 국가 인자화
    - `CountryProfile`, `run_daily(country, reference)`, 국가별 Z-score 기준 분포. 한국 결과가 리팩터링 전후로 같은지 회귀 테스트.
    - _Requirements: 27.2, 27.3_
  - [ ] 13.2 2단계 국가(미국·일본·유로존·중국) 수집기와 커버리지 `standard`
    - 각국 중앙은행·통계 API 연결, 이용조건 표 갱신, 국가별 백테스트.
    - _Requirements: 27.4, 27.5, 27.6_
  - [ ] 13.3 3단계 신흥국(터키·브라질 등) `basic` 진단
    - IMF·OECD·World Bank 공통 지표 + 중앙은행 발표문. 범위 표시와 "베타" 표시.
    - _Requirements: 27.4, 27.5_
  - [ ] 13.4 다국어 본문 생성과 수치 보존 검사
    - 언어별 생성(근거 JSON 기반), 금융 용어집, 원문·번역 숫자 집합 일치 검사, run_id·언어 단위 캐시. 사전을 JSON 리소스로 분리.
    - _Requirements: 28.1~28.5_
  - [ ] 13.5 테마 접근성 검사
    - 두 모드 명암비 자동 검사(axe 등), Playwright 스크린샷 비교.
    - _Requirements: 29.1~29.3_

MVP 이후 후보: 자산별 영향 리포트 고도화(Investment Intelligence), B2B API 키·요금제, 구독, WebSocket 스트리밍.

## 수동 작업 (코딩 외)

이 항목은 Kiro가 실행하지 않는다. 직접 진행하면서 표시한다.

- 운영기관 공식 일정 확인 후 위 주차표에 맞추기
- API 키 발급: ECOS, KOSIS, R-ONE, FRED, BLS, BEA, EIA, OpenDART, FISIS, KRX, 네이버 검색 API (키는 `.env`·Secrets Manager에만 저장). 가입처·우선순위는 `Macro_Intelligence_데이터소스_목록.txt`
- 데이터 이용조건 표 작성: 상업적 이용, 재배포, 출처 표시 여부 (서약서 5항)
- 멘토링 1순위 질문 준비: 확률 보정 방법, 금통위 표본 약 40회 문제, Brier·샤프 지표 정의, 로컬 LLM·RSI 루프 설계
- 송춘광 멘토님 첫 미팅(준비: `mentor/송춘광_멘토링_준비.md`): 자체점검표(`mentor/MacroIntelligence_감리_자체점검표.md`) 검토, 모델 학습이 없는 LLM 에이전트 서비스에 데이터 품질 감리를 어떻게 적용할지, 공공·금융 발주처가 요구하는 산출물, 인공지능 기본법 대응, 공동 사례 연구 가능성
- 멘토링 2순위 질문 준비: 캐싱·토큰 최적화, 유사투자자문업 경계와 면책 문구, B2C·B2B 초기 PoC 대상
- 활동지원비 150만원 집행안: 로컬 추론 기기, AI 개발 도구, 클라우드·데이터 비용 (운영기관 집행 기준 확인 후 확정)
- 소규모 사용자 검증(CBT) 참가자 모집: 변동금리 대출 차주, 중소기업·스타트업 자금 담당자 10~30명 (50~100명 확대는 Post-MVP)
- 인프라 확정 점검(D1 즉시): 네이버 클라우드(NCP) 서버·Object Storage 버킷 생성, Vercel 프로젝트(`macro-intelligence-demo`) OIDC 허용 목록에 GCP `vercel-pool` 연결 확인, GCP KRW 예산 알림(`14,000 KRW`) 상태 확인
- Gemini Deep Research 일일 프롬프트 고정: 같은 질문 틀(국내·미국 경제동향, 정책 발표, 가계부채, 출처 URL 필수)로 매일 받아야 비교가 가능함. 결과 파일은 날짜 이름으로 업로드 폴더에 저장
- Google 검색 그라운딩·Deep Research 이용 약관 확인: 결과 표시 요건, 저장·재가공 허용 범위, 상업적 이용

## 리스크와 대응

| 리스크 | 영향 | 대응 |
| --- | --- | --- |
| 시장 컨센서스 데이터가 유료 | Surprise 품질 저하 | `model_surprise`로 대체, 유료 데이터는 비용 확인 후 도입 |
| 한국 지표의 과거 vintage 부재 | 백테스트에 미래 정보 누출 | 지금부터 스냅샷 축적, 보도자료 최초 발표치 보완, "수정치 사용" 플래그 |
| LLM이 과거 결과를 이미 학습 | 백테스트 성적 과대평가 | 결정론 경로 기준 공개, 익명화 실험, 실시간 예측 기록 중시 |
| 금통위 표본 약 40회 | 보정 불안정 | 월말 평가 병행, 부트스트랩 신뢰구간, Platt 우선 |
| 토큰 비용 초과 | 파이프라인 지속 불가 | 하루 1회 배치 + 캐시, 로컬 분담, 예산 알람 |
| 투자자문 규제 | 서비스 범위 제한 | 무료 CBT, 상품·종목 권유 금지, 법률 멘토링 |
| 정책 제언이 실제 중앙은행 입장으로 오해됨 | 신뢰·법적 문제 | "AI가 쓴 가상 연설" 표기, 실제 인물 이름·발언 인용 금지, Output Validator 검사 |
| 직업군 점수의 근거 부족 | 잘못된 유불리 판단 | v1은 판단 근거를 문장으로 공개, v2에서 업종 통계 회귀로 보정, 개인차 고지 |
| Mac mini 미확보 | 로컬 분담 불가, 비용 증가 | 구성 B(클라우드 경량 모델 배치) 또는 E(규칙 기반)로 대체, 토큰 상한 |
| Deep Research 보고서의 오류·환각 | 잘못된 근거 유입 | 보조 근거로만 사용, 출처 없는 수치 폐기, 공식 통계 대조, A/B 평가 후 편입 |
| Deep Research API 프리뷰 변경·중단 | 자동 수집 실패 | 수동 업로드 경로 상시 유지 |
| 멀티 클라우드 복잡도 | 1인 운영 부담, 비용 분산 | 좁은 체리피킹부터, LLM Provider·저장소 인터페이스로 격리, 공급자별 비용 기록 |
| 그라운딩 표시 요건 미준수 | 약관 위반 | 검색 제안 표시 영역, 약관 확인 결과 기록 |
| 다국가 확장으로 데이터·비용·규제 폭증 | 1인 운영 한계 | 커버리지 등급(full/standard/basic), 한국 외 주 1회 배치, 국가별 규제 확인 후 공개 |
| 에이전트 1개 장애로 일일 배치 전체 실패 | 결과 공백 | Graph 노드 격리, 남은 에이전트로 축소 실행·신뢰도 하향, 장애 주입 테스트 |
| 예시(Mock) 데이터가 실데이터처럼 배포 | 신뢰 훼손 | `data_source` 필드, 운영 배포 점검, 화면 표시 |
| 참고 자료(비공식 노트)의 모델명·가격·API 형태 오류 | 잘못된 설계 | 착수 시 공식 문서로 재확인, 미래 일자 정보 표시 |
| 기능 범위 과다(요구사항 36개) | 12/12 마감 안에 핵심 미완성 | 이번 주 Must(M0~M4) 조기 완주 집중, 어드민·BI·스케줄은 7대 aitestbed 도구로 코딩 공수 절감 |
| 7대 aitestbed 외부 지원도구 일시 점검·Airbyte 이용기간 만료 | 수집·알림·관제 경로 지연 | `scripts/verify_all_tools.py` 사전 진단 + 모든 도구에 비차단(Non-blocking) 내장 폴백(Python 수집기·SQLite FTS5·내장 스케줄러·CLI 롤백) 이중화 |
| GCP 서비스 계정 정적 JSON 키 발급 차단(`disableServiceAccountKeyCreation`) | NCP 서버에서 Vertex AI 인증 실패 | **[해결 완료]** `vercel-pool` WIF 조건·IAM 바인딩 확장 및 `/api/grounding` 프로덕션 브리지 배포 검증 완료 |
| Vertex Search Grounding 응답 지연(초기 30초) 및 서울 리전 `404` | 동기 호출 타임아웃(`504`) 또는 모델 호출 실패 | **[해결 완료]** `global / gemini-3-flash-preview` + `thinkingLevel="MINIMAL"`(`4.68s`) + SQLite SWR 캐시(`2.51ms`) 적용 완료 |
| Vertex Search Grounding 웹 기사로 인한 공식 수치 혼입(환각) | 기준금리·물가 오기재 위험 | 정량 수치는 ECOS·KOSIS·FRED 공식 값만 사용, Grounding은 정성 보조 근거·출처 URL로만 격리 |
| 품질 근거 문서 부재 | 감리·심사·CBT에서 신뢰 확보 실패 | W1 품질관리계획서·데이터 명세서, M3·M5 자체점검표 |
| 번역 본문의 수치·용어 오류 | 잘못된 정보 전달 | 근거 JSON 기반 언어별 생성, 숫자 집합 일치 검사, 금융 용어집 |
| 관심 자산 β 모델의 방향 오류(은행주 등) | 잘못된 범위 | 업종 기준 자산 사용, "추정" 표시, 사후 커버리지로 RSI L4 보정 |
| 자산 범위가 목표가·투자 권유로 해석됨 | 규제 위험 | 조건부 범위·고지 표시, 매매 신호 금지, 법률 멘토링 결과로 공개 수준 조정 |
| RSI 자기개선이 과적합·폭주 | 성능 저하, 설명 불가 | 섀도 실행, 평가·개선 기간 분리, 변경 상한, 자동 롤백, L2~L4 운영자 승인 |
| 무료 시장 데이터의 이용조건 제약 | 화면 재배포 불가 | 소스별 이용조건 표, FRED 등 재배포 조건 확인, 필요 시 유료 전환 |
| 계획서의 모델 지원 종료 | 실행 실패 | 모델 ID 설정화, 착수 시 제공 모델 확인 |
| 1인 개발 일정 부족 | 목표 지연 | BOK 수직 슬라이스 우선, Fed·원/달러는 후순위 |
| 공개 LLM 엔드포인트(/v1/ask) 남용 | 예산 소진·서비스 중지 | 호출자 단위 한도(REST usage plan·스로틀), 예산 중지 전 질의 경로 우선 차단, 실패 경로 정의 |
| AI 코딩 도구의 운영 자원 오삭제 | 데이터 손실 | dev/prod 분리, 운영 자격증명 미제공, 위험 명령 차단 훅, 홈·상위 경로에서 git·삭제 금지 |
| 운영 데이터(예측 이력) 삭제·변조 | 공개 성적 근거 상실 | DeletionProtection, S3 버전 관리, 예측 이력 IAM Update/Delete Deny, 외부 백업·복원 리허설 |
| 운영자 승인 경로 무인증 | 모델·데이터 무단 변경 | Cognito+MFA, 요청마다 서버 권한 검사, 영향 요약·재확인, 행위 감사 로그 |
| Bedrock 스로틀링으로 배치 실패 | 축소 실행 오판정·결과 공백 | 쿼터 사전 점검, 지터 백오프(스키마 재요청과 별도), 동시 호출 상한 |
| Google Cloud 전환 시 요청 한도 공백 | 구성 D에서 비용 방어 누락 | Apigee vs Cloud Run+Cloud Armor 비교 후 1차 방어 위치 확정(design 구성 D 상세) |
