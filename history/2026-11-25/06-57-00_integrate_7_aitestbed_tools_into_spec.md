# 작업 기록: 7대 aitestbed 개발지원도구 전면 통합 아키텍처 및 실행 계획 스펙 반영

- **작업 일시**: 2026-11-25 06:57 (KST)
- **대상 파일**:
  - `.kiro/specs/macro-intelligence/requirements.md` (Requirement 36 신설 및 개요 갱신)
  - `.kiro/specs/macro-intelligence/design.md` (전체 아키텍처 다이어그램, 컴포넌트 표, 7대 도구 SRP·폴백 설계 절 추가)
  - `.kiro/specs/macro-intelligence/tasks.md` (`1.1a`, `2.2`, `2.5`, `4.5`, `5.2`, `7.4a`, `8.2`, `11.3`, `11.4n`, `11.4a` 및 스프린트·리스크 표 반영)
  - `docs/aitestbed-7tools-macro-integration.md` (신규 통합 가이드 문서)

---

## 1. 목표 및 사용자 요청 프롬프트

- **목표**: 워크스페이스에 기구축·인증 완료된 **7대 aitestbed 개발지원도구**(`Airbyte`, `Elasticsearch/ELK`, `n8n`, `Sim AI`, `Apache Superset`, `Appsmith`, `Grafana`)의 실시간 연결 상태를 점검하고, 단순 나열이 아니라 **12월 12일 마감 안에 실제 개발 공수를 대폭 단축하면서도 코어 예측 수식의 독립성을 지키는 단일 책임(SRP) 구조**로 스펙 3종에 전면 반영한다.
- **사용자 프롬프트 원문**:
  > 아 참고로 이거 프로젝트 진행할때 7대 aitestbed 개발지원도구 연동했던것들 있잖아. 그것들 최대한 다 적극적으로 활용해야해. 이 부분도 계획에 반영했으면 좋겠어

---

## 2. STEP별 작업 내용

1. **STEP 1 — 기구축 7대 도구 자산 조사 및 실시간 헬스체크 실행**
   - `docs/all_tools_mcp_integration.md`, `aitestbed도구테스트모음/설명서/종합 모음.txt`, `워크플로우_가이드.txt`, `history/2026-11-08/` 기록 확인.
   - `python scripts/verify_all_tools.py` 실측 실행 결과: `n8n`, `Elasticsearch(9200)`, `Sim AI(Jae's Workspace)`, `Grafana(Org 89)`, `Superset(JWT 로그인)`, `Appsmith(965ms)` 모두 정상 연결 확인, `Airbyte`는 Client ID 탑재 및 로컬 `:8000` 컨테이너 비가동 시 토큰 만료 상태임을 확인하여 Python 직접 수집 이중화 필요성 포착.

2. **STEP 2 — 단일 책임(SRP) 기반 7대 도구 역할 매핑 및 공수 절감 설계**
   - **Airbyte (`36.1`)**: 외부 시계열 ELT 동기화(`airbyte_trigger_sync`) + 비가동 시 Python `DataEngine` 직접 수집 폴백.
   - **Elasticsearch / ELK (`36.2`)**: 중앙은행 의결문·뉴스(`macro_news_docs`) Query DSL 검색 + 감사 로그(`macro_audit_logs`) SQLite Dual-Write 색인.
   - **n8n (`36.3`)**: 일일 Heartbeat·금통위 캘린더 Webhook 발화 + 조기경보(`±10%p`)·장애 멀티채널(Discord/Slack/Email) 발송.
   - **Sim AI (`36.4`)**: 6대 에이전트 vs 단일 프롬프트 A/B 비교 실험(`4.5`), L2 프롬프트 실험, 데이터 품질 감리(31.5) 제3자 독립 모델 Judge 실행(본 운영 확률 계산은 Python 코어 전담).
   - **Apache Superset (`36.5`)**: 백테스트 4층 성과 지표(RPS·Brier·신뢰도 표·BSS) 및 데이터 품질 감리 BI 대시보드(`7.4a`).
   - **Appsmith (`36.6`)**: 운영자 전용 어드민 콘솔(`11.4a`, 재보정 승인·롤백·Deep Research 업로드·긴급 점검 플래그·신고 큐) — React 어드민 직접 개발 공수를 절약하면서 대국민 웹과 권한 물리 분리(요구사항 34 달성).
   - **Grafana (`36.7`)**: API 지연·Vertex Grounding 지연(`4.68s`)·쿼터·단계별 LLM 비용·2계층 배치 Heartbeat 실시간 관제(`11.4n`).

3. **STEP 3 — 스펙 3종(`requirements.md`, `design.md`, `tasks.md`) 및 문서(`docs/`) 반영 및 검증**
   - `Requirement 36 (36.1~36.8)` 신설, 아키텍처 Mermaid 다이어그램 갱신, 태스크 90개 전수 매핑 및 `verify_specs.py` 무결성 검증 통과.

---

## 3. 시행착오 및 해결 과정

- **Airbyte 로컬 컨테이너 상태 차이 반영**: `verify_all_tools.py` 실행 시 SaaS 호스팅 5종(`n8n`, `Sim AI`, `Grafana`, `Superset`, `Appsmith`)과 자동 기동 데몬(`local_es_server.py`)은 즉시 응답했으나, `Airbyte`(`localhost:8000`)는 별도 Docker 엔진 기동 및 1개월 신청 기간 제약이 있음을 확인함. 이를 스펙에 정직하게 반영하여 Airbyte 가동 시 ELT 동기화를 호출하되 비가동 시 Python `DataEngine`이 100% 동일 스키마로 자동 폴백하도록 설계해 단일 장애점(SPOF)을 제거함.

---

## 4. 3년차 개발자가 쉽게 이해할 수 있는 관련 핵심 지식 설명

### ① 외부 관리형 도구 생태계 결합 시의 "코어 도메인 격리(Hexagonal / Ports & Adapters)" 패턴
프로젝트에서 `n8n`, `Airbyte`, `Appsmith`, `Superset`, `Sim AI`처럼 강력한 외부 도구 7개를 한꺼번에 쓸 때 가장 조심해야 할 안티패턴은 **"비즈니스 핵심 수식(예: 로지스틱 회귀 확률 계산)까지 외부 노코드 도구 노드에 흩어 놓는 것"**입니다. 그렇게 하면 버전 관리(Git), 단위 테스트(`pytest`), 재현성 검증이 불가능해집니다.
반면 **핵심 도메인 로직(정량 피처 연산·확률 산출·스키마 검증)은 순수 Python 패키지에 100% 가두고**, 바깥쪽 입출력(스케줄 트리거=`n8n`, 검색/로그=`Elastic`, 관리자 화면=`Appsmith`, BI 리포트=`Superset`, 관제=`Grafana`)만 어댑터(Port)로 꽂아 넣으면 개발 속도는 3배 빨라지면서도 테스트 가능성과 무중단 안정성을 완벽하게 지킬 수 있습니다.
