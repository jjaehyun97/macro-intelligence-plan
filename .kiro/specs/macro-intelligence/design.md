# Design Document — Macro Intelligence

## Overview

이 설계는 `requirements.md`의 MVP 범위를 구현하기 위한 구조를 정한다. 멘토링 피드백과 6대 에이전트 고도화 방침을 반영한 5대 핵심 원칙은 다음과 같다.

1. **데이터와 판단을 분리한다.** 수집·계산은 Python 코드가 하고, LLM은 정성적 맥락 해석과 구조화된 피처(`Direction × Strength`) 추출만 담당한다. LLM은 수치를 지어내지 않고 확률을 직접 산출하지 않는다.
2. **확률은 통계모형이 산출한다.** 에이전트 신호와 거시 정량 지표를 입력받아 Python 정규화 로지스틱 회귀가 3구간(인하·동결·인상) 확률을 산출하고, 소표본에 적합한 Temperature Scaling(T 1개)으로 과신을 통계적으로 보정한다.
3. **금리 경로와 시장 국면(Crisis)을 분리한다.** 금리 경로 3구간(합 100%)과 Crisis 국면은 서로 다른 축으로 독립 산출하여 정답 판정과 보정의 통계적 정합성을 확보한다.
4. **이벤트 단위 평가와 전향적 기록을 중시한다.** 일별 수만 회 백테스트 대신 금통위 결정 직전 스냅샷(24~40회) 단위로 평가하여 호출량을 95% 절감하고, 오늘부터 실제 예측을 동결 기록하는 전향적 평가(Live Track Record)를 1차 신뢰성 근거로 삼는다.
5. **작게 시작하고 안전하게 운영한다.** 한국은행 기준금리 하나, 핵심 에이전트 파이프라인, 반응형 웹 1개로 수직 슬라이스를 먼저 완주하고, 특정 금융상품 추천을 배제한 5대 면책고지 체계를 상시 가동한다.

기존 프로토타입(securefin-ai-public)의 FastAPI 백엔드, Strands Agents 오케스트레이터, MCP 서버(`bok_server`, `fss_server`, `opendart_server`, `calculator_server`, `safety_server` 등), 가드레일(PII 마스킹, Input Guard, Grounding Verification, Audit), Mock/Live 듀얼 모드, `gate_eval.py`를 재사용한다. 실제 재사용 범위는 착수 시 코드 인벤토리(tasks 0.1)로 확정한다.

## Architecture

```mermaid
flowchart TD
  U[사용자 웹 대시보드 / Electron] --> API[FastAPI · API Gateway]
  API --> ORC[Macro Orchestrator<br/>Strands Agents · Step Functions]

  subgraph INGEST[수집 · EventBridge 일일 스케줄]
    DE[Data Engine<br/>ECOS · KOSIS · FRED/ALFRED · BLS · BEA]
    ME[Market Engine<br/>국채 · 환율 · DXY · VIX · 원자재]
    NE[News Engine<br/>의결문 · 보도자료 · 허용 뉴스]
  end

  DE --> DB[(DynamoDB<br/>관측값 · vintage · 예측 이력)]
  ME --> DB
  NE --> RAW[(S3 원문)]
  NE --> IDX[(검색 색인<br/>OpenSearch 또는 대체재)]

  DB --> AN[Deterministic Analytics<br/>YoY · MoM · 추세 · Z-score · Surprise]
  AN --> AG[6 Analyst Agents<br/>물가 · 성장 · 고용 · 금융환경 · 대외 · 중앙은행]
  IDX --> AG
  AG --> CV[Cross Validation<br/>뉴스 서술 vs 실제 지표]
  CV --> SC[Scenario Engine<br/>Base · Hawkish · Dovish · Crisis]
  SC --> FC[Forecast Engine<br/>압력 지수 → 확률 → 보정 → 앙상블]
  FC --> DB
  FC --> RG[Report Generator<br/>브리핑 · 조기경보]
  RG --> OV[Output Validator<br/>grounding · 금칙 문구 · 면책]
  OV --> API

  LOCAL[로컬 LLM 워커<br/>뉴스 1차 분류 · 요약 · RSI 오차 분석] -.-> NE
  LOCAL -.-> GATE[Backtest · 평가 게이트]
  GATE -.-> FC
```

### 이벤트 드리븐 오케스트레이션 흐름 (발표 캘린더 트리거)

1. **트리거 발화**: 금통위 개최일 T-1/T-0, CPI·고용·GDP 등 주요 통계 공표 시각에 이벤트 스케줄러가 파이프라인을 기동한다. (비이벤트 시에는 마지막 스냅샷 결과를 정적 캐시로 즉시 서빙)
2. **데이터 수집 및 정규화**: Data Engine과 Market Engine이 공식 통계 및 시장 시세를 vintage as-of로 수집하고, Analytics가 YoY·Z-score·Surprise를 코드로 계산한다.
3. **뉴스 전처리**: 로컬 LLM 워커가 관련 뉴스의 중복을 제거하고 3줄 요약 및 톤 분류를 마쳐 `NewsEvent` 색인에 전달한다.
4. **6대 에이전트 추론**: 6개 특화 에이전트가 도메인별 피처를 분석하여 `AgentSignal (Direction × Strength, trend, key_drivers, rationale)`을 출력한다. (4대 안전장치: 도메인 격리, 수치 Grounding, 스키마 검증, 뉴스 교차검증 적용)
5. **확률 산출 및 보정**: Forecast Engine이 에이전트 피처와 정량 매크로 지표를 결합하여 Python 정규화 로지스틱 회귀로 3구간(인하·동결·인상) 확률을 계산하고 Temperature Scaling($T$)을 적용하며, Crisis 국면 확률을 별도 축으로 산출한다.
6. **리포트 검증 및 스냅샷 동결**: Report Generator가 시나리오 해설 카드를 작성하고 Output Validator가 5대 면책고지 및 수치 Grounding을 최종 검증한 후, 불변 스냅샷 저장소에 append-only로 동결 저장하고 웹 대시보드 캐시를 갱신한다.

### 질의응답 흐름

1. Input Guard(PII 마스킹, 인젝션 검사) → 질의 분류(전망/근거/시뮬레이션/일반).
2. 당일 캐시된 예측·에이전트 결과를 근거로 조회한다. 에이전트를 다시 돌리지 않는 것이 기본이다.
3. 답변 생성 → Output Validator(근거에 없는 수치 차단, 투자 권유 문구 차단) → 근거 카드와 함께 응답.

## Components and Interfaces

| 컴포넌트 | 책임 | 구현 | 입력 → 출력 |
| --- | --- | --- | --- |
| Macro Orchestrator | 배치·질의 실행 순서 지휘, run_id 관리 | Strands Agents SDK, AWS에서는 Step Functions | 대상·시점 → run 결과 ID |
| Data Engine | 공식 통계 수집, vintage 저장 | Python (로컬 cron → Lambda), 기존 `bok_server` 재사용 | 지표 카탈로그 → `Observation` |
| Market Engine | 시장 가격 수집, 시장 내재 기대 계산 | Python | 티커 목록 → `Observation`, `MarketImplied` |
| News Engine | 문서 수집, 중복 제거, 이벤트 추출 | Python + 로컬 LLM(1차) + 클라우드 LLM(검수) | 소스 목록 → `NewsEvent` |
| Analytics | 결정론적 연산 | Python (pandas) | `Observation[]` → `Feature[]` |
| Analyst Agents ×6 | 도메인 해석 | 클라우드 LLM + JSON Schema 출력 | `Feature[]`, `NewsEvent[]` → `AgentSignal` |
| Cross Validation | 뉴스-지표 정합성 판정 | 규칙 기반 + LLM 보조 | `NewsEvent`, `Feature` → `CrossCheck` |
| Scenario Engine | 4개 시나리오 서술·경로 | LLM 서술 + 코드 확률 | `AgentSignal[]`, `CrossCheck[]` → `Scenario[]` |
| Forecast Engine | 기간별 결과 확률, 보정, 앙상블 | Python | 신호·시장 내재 기대 → `Forecast` |
| Report Generator | 브리핑·조기경보 카드 | LLM + 템플릿 | `Forecast`, `Scenario` → `Report` |
| Policy Advisor (Report Generator 확장) | 경기 스트레스 점수, 원인 분석, 비판, 총재급 메시지, 해법, 조건부 정책 경로 | Python(점수·조건 점검) + LLM(문장) | `AgentSignal[]`, `Forecast`, 지표 Z-score → `Advisory` |
| Occupation Impact (Report Generator 확장) | 직업군별 현재·시나리오별 영향 점수, 기대 점수, 대응 조언 | Python(점수 계산) + LLM(이유·조언 문장) | 직업군 민감도 표, `Scenario[]` → `OccupationImpact[]` |
| Household Behavior (Report Generator 확장) | 가계 행동 패턴 판정, 지양 행동·대안, DSR 스트레스 테스트 | Python(규칙 판정) + LLM(원인·위험 문장) | 가계 지표, `Forecast` → `BehaviorPattern[]` |
| Research Ingest | Deep Research 보고서 저장, 주장 추출, 공식 통계 대조 | 로컬/경량 LLM + Python | 보고서 파일 또는 API 결과 → `ResearchClaim[]` |
| LLM Provider | 공급자 추상화, 대체 순서, 비용 기록 | Python 인터페이스 + `routing.yaml` | 작업·프롬프트 → 결과·토큰·비용 |
| Output Validator | 수치 grounding, 금칙 문구, 면책 삽입 | 기존 Grounding Verification 확장 | `Report` → 검증된 `Report` |
| Backtest Runner | walk-forward 백테스트, 지표 산출 | Python | vintage 데이터 → `Metrics` |
| RSI Worker | 오차 원인 분류, L1~L5 개선안 제안, 섀도 실행, 롤백 감시 | 로컬 LLM(없으면 클라우드 경량) + Python | `Metrics`, 오답 사례, 소스 기여도 → `ChangeProposal` |
| Market Impact (Report Generator 확장) | 자산별 조건부 범위·확률 가중 중앙값, 업종 영향, 자산 간 연결 | Python(이벤트 스터디·상관) + LLM(전파 경로 문장) | 시장 시세, `Scenario[]` → `MarketAsset[]` |
| Web Dashboard | 사용자 화면 | Vite + React (공개 데모 UI를 확장) | REST API → 화면 |
| Public API | 외부 연동 | FastAPI REST `/v1/...` | API Key → JSON |

### REST API 초안

| Method | Path | 설명 |
| --- | --- | --- |
| GET | `/v1/forecasts/latest?target=BOK` | 대상별 최신 기간 확률, 시나리오, 압력 지수 |
| GET | `/v1/agents/latest?target=BOK` | 6개 에이전트 신호와 근거 |
| GET | `/v1/cross-checks/latest` | 교차검증 판정 목록 |
| GET | `/v1/alerts?since=...` | 조기경보 카드 |
| GET | `/v1/backtest/summary?target=BOK` | Brier·Calibration·기준선 비교 |
| POST | `/v1/simulations/loan` | 대출·예금 시뮬레이션 (서버 저장 안 함) |
| POST | `/v1/ask` | 근거 기반 질의응답 |

## Data Models

### Observation (vintage 관측값)

DynamoDB 키: `PK = IND#{indicator}`, `SK = PERIOD#{period}#VINTAGE#{vintage}`. 시점 T 조회는 period별로 vintage ≤ T 중 최신 항목을 고른다.

```json
{
  "indicator": "KR_CPI",
  "country": "KR",
  "value": 2.1,
  "unit": "pct_yoy",
  "frequency": "M",
  "period": "2026-09",
  "release_date": "2026-10-02",
  "retrieved_at": "2026-10-02T06:01:12+09:00",
  "vintage": "2026-10-02",
  "previous": 2.3,
  "consensus": 2.3,
  "revision_of": null,
  "source": "KOSIS",
  "source_url": "https://kosis.kr/...",
  "quality": "official"
}
```

### NewsEvent

```json
{
  "event_id": "evt_20261031_001",
  "published_at": "2026-10-31T21:10:00+09:00",
  "source": "BOK_PRESS",
  "dedup_cluster": "cl_88a1",
  "event": "중동 분쟁 확대",
  "channels": ["inflation", "supply_chain"],
  "affected_indicators": ["WTI", "KR_IMPORT_PRICE", "KR_CPI"],
  "implication": "HAWKISH",
  "duration": "SHORT_MEDIUM",
  "confidence": 0.81,
  "raw_ref": "s3://macro-raw/news/2026/10/31/..."
}
```

### AgentSignal (6대 에이전트 공통 출력 규격)

```json
{
  "agent": "inflation",
  "target": "BOK_RATE",
  "run_id": "snap_BOK_20261127",
  "as_of": "2026-11-26T18:00:00+09:00",
  "direction": "DOVISH",
  "strength": 0.55,
  "trend": "DECELERATING",
  "key_drivers": [
    { "feature_id": "KR_CPI.yoy@2026-10", "value": 2.1, "surprise": -0.2, "z_score": -0.45 }
  ],
  "rationale": "헤드라인 물가가 2.1%로 목표치(2.0%)에 근접 안착하였으며, 농산물·석유류 제외 근원물가도 둔화 추세를 지속하여 금리 인하 여력을 지지함.",
  "abstain": false,
  "warnings": [],
  "model": "<bedrock-model-id>",
  "prompt_version": "inflation@v2"
}
```

#### 6대 에이전트별 세부 역할, 담당 지표 및 정책결정자 행동 패턴 반영

| 에이전트 ID | 에이전트명 (역할) | 기본 가중치 | 주요 분석 대상 및 지표 | 정책결정자 리액션 펑션 및 핵심 판단 기준 |
| :--- | :--- | :--- | :--- | :--- |
| `inflation` | 물가 분석 에이전트 | 25% | • CPI (YoY/MoM)<br>• 근원물가 (Core CPI)<br>• 수입물가지수, 기대인플레이션 | 물가상승률의 목표치(2%) 안착 여부 및 서프라이즈 분석. 유가·환율발 공급측 물가 압력의 2차 파급 효과 점검 |
| `growth` | 성장 분석 에이전트 | 15% | • 수출입 증가율(YoY)<br>• 소매판매액지수, 설비투자지수<br>• GDP 성장률, 산업활동동향 | 반도체/수출 경기와 민간소비·내수 부진 간의 양극화(K자형) 평가. 잠재성장률 하회 위험 진단 시 DOVISH 압력 도출 |
| `labor` | 고용 분석 에이전트 | 15% | • 취업자 수 증감(YoY)<br>• 실업률, 고용률, 임금상승률 | 완전고용 상태 점검 및 고령화에 따른 고용 착시 보정. 서비스업 임금발 인플레이션 고착화 위험 점검 |
| `financial` | 금융환경 분석 에이전트 | 20% | • 원/달러 환율<br>• 가계대출 잔액·증감액<br>• 서울 주택매매가격지수, 국고채 스프레드 | **한은 총재의 핵심 고민 반영**: 수도권 부동산 가격 급등 및 가계부채 누증 시 '금융안정'을 최우선하여 조기 금리 인하를 제약(HAWKISH 압력) |
| `global` | 대외·지정학 분석 에이전트 | 10% | • WTI 국제유가, 원자재 가격<br>• 미국 CPI 및 달러인덱스(DXY)<br>• 미 국채 금리(2Y/10Y) | 중동 분쟁 등 공급망 쇼크, 연준(Fed)의 긴축 장기화(Higher for longer)에 따른 한-미 금리 역전차(자본유출 리스크) 점검 |
| `centralbank` | 중앙은행 커뮤니케이션 분석 | 15% | • 금통위 의결문 및 의사록 텍스트<br>• 한은 총재 기자회견 Q&A<br>• 미국 Fed 점도표 중간값 | **정치경제적/행동 패턴 포착**: 의결문 문구 변화(Tone Analysis), '금융안정' vs '경기' 언급 비중, 금통위원 소수의견(Dovish/Hawkish 소수파 출현) 포착 |

#### 4대 안전장치
1. **도메인 격리**: 각 에이전트는 본인의 전문 도메인 도구/데이터만 조회 가능
2. **수치 Grounding 검증**: rationale에 언급된 모든 숫자는 입력 Feature와 일치해야 하며 미일치 시 반려
3. **스키마 검증 및 결측 처리**: JSON 스키마 위반 시 2회 재시도, 지속 실패 시 해당 축 결측(`abstain=true`) 처리
4. **뉴스 교차검증**: 언론의 과장·선동성 뉴스를 공식 통계 지표와 대조하여 일치성(`CONSISTENT, PARTIAL, CONFLICT`) 검증 및 가중치 조정

### Forecast와 Outcome

```json
{
  "forecast_id": "fc_BOK_3M_20261101",
  "target": "BOK_RATE",
  "horizon": "3M",
  "created_at": "2026-11-01T05:40:00+09:00",
  "inputs_vintage": "2026-10-31",
  "probs": { "hike": 0.10, "hold": 0.55, "cut": 0.35 },
  "scenarios": { "BASE": 0.55, "HAWKISH": 0.10, "DOVISH": 0.27, "CRISIS": 0.08 },
  "pressure_index": -0.055,
  "confidence": 0.72,
  "model_version": "agg@v1+calib@2026-10",
  "llm_adjustment": { "delta_pp": 0, "reason": null }
}
```

결과 확정 시 `{ "forecast_id", "resolved_at", "outcome": "hold" }`를 별도 테이블에 추가하고 Brier Score를 계산한다.

### 결과 범주 정의

- BOK·Fed: 예측 기간 말 정책금리 − 예측 시점 정책금리가 양수면 인상, 0이면 동결, 음수면 인하.
- 원/달러: 기간 말 변화율이 +1.5% 초과면 상승(원화 약세), −1.5% 미만이면 하락, 그 사이는 보합. 임계값은 과거 변동성 기준으로 재검토한다.

## 확률 집계와 보정

### 1. 역할 분리 원칙
- LLM은 정성적 해석과 피처 추출(`Direction × Strength`)만 담당하며, 최종 확률 계산 경로에 LLM 생성 숫자가 직접 투입되지 않는다. (과신 경향이 있는 LLM Confidence 합산 금지)
- 확률 계산은 엄격히 Python 통계모형이 전담한다.

### 2. 정책 압력 지수 및 정규화 로지스틱 회귀
1. **에이전트 피처 인코딩**: 각 에이전트의 신호는 `s_i = direction_i × strength_i` (범위: −1.0 ~ +1.0)로 정량화된다.
2. **정책 압력 지수 (Pressure Index)**: 도메인 가중치 $w_i$를 결합하여 산출한다:
   $$P = \sum_{i=1}^{6} w_i \cdot s_i \quad (	ext{단, } \sum w_i = 1)$$
3. **3구간 확률 산출 (다항 로지스틱 회귀)**:
   정량 거시 피처(물가 갭, 시장금리 변화, 서프라이즈)와 에이전트 신호를 결합한 입력 벡터 $x$에 대해 기준금리 3구간(인하, 동결, 인상) 확률을 계산한다:
   $$p(k \mid x) = rac{\exp((W_k \cdot x + b_k) / T)}{\sum_{j} \exp((W_j \cdot x + b_j) / T)}, \quad k \in \{	ext{인하, 동결, 인상}\}$$
   - $T$: Temperature Scaling 보정 온도 (단일 파라미터).

### 3. Temperature Scaling 단일 파라미터 보정
- 금통위 결정 표본(24~40회)은 머신러닝 관점에서 소표본이므로, Isotonic Regression처럼 파라미터가 많은 보정 모델은 과적합을 유발한다.
- 따라서 자유도 1의 스칼라 파라미터 $T$만을 NLL(음의 로그우도) 최소화로 적합하여 확률 분포의 과신을 정밀하게 교정한다.

### 4. Crisis 국면 확률의 직교 분리
- 금융 스트레스 및 위기 국면(Crisis)은 금리 방향(인하/동결/인상)과 본질적으로 성격이 다른 시장 국면 변수이다.
- 따라서 하나의 4개 범주 확률 벡터로 묶지 않고, **Crisis 국면 확률은 VIX·환율 변동성·단기자금시장 스프레드 임계치를 기반으로 별도 축의 확률로 분리 산출**한다.

## 백테스트 방법론 및 성과 지표 체계

### 1. 금통위 결정 직전 스냅샷 단위 평가
- 일별 5개년 백테스트는 금통위가 연 8회만 열리므로 불필요한 반복 호출과 비용 폭증을 초래한다.
- 따라서 **금통위 결정 직전 시점(연 8회 × 3~5년 = 24~40회 스냅샷)**을 단위로 as-of 빈티지 데이터셋을 구축해 평가한다. (호출량 95% 이상 절감)

### 2. 3중 정보 누수(Data Leakage) 통제
1. **데이터 수정 누수 방지**: 과거 시점 실제 발표치(Vintage)를 보존하여 사후 수정치 사용을 원천 차단.
2. **라벨 누수 방지**: 결정 시점 T 이후에 공표된 지표나 뉴스가 스냅샷에 섞이지 않도록 엄격한 타임스탬프 필터링 적용.
3. **모델 기억 누수(Look-ahead bias) 통제**: LLM이 사전학습으로 과거 금리 결정을 이미 알고 있는 문제를 해결하기 위해, 사전학습 컷오프 이후 구간을 1차 평가 구간으로 삼고 **오늘부터 실제 예측을 동결 기록하는 전향적 평가(Live Track Record)를 1차 신뢰성 근거**로 확립한다.

### 3. 4층 성과 지표 체계
| 계층 | 핵심 질문 | 주요 지표 | 설명 |
| :--- | :--- | :--- | :--- |
| **1층. 정확도** | 확률이 실제 결과와 얼마나 가까운가? | **RPS (Ranked Probability Score)**, Brier Score | 순서형(인하<동결<인상) 오차 거리를 반영하는 RPS 주지표 채택 |
| **2층. 보정** | 70%라고 예측한 사건이 실제로 70% 일어났는가? | 3구간 신뢰도 표, ECE (Expected Calibration Error) | 소표본에서는 세밀한 곡선 대신 구간 3개 표와 ECE로 보정도 검증 |
| **3층. 상대 우위** | 단순한 방법보다 실제로 우수한가? | **Brier Skill Score ($BSS = 1 - BS_{model} / BS_{baseline}$)** | 베이스라인(B1: 직전 동결 유지, B2: 시장 내재 기대) 대비 개선율 검증 |
| **4층. 경제적 가치** | 이 예측으로 판단하면 실제 이득인가? | 변동/고정금리 대출자 이자비용 차이 | 대출 상환액 시뮬레이터와 연계하여 실질적 재무 효용 측정 |

## 하이브리드 추론과 비용

| 작업 | 담당 | 이유 |
| --- | --- | --- |
| 수집, 연산, 확률 집계, 시뮬레이션, 백테스트 지표 | 코드 | 재현성, 비용 0 |
| 뉴스 중복 판정 보조, 1차 분류·요약, 이벤트 후보 추출, RSI 오차 분석 초안 | 로컬 LLM (Mac mini 등, Ollama + Qwen/Llama 계열 경량 모델) | 호출량이 많고 난도가 낮음 |
| 6개 에이전트 해석, 시나리오 서술, 최종 리포트, 질의응답 | 클라우드 LLM (Bedrock) | 추론 품질이 중요함 |

비용 통제:

- 하루 1회 배치 후 결과를 캐시하고, 질의응답은 캐시된 결과를 근거로 쓴다.
- 에이전트 입력은 원시 시계열이 아니라 feature 요약으로 줄인다.
- 지원 모델이면 프롬프트 캐싱을 쓴다. 단계별 토큰 사용량을 기록하고 AWS Budgets 알람을 건다.
- 수행계획서에 적은 Claude 3.5 Sonnet은 구형 모델이라 Bedrock에서 지원이 끝났을 수 있다. 모델 ID는 설정값으로 분리하고 구현 시점에 제공 모델을 확인한다.
- OpenSearch Serverless는 최소 용량 과금이 있어 개인 예산에 부담일 수 있다. 요금을 확인한 뒤, MVP 단계에서는 로컬 벡터 DB나 SQLite FTS 같은 대체재도 비교한다.

## Security & Compliance

- **비밀정보**: Secrets Manager(로컬 `.env`, `.gitignore` 등록). 로그 마스킹.
- **권한**: 수집기·에이전트별 IAM Role 최소 권한. 예: News Engine은 원문 버킷 쓰기와 색인 쓰기만 허용한다.
- **입력**: 수집 텍스트는 구분자로 감싸 데이터로만 전달하고, 해당 단계에는 도구 호출 권한을 주지 않는다. 사용자 질의에는 기존 Input Guard와 PII 마스킹을 적용한다.
- **출력**: 근거에 없는 수치 차단, 투자 권유 금칙 패턴 검사, 면책 고지 자동 삽입.
- **규제**: 불특정 다수에게 유료로 투자 판단 정보를 주면 유사투자자문업 신고, 개별 맞춤 조언이면 투자자문업 등록이 문제될 수 있다. MVP는 무료 CBT, 특정 종목·상품 권유 없음, 거시 전망과 비용 계산 중심으로 범위를 제한한다. 유료화 전에는 법률 멘토링과 전문가 확인을 받는다.
- **데이터 라이선스**: 소스별 이용조건 표(상업적 이용, 재배포, 출처 표시)를 만들고, 확인 전에는 수집하지 않는다. 뉴스 API와 시장 컨센서스는 유료인 경우가 많다.
- **개인정보**: CBT 참가자 정보는 최소로 받고, 시뮬레이션 입력은 브라우저 안에서 계산하는 것을 기본으로 한다.

## 운영 안정성과 비용 보호 (참고 자료 2차 검토 반영)

세션 9의 참고 자료(제임스 가이드·AWS 노트·랩) 2차 검토에서 나온, 1인 운영의 장애·비용·데이터 손실을 줄이는 구체 장치다. 요구사항 32~35와 짝을 이룬다.

### API 남용 방지 (요구사항 32)

- **두 겹 비용 방어**: (1) 호출자 단위 한도 — API Gateway usage plan(키별 일 쿼터)과 스테이지·라우트 스로틀, `/v1/ask`는 IP·세션당 분당·일 상한. (2) 계정 단위 — 예산 80% 알림·100% 자동 중지(기존). 1차가 먼저 막고 예산 중지가 마지막에 막는다. 예산 중지 직전에 질의 경로만 먼저 끊는 단계를 둬서 일일 배치는 유지한다.
- **엔드포인트 유형**: usage plan·API 키 쿼터는 API Gateway REST API에서만 지원한다. HTTP API는 스로틀만 된다. 착수 시 유형을 확정한다.
- **`/v1/ask` 실패 경로**: 동기 호출은 통합 타임아웃(REST 기본 약 29초) 안에서 설계하고, 초과가 예상되면 job id 발급 후 폴링(WebSocket은 범위 밖). 429·5xx는 간격 둔 재시도 2회, 최종 실패는 근거 카드 안내. 실패 호출은 사용량에서 차감한다. 전송 중 버튼 잠금으로 중복 제출을 막는다.
- **Public API 키**: 발급·폐기·재발급, 키별 호출 로그, 헤더 전달만 허용.

### 운영 데이터 보호 (요구사항 33)

- **삭제 보호 계층**: `attribute_not_exists`(덮어쓰기 방지) + PITR(35일 시점 복구) + DynamoDB DeletionProtection(테이블 삭제 방지) + S3 Versioning·Block Public Access(객체 삭제·노출 방지). 예측 이력은 런타임 IAM에서 Update·Delete를 Deny해 append-only를 기술적으로 강제한다.
- **환경 분리**: dev/prod를 테이블·버킷 접두사와 IAM Role로 나눈다(가능하면 별도 계정). AI 코딩 도구 세션에는 운영 쓰기 권한을 주지 않는다.
- **스키마 변경**: 응답·저장 항목에 `schema_version`. 필드는 추가 → 이전 → 유예 → 삭제 순서로 바꾸고 되돌리기 절차를 함께 둔다.
- **백업**: vintage·백테스트·감사 로그를 주기적으로 다른 계정·리전 또는 로컬로 내보내고 복원 리허설 1회.

### 운영자 기능 접근 통제 (요구사항 34)

- 운영자 인증(Cognito 유저 풀 + MFA, Authorization Code + PKCE)으로 승인·업로드·롤백·감사 로그 조회를 보호하고 일반 API와 권한을 분리한다. 권한은 요청마다 서버가 검사한다(버튼 숨김만으로 끝내지 않는다).
- 되돌리기 어려운 조작 앞에 영향 요약(섀도 성적 비교)과 사유 입력·재확인을 둔다. 승인 대기 제안이 N일을 넘으면 경고하고 오래된 섀도 지표는 재평가한다.
- **긴급 중단·정정**: 기능 플래그로 화면·API·PDF 최신 결과를 "점검 중"으로 바꾸거나 직전 run_id로 되돌린다. 정정 사유·이력은 "모델 변경 이력"에 공개한다.

### 관측성·배포 (요구사항 16·33)

- **알람 지표**: Step Functions `ExecutionsFailed`·`TimedOut`, DLQ `ApproximateNumberOfMessagesVisible` > 0, Bedrock 스로틀·오류 수, 단계별 토큰 커스텀 메트릭, "07시까지 성공 이벤트 없음"(배치 미완료). Budgets 알람과 별개다.
- **추적**: StrandsTelemetry(OTel) → CloudWatch로 run_id → 에이전트 → 도구 → LLM 호출을 잇고, `trace_attributes`에 run_id·agent·prompt_version·model_id를 붙여 감사 로그·`gate_history`와 같은 키로 묶는다. 캐시 적중률(`cacheReadInputTokens`)도 기록해 프롬프트 캐싱 효과를 확인한다.
- **CI 게이트**: 시크릿 스캔(gitleaks 등), pytest·Vitest, lint, typecheck, "LLM 모듈 → 계산 모듈 import 금지" 정적 검사를 한 명령(`make check`)으로 묶어 PR·배포 전 실행하고, 하나라도 실패하면 막는다. CI와 로컬이 같은 명령을 쓰고, 의존성은 잠금 파일로 고정한다.
- **IaC**: 인프라를 SAM 또는 CDK로 정의하고, 배포 전 변경 세트(diff) 확인·실패 시 롤백, CI에서 cdk-nag(또는 cfn-guard)로 정책 검사, IAM은 Access Analyzer로 미사용 권한 점검. 이 기록을 감리 "변경관리"와 연결한다.
- **CORS**: Vercel 프론트와 AWS API 도메인이 다르므로 허용 출처 목록으로 고정한다(와일드카드 금지). 운영·개발 출처를 분리한다.
- **리전**: Bedrock 리전과 교차 리전 Inference Profile 사용 여부를 정해 기록하고, 질의 입력(PII 마스킹 후)이 국외 리전에서 처리되면 이용자 고지(요구사항 31.9)에 반영한다.
- **MCP·로컬 LLM 노출**: MCP streamable HTTP 서버는 인증 토큰을 필수로 하고 사설망에 바인딩한다. Mac mini의 Ollama는 인터넷 포트를 열지 않고 VPN·터널로만 연결하며 토큰을 주기적으로 회전한다.
- **시각 저장**: `as_of`·`retrieved_at`·`resolved_at`은 UTC(오프셋 포함 ISO 8601)로 저장하고 화면에는 KST로 표시한다. 미국 지표(FRED)와 섞을 때 하루가 어긋나는 as-of 누출을 막는다. 서머타임 경계 테스트를 둔다.

### 개발 도구 안전 (AI 코딩 사고 방지)

참고 자료(바이브코딩 안전가이드)에 AI 코딩 도구가 PowerShell과 CMD를 섞어 쓰다 따옴표 이스케이프 오류로 `rmdir /s /q F:\`를 실행해 드라이브를 지운 사례가 있다. 이 프로젝트도 Windows·한글 경로 환경이라 같은 위험이 있다.

- Kiro PreToolUse 훅으로 위험 명령을 차단한다: `rm -rf`, `Remove-Item -Recurse`, `git push --force`, `git reset --hard`, `aws dynamodb delete-table`, `aws s3 rm --recursive`, `aws s3 rb`.
- 작업 범위를 레포 폴더로 한정하고, 운영 자격증명은 코딩 도구 세션에 두지 않는다(요구사항 33.2).
- 홈 디렉터리나 상위 경로에서 git·삭제 명령을 실행하지 않는다(자격증명·다른 프로젝트 포함 위험).

## Error Handling

| 상황 | 처리 |
| --- | --- |
| 원천 API 실패 | 재시도 3회 → `stale` 표시 → 직전 정상 vintage 사용, 화면 경고 |
| 에이전트 스키마 실패 | 재요청 2회 → 결측 처리(confidence 0), 리포트에 표시 |
| 확률 합 오류·NaN | 발행 차단, 전일 예측 유지, 운영 알림 |
| 로컬 LLM 장애 | 클라우드 대체 또는 해당 단계 생략(뉴스 가중치 0), 결과에 표시 |
| 컨센서스 미확보 | Surprise `null`, `model_surprise`로 대체 |
| 에이전트 출력 잘림(`max_tokens`) | `stopReason` 기록, 스키마 실패와 구분해 출력 한도 조정 또는 결측 처리(같은 한도로 재요청 반복 금지) |
| LLM 스로틀링(`ThrottlingException`) | 지터 지수 백오프 재시도(스키마 재요청 2회와 별도 집계), 동시 호출 상한, 쿼터 사전 점검 |
| 필수 지표 `stale` 다수 | 에이전트별 stale 비율이 임계 초과면 그 에이전트 결측 처리, 전체 임계 초과면 발행 보류·"갱신 지연" 표시 |
| `/v1/ask` 타임아웃·429·5xx | 간격 둔 재시도 2회 → 실패 시 근거 카드 안내, 실패 호출은 사용량 차감, 중복 제출 잠금 |

## Policy Advisor·Occupation Impact 설계

예측 결과를 "지금 무엇이 문제이고 무엇을 해야 하나"(정책 진단)와 "내 직업군에 유리한가"(직업군 영향)로 번역하는 출력 단계다.

- **새 분석 에이전트를 만들지 않는다.** 6대 에이전트와 Scenario·Forecast 결과를 입력으로 쓰는 출력 단계이므로 Report Generator를 확장한다. 서약서 7항의 핵심 구조(6개 에이전트 교차검증 + 확률 시나리오)도 바뀌지 않는다.
- **경기 스트레스 점수** (코드): 지표마다 나쁜 방향(`badWhen`: high/low)을 정하고 `adverse = clamp(±z, 0, 2)`, `score = Σ(w·adverse)/Σw/2×100`. 0~29 안정, 30~59 주의, 60 이상 경보. 국내(내수·고용·가계대출·집값·환율·수출)와 대외(유가·미국 CPI·달러)를 따로 계산한다.
- **원인·비판·연설·해법** (LLM): 입력은 점수, 기여도 상위 지표, 시나리오 확률, 중앙은행 의결문 분석 결과로 한정한다. 해법은 `Prescription { priority, area, owner, action, effect, tradeoff, kpi, horizon }` 스키마로 받는다.
- **조건부 정책 경로**: `PolicyTrigger { condition, response, scenario }`. 조건은 지표 임계값 규칙으로 저장해 일일 배치에서 코드가 충족 여부를 점검하고, 충족 시 조기경보로 알린다.
- **직업군 영향**: `Occupation { now, scenarios: Record<ScenarioId, number>, ... }`, 점수 −2~+2, ±0.75로 유리·불리 판정, 기대 점수는 시나리오 확률 가중 평균. MVP는 전문가 판단 표로 시작하고, 이후 업종별 취업자·임금·대출 연체율 통계와 금리 변화의 회귀(민감도)로 보정한다. 표는 버전을 기록한다.
- **안전장치**: 연설은 "AI가 쓴 가상 연설"로 표시하고 실제 인물 이름이나 발언으로 꾸미지 않는다. Output Validator가 근거 지표에 없는 수치와 상품·종목 권유 문구를 차단한다. 직업군 조언에는 "개인 상황에 따라 다름" 고지를 붙인다.
- 데모 구현: `macro-intelligence-demo/src/lib/policy.ts`, `src/data/policy.ts` (문서: `docs/macro-intelligence-demo/policy.md`).

### 정부 정책 점검 (Policy Advisor 안의 절)

- 비판적 평가(문제점)와 해결 방안(무엇을 해야 하나) 사이에 "지금 정부가 무엇을 하고 있나"를 넣는다. 스키마: `GovPolicy { country, area, current, verdict, assessment, improvement, targetIndicator, pathway }`.
- `current`는 News Engine이 수집한 정부·중앙은행 발표에서 "진행 중 정책" 이벤트로 만들고, `verdict`는 관련 지표 추이(정책 시행 전후 변화)로 코드가 1차 판정한 뒤 LLM이 설명을 쓴다.
- 탭을 따로 만들지 않은 이유: 원인 → 비판 → 정책 점검 → 해법이 한 흐름이고, 따로 두면 비판·해법과 내용이 겹친다.

### 가계·개인 행동 진단 (Household Behavior)

정책 진단이 거시(정부·중앙은행) 관점이라면 이 단계는 미시(가계·개인) 관점이다. 직업군 영향이 "어떤 직업이 유리한가"라면 이 단계는 "어떤 행동이 위험한가"를 다룬다.

- 입력: ECOS 가계신용·가계대출, 한국은행 소비자동향조사(주택가격전망 CSI), 금융안정보고서의 연령대별·금리유형별 대출, 여신금융협회 카드론·리볼빙 통계. 일부는 월·분기 단위라 vintage 규칙을 그대로 적용한다.
- 패턴 판정: `BehaviorPattern { signal[], psychology, risk, avoid[], instead[], level }`. 신호 임계값(예: 주택가격전망 CSI > 115 + 20~30대 주담대 비중 상승 → "영끌 매수" 경보)은 규칙으로 코드가 판정하고, LLM은 원인·위험 문장만 쓴다. 위험 문장 속 확률은 Forecast 값과 일치해야 한다(Output Validator 검사).
- 스트레스 테스트: `monthlyPayment`(finance.ts)와 `dsrPct`·`dsrLevel`(policy.ts)로 금리 +0.5·+1·+2%p의 월 상환액과 DSR을 브라우저에서 계산한다. 서버 전송 없음.
- 데모 구현: `src/data/household.ts`, `src/components/Household.tsx`.

## 외부 리서치 연동 (Research Ingest)

매일 아침 Gemini Deep Research로 받는 경제동향 보고서를 "보조 근거"로 넣는다. 공식 통계를 대체하지 않는다.

- **수집 경로 두 가지**
  1. 수동: 보고서 파일(PDF·Markdown)을 업로드 폴더나 S3/GCS에 넣으면 배치가 읽는다. Gemini 앱에서 받은 보고서를 그대로 쓰는 경로이며 항상 가능하다.
  2. 자동: Gemini API의 Deep Research 에이전트(Interactions API로만 호출 가능, 현재 프리뷰)를 일일 배치에서 실행한다. 프리뷰라 사양·가격이 바뀔 수 있으므로 착수 시 확인하고, 실패하면 수동 경로로 돌아간다. ([Gemini Deep Research agent](https://ai.google.dev/gemini-api/docs/deep-research))
- **처리 순서**: 원문 저장(vintage, 프롬프트 버전) → 로컬 또는 경량 LLM으로 주장(claim) 추출 `{ statement, value, unit, source_url, as_of }` → 공식 지표와 대조(일치·불일치·확인 불가) → News Engine 이벤트와 같은 채널 체계로 합류.
- **품질 규칙**: 출처 URL이 없는 수치는 버린다. 공식 통계와 다르면 공식 값을 쓰고 불일치를 기록한다. 보고서 텍스트 안의 지시문은 데이터로만 다룬다.
- **효과 검증**: 백테스트에서 "보고서 없음 / 있음" 두 경로의 Brier Score를 비교하고, 나아질 때만 기본 경로에 넣는다. 과거 날짜 보고서는 다시 만들 수 없으므로(검색 결과가 현재 시점 기준) 실시간 예측 기록으로만 평가한다.

## 클라우드·LLM 이식성과 경우의 수

### 공통 인터페이스

```text
LLMProvider.generate(task, prompt, schema) -> { text | json, model, tokens, cost, grounding? }
  구현: BedrockProvider, VertexGeminiProvider, LocalProvider(Ollama/MLX), RuleBasedProvider
routing.yaml:
  news_triage:   [local, vertex:gemini-flash, bedrock:haiku, rules]
  agent_reason:  [bedrock:sonnet, vertex:gemini-pro]
  report:        [bedrock:sonnet, vertex:gemini-pro, template]
  research:      [vertex:deep-research, manual-upload]
```

단계마다 대체 순서를 두고, 모두 실패하면 직전 정상 결과를 `stale`로 내보낸다. 확률·시뮬레이션·점수는 LLM을 쓰지 않으므로 어떤 경우에도 계산된다.

### Google 검색 그라운딩

- Vertex AI의 Grounding with Google Search는 최신 웹 정보를 근거와 함께 받아 정책 동향·뉴스 보강에 쓸 수 있다.
- 그라운딩 응답과 함께 검색 제안(Search suggestions)이 오면 실제 서비스 화면에 표시해야 한다는 요건이 있다. ([Use Google Search suggestions](https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/grounding-search-suggestions)) 그래서 그라운딩 결과를 사용자에게 직접 보여주는 질의응답에는 검색 제안 영역을 두고, 수집 단계에서만 쓰는 경우의 약관 해석은 착수 시 확인한다.
- 그라운딩은 호출당 과금이 붙으므로 하루 1회 배치와 캐시로 호출 수를 고정한다.

### 구성별 기능 보장

| 구성 | 수집·스케줄 | 뉴스 1차 분류 | 에이전트·리포트 | 외부 리서치 | 비용·운영 |
| --- | --- | --- | --- | --- | --- |
| A. AWS + Mac mini (기본안) | Lambda · EventBridge | 로컬 LLM | Bedrock | 수동 업로드 | 가장 낮음 |
| B. AWS, Mac mini 없음 | Lambda · EventBridge | Bedrock 경량 모델 배치 | Bedrock | 수동 업로드 | 분류 비용 증가 → 건수 상한·캐시 |
| C. 멀티 클라우드 체리피킹 | AWS 유지 | 로컬 또는 Gemini Flash | Bedrock + Vertex 그라운딩 | Deep Research API | 키·과금·로그 이원화 |
| D. Google Cloud 중심 | Cloud Run Jobs · Scheduler | Gemini Flash | Vertex Gemini + 그라운딩 | Deep Research API | 기존 AWS 프로토타입 이전 비용 |
| E. 최소 비용 폴백 | 로컬 스케줄러·GitHub Actions | 규칙 기반 | 결정론 + 템플릿 문장 | 수동 | 문장 품질만 낮아짐 |

- 저장소도 인터페이스로 감싼다(DynamoDB ↔ Firestore, S3 ↔ GCS, 로컬은 SQLite·파일). 화면은 REST 계약만 보므로 바뀌지 않는다.
- 멀티 클라우드는 "AWS 인프라 + Vertex는 그라운딩·Deep Research만" 같은 좁은 체리피킹부터 시작한다. 전체를 옮기는 D는 크레딧·비용을 확인한 뒤 판단한다.
- 운영기관이 지원하는 클라우드 크레딧 종류에 따라 기본 구성을 W1에 확정한다.

### 구성 D 상세: Google Cloud 전면 사용 시 아키텍처

운영기관 크레딧이 Google Cloud로 나오거나 Gemini·Deep Research를 적극 쓰기로 하면 구성 D를 기본안으로 쓴다. AWS 구성과 **같은 컴포넌트 경계·REST 계약·결정론 경로**를 유지하고, 인프라 서비스만 바꾼다. 아래는 AWS → Google Cloud 대응표다.

| 역할 | AWS (구성 A/B) | Google Cloud (구성 D) | 비고 |
| --- | --- | --- | --- |
| 일일 배치 실행 | Lambda | Cloud Run Jobs | 15분 제한 없음 → 긴 배치에 유리. Graph 한 단계는 그대로 |
| 스케줄 | EventBridge Scheduler (`Asia/Seoul`) | Cloud Scheduler (cron, `Asia/Seoul`) | 타임존 동일 명시 |
| 오케스트레이션 | Step Functions | Workflows | 단계 Retry·Catch·타임아웃 동일 설계. Strands Graph는 한 단계 안에서 돈다 |
| 관측값·예측 이력 DB | DynamoDB | Firestore (Native) | `attribute_not_exists` ↔ 트랜잭션 `create` 조건, PITR ↔ Firestore PITR |
| 원문·리포트 저장 | S3 | Cloud Storage(GCS) | 버전 관리·공개 차단·수명주기 동일 |
| 검색 색인 | OpenSearch/대체재 | 로컬 대체재 또는 Vertex AI Vector Search | 비용 비교 후 MVP는 SQLite FTS 우선(동일) |
| LLM(해석·서술) | Bedrock | Vertex AI Gemini | `VertexGeminiProvider`로 이미 추상화됨 |
| LLM(뉴스 1차) | 로컬/Bedrock 경량 | Gemini Flash | `routing.yaml`만 교체 |
| 외부 리서치·그라운딩 | (해당 없음/제한) | Deep Research API, Grounding with Google Search | 구성 D의 가장 큰 이점 |
| API 관문·요청 한도 | API Gateway REST(usage plan) | API Gateway(Apigee) 또는 Cloud Run + 자체 레이트리밋 | **주의**: 구성 D는 usage plan 상당 기능을 직접 확인해야 한다(아래) |
| 비밀 관리 | Secrets Manager | Secret Manager | 요구사항 23.6 |
| 인증 | Cognito | Identity Platform / Firebase Auth | 운영자 MFA, 사용자 로그인(요구사항 34·35) |
| 관측성 | CloudWatch + X-Ray | Cloud Logging + Cloud Monitoring + Cloud Trace | OTel 익스포터만 교체, `trace_attributes` 동일 |
| IaC | SAM/CDK | Terraform(google provider) 또는 gcloud + cdk-tf | 변경 세트·정책 검사 동일 |
| CI | (공통) GitHub Actions | 동일 | 클라우드 무관 |
| 프론트 | Vercel | Vercel 그대로 | 화면은 REST만 봄 |

구성 D에서 특히 확인·조정할 점:

- **요청 한도(요구사항 32)**: AWS의 API Gateway usage plan에 1:1 대응하는 기능이 Google 쪽에서는 제품에 따라 다르다. Apigee는 쿼터·스파이크 제어를 제공하지만 비용이 크고, Cloud Run 단독이면 레이트리밋을 애플리케이션(또는 앞단 Cloud Armor)에서 직접 구현해야 한다. 착수 시 둘을 비교해 1차 비용 방어를 어디서 할지 정한다.
- **그라운딩 표시 요건(요구사항 23.5)**: Grounding with Google Search 결과를 사용자에게 보여줄 때 검색 제안(Search suggestions) 표시 요건을 지킨다. 구성 D는 이 경로를 더 자주 쓰므로 질의응답 화면에 검색 제안 영역을 기본 배치한다.
- **운영 데이터 보호(요구사항 33)**: Firestore는 PITR과 보안 규칙으로, GCS는 객체 버전 관리·보존 정책(Bucket Lock)으로 AWS의 DeletionProtection·Object Lock에 대응한다. append-only 강제는 IAM + 보안 규칙에서 쓰기만 허용하고 수정·삭제를 막는 방식으로 구현한다.
- **데이터 상주(요구사항 31.9)**: Vertex·Gemini 처리 리전(예: `asia-northeast3` 서울)과 Deep Research의 처리 위치를 확인해 국외 처리 고지에 반영한다.
- **마이그레이션 비용**: 기존 프로토타입(securefin-ai-public)이 AWS 기준이므로, 전면 이전(D)은 저장소·인증·배치 재작성 비용이 든다. 그래서 기본 전략은 "구성 C(AWS 유지 + Vertex는 그라운딩·Deep Research만)로 시작 → 크레딧이 Google 중심이면 D로 승격"이다. 저장소·LLM·스케줄을 모두 인터페이스로 감싼 설계 덕분에 화면과 Public API 계약은 바뀌지 않는다.

이 대응표와 구성 A~E 전환은 요구사항 23.7의 "구성별 기능 보장 회귀 테스트"로 검증한다(tasks 11.6).

## 자산시장 영향 (Market Impact)

시나리오 탭의 방향표(▲▼−)는 요약으로 두고, 별도 탭에서 주식(코스피·코스닥·S&P 500·나스닥, 국내·미국 업종), 코인(BTC·ETH), 원자재(WTI·금·구리)를 자세히 다룬다. 정보량이 시나리오 탭의 다른 내용(경로·전파 경로)보다 많아 탭을 나눴다.

- **조건부 범위**: `MarketAsset.scenarios: Record<ScenarioId, [lo, hi]>`. 과거 금리 국면을 시나리오 유형(동결 장기화·인상·인하 전환·위기)으로 라벨링하고, 국면 시작 후 3개월 실현 변동률의 25~75 백분위를 범위로 쓴다(이벤트 스터디). 표본이 적은 위기 유형은 범위를 넓히고 표본 수를 함께 표시한다.
- **집계**: 확률 가중 중앙값 `Σ p_s · mid(range_s)`, 상승 확률 `Σ p_s [mid > 0]`(`lib/markets.ts`). 확률은 BOK 3M 시나리오를 쓴다.
- **민감도·연결 고리**: 금리·달러·위험선호 민감도는 일간 수익률 회귀 계수 부호로, 자산 간 상관은 최근 90일 실측으로 계산한다.
- **일관성 검사**: 시나리오 탭 요약표의 방향과 범위 중앙값 부호가 다르면 배치를 경고로 표시한다(데모는 `markets.test.ts`).
- **사후 평가**: 실현값의 범위 커버리지(목표 50% 안팎)를 기록해 RSI L4 입력으로 쓴다.
- **규제 경계**: 방향·범위·원인 설명까지만 제공하고 목표가·매매 신호는 만들지 않는다. 범위 공개 수준은 법률 멘토링 결과로 조정한다.
- 데모 구현: `src/lib/markets.ts`, `src/data/markets.ts`, `src/components/Markets.tsx`.

## 데이터 소스 카탈로그

세부 목록(가입처, API 키, 크롤링·공공데이터·그라운딩 구분, 우선순위)은 루트의 `Macro_Intelligence_데이터소스_목록.txt`에 정리했다. 설계 원칙만 적는다.

| 유형 | 예시 | 역할 | 규칙 |
| --- | --- | --- | --- |
| 공식 API (키) | ECOS, KOSIS, R-ONE, FRED/ALFRED, BLS, BEA, EIA, OpenDART, FISIS, KRX | 판단의 기준 값 | vintage 저장, 이용조건 표 |
| 공개 API (무키) | Treasury Fiscal Data, IMF·OECD·World Bank, 업비트·거래소 시세, GDELT | 보완·시장 시세 | 호출 제한·지역 제한 확인 |
| 공공데이터포털 | 실거래가, 관세청 수출입 | 부동산·수출 세부 | 활용신청 후 사용 |
| 크롤링·RSS | 한국은행·연준 발표문, 정책브리핑, 부처 보도자료, FreeSIS | 정책·텍스트 | robots.txt·약관, 하루 1회, 본문 재배포 금지 |
| 그라운딩·Deep Research | 컨센서스, 정책 최신 변경, ETF 자금 흐름, 해외 발표 요지 | 보조 근거 | 출처 URL 필수, 공식 값 덮어쓰기 금지 |
| 유료 | Bloomberg·LSEG 컨센서스, LME·LBMA, CME | 효과 확인 후 | RSI L3 기여도 평가로 도입 결정 |

## 자기개선 루프 (RSI) 설계

매일 예측 → 채점 → 원인 분석 → 개선 제안 → 섀도 검증 → 반영(또는 폐기) → 다시 예측의 순환을 돈다. "스스로 진화"하되, 사람이 통제할 수 있는 범위와 속도 안에서만 바뀌게 하는 것이 설계 목표다.

```text
 [일일 예측] → [채점: 결과 확정 시] → [오차 원인 분류]
      ↑                                     ↓
 [반영 / 롤백] ← [평가 게이트] ← [섀도 실행] ← [ChangeProposal 생성 (L1~L5)]
```

| 층 | 개선 대상 | 입력 신호 | 반영 방식 |
| --- | --- | --- | --- |
| L1 파라미터 | 에이전트 가중치, Platt 보정, 집계 계수 | 월별 Brier·Calibration | 게이트 통과 시 자동, 월 1회 |
| L2 프롬프트 | 에이전트·리포트 프롬프트 | 오답 사례의 판단 오류 패턴 | 섀도 2주 → 승인 |
| L3 데이터 | 소스 가중치, 신규 지표, 유료 데이터 도입 | 소스별 신선도·오류율·제거 시 Brier 변화(ablation), Deep Research·그라운딩이 자주 언급한 미수집 지표 | 카탈로그 변경 제안 → 백테스트 → 승인 |
| L4 지식표 | 직업군 민감도, 자산 범위, 행동 패턴 임계값, 정책 평가 규칙 | 실현값(업종 고용·연체율, 자산 커버리지, 행동 지표 이후 경로) | 분기 재추정 → 승인 |
| L5 사용자 경험 | 질의응답 예시, 화면 문구, 자주 묻는 질문 | CBT 질의 로그(비식별), 피드백, 답변 거절률 | 이슈화 → 승인 |

- **안전장치**: 섀도 실행(champion–challenger), 평가 기간과 개선 기간 분리(홀드아웃), 변경 상한(층별 주 1건), 성능 하락 시 자동 롤백, 모든 단계 감사 로그, "모델 변경 이력" 공개.
- **실행 주체**: 오차 분석·제안 초안은 로컬 LLM(없으면 클라우드 경량 모델), 판정은 코드(게이트), 최종 승인은 운영자. 구성 E(LLM 없음)에서는 L1만 동작한다.
- **저장**: `ChangeProposal { id, layer, target, evidence, expected_effect, shadow_metrics, decision, version, rolled_back }`.

## 다국가·다국어·관심 자산·테마 설계

### 국가 프로필 (Country Profile)

```text
CountryProfile {
  code, currency, central_bank, policy_rate_series,
  indicator_map: { cpi, core_cpi, gdp, unemployment, retail, credit, house_price, fx, policy_text_source },
  sources: [ { indicator, provider, api, terms_ok } ],
  reference_inputs: 대외 에이전트 입력으로 쓸 기준 국가 시리즈 (기본 US)
  coverage: full | standard | basic
}
```

- 파이프라인은 국가를 인자로 받는다: `run_daily(country, reference)`. 지표 카탈로그·에이전트 프롬프트·시나리오 정의는 국가 프로필의 매핑을 통해 같은 코드로 돈다. 국가별 차이(예: 터키의 고물가, 중국의 디플레이션)는 Z-score의 기준 분포를 국가별 과거 데이터로 잡아 자동 반영한다.
- **기준 국가**: 대외·지정학 에이전트의 입력(기준 국가 정책금리·물가·통화지수)과 금리차·통화 교차 변화율 계산에 쓴다. `crossFx = (1 + s_usd)/(1 + r_usd) − 1`(`lib/country.ts`).
- **커버리지 등급**: `full`(한국: 전 탭), `standard`(미·일·유로존·중국: 각국 중앙은행·통계 API), `basic`(신흥국: IMF·OECD·World Bank 공통 지표 + 중앙은행 발표문). 등급에 따라 탭 일부를 "기본 진단"으로 표시한다.
- **데이터 소스**: 국가별 중앙은행 API(BOJ, ECB Data Portal, PBoC 공시, CBRT EVDS, BCB SGS 등)와 공통 소스(IMF·OECD·World Bank·BIS)를 `Macro_Intelligence_데이터소스_목록.txt`에 국가 단위로 추가한다.
- **비용**: 국가 수에 비례해 LLM 호출이 늘어난다. 국가별 일일 배치는 한국만 매일, 나머지는 주요 발표일·주 1회로 시작하고 RSI L3 기여도·사용량으로 주기를 조정한다.

### 다국어 (i18n)

- **UI 문구**: 키-값 사전(`src/data/i18n.ts`), 모든 언어에 모든 키가 있는지 테스트. 정식 버전은 사전을 JSON 리소스로 빼고 번역 관리 도구로 옮긴다.
- **분석 본문**: Report Generator가 원문(한국어 또는 영어)을 만든 뒤, 언어별 생성 단계에서 같은 근거 JSON으로 다시 쓰게 한다(직역보다 수치 보존이 쉽다). Output Validator가 원문과 번역본의 숫자 집합이 같은지 검사한다. 금융 용어집(기준금리, DSR 등)을 프롬프트에 넣어 용어를 고정한다.
- **형식**: `Intl.NumberFormat`·`DateTimeFormat`·`DisplayNames`. 국가 이름은 `Intl.DisplayNames`로 표시한다.
- **비용 절감**: 번역본은 run_id·언어 단위로 캐시하고, 요청된 언어만 생성한다(지연 생성).

### 관심 자산 (Watchlist)

- 검색: 시세 API 티커 검색(KRX·미국 주식·코인 거래소·원자재 심볼) → 정규화된 `instrument_id`.
- 범위 계산: 최근 2~3년 일간 수익률로 기준 자산(코스피·나스닥·BTC·금 등) 대비 β와 잔차 변동성을 회귀로 구하고, `range_s = β·range_base,s ± k·σ_resid` (`lib/markets.ts`의 `deriveRange`와 같은 형식). 데모는 고정 β·변동 폭 카탈로그로 시연한다.
- 한계: β 모델은 방향이 기준 자산과 같다고 가정한다. 은행주처럼 금리 인상에 유리한 자산은 업종 기준 자산(은행 업종 지수)을 기준으로 잡아야 하므로, 업종 지수를 기준 자산 후보에 넣는다.
- 저장: 비로그인 브라우저 저장, 로그인 시 계정별 서버 저장(요구사항 26.5, 35). 상한 6개(데모), 정식은 계정 등급별 상한(유료 결제는 범위 밖이므로 무료 등급 기준으로 정함).

### 테마

- CSS 변수로 색을 정의하고 `:root[data-theme='light']`에서 덮어쓴다. 하드코딩 색(배지·배너·코드 블록)도 라이트 값을 따로 둔다. 저장값이 없으면 `prefers-color-scheme`을 따른다.

## 국가별 데이터셋 조립 (데모 구현과 정식 구조의 대응)

데모는 `src/data/dataset.ts`의 `buildDataset(country, reference)`가 국가 조합마다 모든 탭의 데이터를 한 번에 만들고(캐시), 화면은 `useData()`로만 읽는다. 정식 서비스도 같은 경계를 쓴다.

| 부분 | 무엇에 달렸나 | 데모 출처 | 정식 출처 |
| --- | --- | --- | --- |
| 국내 금리·시나리오·국내 에이전트 5개·원인·비판·해법·정책 점검·가계·대표 지수·대출 기본값 | 진단 국가 | `countries.ts` 수치 + `countryPacks.ts` 서술 (한국은 원본 mock) | 국가별 일일 배치 결과 |
| 대외 금리·대외 에이전트·대외 스트레스·대외 원인·기준국 수장 연설·기준국 정책 점검 | 글로벌 기준 | `countryPacks.ts`의 `reference` | 기준 국가 배치 결과 재사용 |
| 환율·금리차·통화 교차 변화율 | 두 나라 조합 | `lib/country.ts`, `fxTarget()` | 같은 계산 코드 |

- 3M 확률은 시나리오 확률과 같게 두고(인상 = Hawkish(통화위기형 국가는 + Crisis), 인하 = Dovish + Crisis), 1M·6M·12M은 계수로 만든다(`horizonsFrom`). 시나리오 금리 경로는 국가별 1회 변경 폭으로 만든다(`ratePath`). 정식 서비스는 Forecast Engine이 기간별 확률을 직접 계산한다.
- 직업군·가계 행동 문장은 데모에서 한국 원문 템플릿에 해당 국가 확률을 넣는다(`localizeProbText`). 정식 서비스는 국가별로 생성하고 지식표(L4)를 국가별로 둔다.

## 참고 자료 검토 반영 (AWS 강의 노트·미션, 제임스 가이드, SecureFin 문서)

사용자 보유 자료에서 이 프로젝트를 더 안정적으로 만드는 항목을 골라 설계에 넣는다. 자료는 비공식 노트이므로 모델명·가격·API 형태는 착수 시 공식 문서로 다시 확인한다.

- **평가 게이트는 결정론적 AND 조건**(M-08): RSI 반영 조건 = Brier 비악화 AND 근거 위반 0건 AND 회귀 테스트 전수 통과 AND 이전 대비 하락 ≤ 허용치. 결과는 종료 코드와 `gate_history.json`에 남긴다.
- **평균이 아니라 케이스별 판정, 포인터 방식 롤백**(M-10): 섀도 판정을 국가·대상·기간별로 따로 한다. 운영 버전은 포인터로 가리키고 실패 시 포인터만 되돌린다. 일부러 나쁘게 만든 프롬프트가 게이트에서 막히는지 테스트한다.
- **오케스트레이션은 Strands Graph**(노트 9-4~9-6): 6개 전문가 노드(병렬) → callable 확률 계산 노드(결정론, 토큰 0) → 해석 노드. Agents-as-Tools는 전문가가 많으면 도구 선택 정확도가 떨어지고, Swarm은 컨텍스트가 쌓여 이 구조에 맞지 않는다. Step Functions가 단계를 관리하고 Graph는 한 단계 안에서 돈다(Lambda 15분 제한).
- **에이전트 출력 계약은 structured output**(노트 7-2): Pydantic 모델로 `AgentSignal`을 받아 Output Validator 입력 스키마로 쓴다.
- **에이전트 결측 시 축소 실행**(노트 9-9, 12-7): 노드 하나가 실패해도 남은 에이전트로 시나리오를 내고 신뢰도를 낮춰 표시한다. 장애 주입(Chaos) 테스트를 둔다.
- **공통 게이트가 고정된 파이프라인**(SecureFin `graph_pipeline.md`): 입력 검사 → PII 마스킹 → 노드 실행 → 근거 검사 순서를 강제하고, runner 주입으로 LLM 없이 테스트한다.
- **신선도·교차검증 재사용**(SecureFin `ACCURACY_VERIFICATION.md`): `data_date`와 `retrieved_at` 분리, 주기별 TTL(일간 1일, 월간 31일), 출처 등급, 허용오차 1% 교차검증(AGREE/MIXED/CONFLICT). 이 신뢰도는 통계 확률이 아니므로 시나리오 확률과 섞지 않는다.
- **근거 검증과 한국형 PII**(노트 15-4, M-12): Contextual Grounding 임계값은 금융 0.8 이상, 근거 소스를 반드시 넘긴다(안 넘기면 조용히 통과). 주민등록번호·사업자번호는 빌트인 유형에 없어 정규식을 직접 둔다. ApplyGuardrail로 Vertex·로컬 LLM 출력도 검사할 수 있는지 착수 시 확인한다.
- **비용 상한**(노트 2-12·7-1·9-6, 제임스 29): 에이전트 `limits`(턴·토큰), Graph 타임아웃·`max_node_executions`, 예산 80% 알림·100% 자동 중지, Inference Profile 태그로 단계별 비용 분리, 비용 조회 실패 시 추정치와 출처 표시.
- **프롬프트 캐싱은 TTL 안에서만 이득**(노트 7-14): 6개 에이전트의 공통 프롬프트 부분을 TTL(5분~1시간) 안에 연속 호출하도록 배치를 짠다.
- **일일 배치 세부**(노트 23-4, 22-3): EventBridge Scheduler 타임존을 `Asia/Seoul`로 명시, 실패분 DLQ, 이벤트 id로 중복 제거, DynamoDB `attribute_not_exists` 조건부 쓰기(vintage 덮어쓰기 방지), PITR.
- **MCP 서버 원칙**(노트 6-2, 8-2): 읽기·쓰기 분리, 에러는 문자열 반환, 멱등, 반환값 최소화, 서버당 필요한 도구만 노출. 전송은 streamable HTTP(SSE는 사용하지 않음).
- **평가 데이터셋**(노트 12-3·12-5): Judge는 피평가 모델과 다른 모델(Bedrock ↔ Vertex 교차), 정상 70%·엣지 20%·적대 10%, git 버전 관리, 같은 케이스 5회 중 4회 통과.
- **RSI 범위 한정**(노트 10-1, 제임스 10): 프로덕션은 Self-Correcting까지만. RSI가 바꿀 수 있는 것은 프롬프트·파라미터·지식표 버전이며 계산 코드는 바꾸지 않는다. "LLM 모듈은 계산 모듈을 import·수정하지 않는다"를 정적 검사로 강제한다(자료에 없는 추가 제안).
- **피할 구성**(자료의 비용 수치): SageMaker 상주 GPU(월 약 $1,000), OpenSearch Serverless(최소 월 약 $175), EKS·대규모 에이전트 플랫폼, Bedrock Provisioned Throughput은 150만원 예산과 1인 12주에 맞지 않는다. Bedrock Batch는 Job당 최소 100건이라 일일 소량에는 효과가 작다. AgentCore는 프리 티어가 없어 선택 사항으로 둔다. Bedrock Agents(구) 대신 Strands를 쓴다.
- **에이전트 분리 근거 명시**(제임스 21): 6개 에이전트를 지표 영역으로 나눈 이유(데이터 소스·판단 규칙·교차검증 단위가 다름)를 설계에 적어 두고, 과업 단위 분리와 비교한 결과를 멘토링에서 확인한다.

## 전세계 전망 리포트와 PDF (Global Report)

- **계산**(`lib/global.ts`, `data/global.ts`): 국가별 3M 확률로 기조 판정(인하 − 인상 ≥ +10%p 완화, ≤ −10%p 긴축), GDP 비중 가중 스트레스(`expectedValue` 재사용), 정책 기조 지수 `Σw·(인하−인상)/100 ÷ Σw`. 요약 문장은 계산 결과를 템플릿에 넣어 만든다. 정식 서비스는 이 결과를 근거 JSON으로 LLM이 서술하고 Output Validator가 수치를 대조한다.
- **입력**: 국가별 일일 배치 결과(국가 수에 비례, 조합 수와 무관). 글로벌 기준만 바뀌면 대외 부분만 다시 조립한다.
- **PDF (데모)**: 새 라이브러리 없이 브라우저 인쇄(`window.print()`) + `@media print`·`@page A4` CSS. 메뉴·설정을 숨기고 흰 바탕으로 리포트만 출력한다. 사용자가 인쇄 창에서 "PDF로 저장"을 골라야 한다. 클라이언트 PDF 라이브러리(jsPDF 등)는 한글 폰트를 수 MB 내장해야 해서 쓰지 않았다.
- **PDF (정식)**: 일일 배치 마지막 단계에서 헤드리스 Chromium(Playwright)으로 같은 리포트 화면을 A4 PDF로 렌더링하고 `s3://.../reports/{run_id}/{country}-{reference}-{lang}.pdf`에 저장한다. 사용자에게는 서명된 URL(짧은 만료)로 제공한다. 국가×기준×언어 조합은 요청 시 생성 후 캐시한다.
- 데모 구현: `src/components/Global.tsx` (문서: `docs/macro-intelligence-demo/global.md`).

## 데이터·AI 품질 관리 체계 (감리 관점 반영, 요구사항 31)

멘토 논문의 6단계 × 3관점(절차·산출물·성과) 틀을 이 서비스에 맞게 옮긴다. 논문은 지도학습용 데이터 구축을 기준으로 해서, 이 서비스처럼 모델을 학습시키지 않고 외부 데이터와 프롬프트로 판단하는 LLM 에이전트 서비스의 항목은 직접 보완한다.

| 논문 단계 | 이 서비스에서 해당하는 것 | 주요 산출물 | 자동 검사·기록 |
| --- | --- | --- | --- |
| 1. 구축계획 | MVP 범위, 품질 목표, 역할 | 품질관리계획서, 데이터 명세서(지표 카탈로그 YAML), 이 스펙 문서 | 카탈로그 스키마 검증 테스트 |
| 2. 획득·수집 | Data·News·Market Engine, Research Ingest | 데이터 이용조건 표, 수집 로그, 원천별 품질 리포트 | 신선도 TTL, 결측률, 출처 등급, 뉴스 매체 분포(쏠림 지수), 수집 기준 변경 이력 |
| 3. 정제 | 단위·주기 정규화, 중복 제거, vintage 저장, PII 마스킹 | 정제 규칙 문서, 비식별화 기준 | 교차검증(AGREE/MIXED/CONFLICT), 이상치 규칙, 실패 시 보완조치 로그 |
| 4. 가공 (적응학습 → LLM 입력 구성) | 프롬프트, few-shot, 지식표(직업군·자산·행동 패턴), 평가 데이터셋 | 프롬프트·지식표 버전 목록, 평가 데이터셋(정상 70·엣지 20·적대 10) | structured output 스키마 검증(구문), grounding 점수·근거 대조(의미) |
| 5. 학습 (→ 모델 선정·평가) | Bedrock·Vertex·로컬 모델, 확률 보정, RSI 게이트 | 모델 선정 근거·라이선스 검토표, 백테스트 리포트, `gate_history.json` | Brier·Calibration, 섀도 실행, 독립 Judge(다른 모델), 미달 시 보완조치 |
| 6. 운영·활용 | 일일 배치, 장애 대응, CBT 피드백 | 운영 로그, 하자·유지보수 이력, 피드백 반영표 | 배치 성공률, `stale` 발생, 사용자 의견 → 이슈 연결 |

LLM 서비스 고유 보완 항목(논문에 없는 부분, 멘토와 논의할 주제): 외부 리서치·그라운딩 근거의 출처 품질, 프롬프트 인젝션 방어 테스트, 환각·근거 위반률, 레드팀 결과, 출력 모니터링(일일 근거 위반 건수), 생성물 표시 의무.

- **품질 지표 대시보드**: 위 자동 검사 결과를 운영 대시보드(아키텍처 탭 → 정식 서비스에서는 운영 화면)에 일 단위로 보여준다. 데모의 "데이터 수집 현황" 표를 이 지표로 확장한다.
- **감리 점검기준 코드 연결**: 자체점검표의 각 항목에 논문 표 1의 코드(1-1 계획 적정성 ~ 3-2 충족성)를 붙여, 제3자가 같은 언어로 점검할 수 있게 한다. 초안: `mentor/MacroIntelligence_감리_자체점검표.md`.
- **변경관리 일원화**: RSI `ChangeProposal`, 지표 카탈로그 변경, 수집·정제 기준 변경을 하나의 변경 기록 형식(사유·승인자·영향 범위·버전)으로 남긴다. 감리에서 가장 먼저 보는 "기준의 현행화 여부"(논문 표 3~5의 1-x 항목)에 바로 답할 수 있다.

## Testing Strategy

1. **Unit**: 연산 함수(YoY/MoM/Z-score/Surprise), 압력 지수, 확률 모델, 시뮬레이터, Brier Score. 백엔드는 pytest, 프론트는 Vitest.
2. **Contract**: `AgentSignal`, `Forecast` JSON Schema 검증, REST 응답 스키마 테스트.
3. **Integration**: 기존 MCP 서버 Mock 모드로 일일 배치 전체 실행.
4. **Evaluation gate**: 백테스트 지표가 기준선 대비 악화되면 배포를 막는다(`gate_eval.py` 확장).
5. **E2E**: 대시보드 핵심 흐름(Playwright).
6. **Security**: 인젝션 문구가 들어간 뉴스 샘플, PII 입력, 종목 추천 요청 거절 테스트.

## Deployment

- 로컬: 기존 Docker Compose.
- AWS: Lambda + EventBridge(수집), Lambda 또는 ECS Fargate(오케스트레이터), DynamoDB, S3, 검색 색인, API Gateway, CloudWatch.
- 프론트엔드: 공개 데모는 Vercel 정적 배포. 정식 버전도 Vercel 또는 S3 + CloudFront를 쓰고 API는 AWS에 둔다.

## BYOK(Bring Your Own Key) 기반 시나리오 시뮬레이션 설계

### 1. 보안 및 키 관리 원칙
- **클라이언트 사이드 격리 (Local Storage Only)**: 사용자가 입력한 API 키(AITESTBED, OpenAI, Anthropic 등)는 서버나 백엔드 DB로 절대 전송/저장되지 않으며, 오직 브라우저 로컬 스토리지에 암호화/마스킹 상태로 보관된다.
- **안전한 통신**: API 호출은 사용자의 브라우저에서 직접 게이트웨이 엔드포인트(https://gateway.aitestbed.kr/v1 등)로 안전하게 호출되거나, 키가 없는 경우 내장된 결정론적 시뮬레이션 알고리즘으로 안전하게 폴백한다.

### 2. 실시간 시나리오 시뮬레이션 파이프라인 흐름
1. **트리거**: 사용자가 시나리오 탭에서 [▶ 실시간 시나리오 시뮬레이션 시작] 버튼 클릭.
2. **지표 수집 및 특성 추출**: 6대 에이전트(물가, 성장, 고용, 금융환경, 대외, 중앙은행)의 최신 24개 지표 및 정책결정자 반응함수 피처 집계.
3. **확률 연산 및 보정**:
   - 정규화 로지스틱 회귀 (k \mid x) = 	ext{softmax}((Wx+b)/T)$ 적용
   - Temperature Scaling (=1.45$)을 통한 극단 확률 보정
   - Crisis 국면 확률의 직교 분리 연산
4. **결과 반영**: UI 상에서 Base, Hawkish, Dovish, Crisis 확률 및 전파 경로가 실시간 시각화 애니메이션과 함께 즉각 갱신.

## 공개 데모 UI와 실제 구현의 대응

| 데모 화면 | 데모 데이터 | 실제 구현 시 출처 |
| --- | --- | --- |
| 대시보드 (게이지, 1M~12M, 조기경보) | `src/data/mock.ts` | `/v1/forecasts/latest`, `/v1/alerts` |
| 근거 탐색 (6개 에이전트, 교차검증) | mock + 압력 지수 실시간 계산 | `/v1/agents/latest`, `/v1/cross-checks/latest` |
| 시나리오·전망 (경로, 전파 경로, 자산 영향) | mock + BYOK API 실시간 시뮬레이션 | Scenario Engine 출력 (실시간 추론 API) |
| 자산시장 영향 (주식·코인·원자재, 업종, 연결 고리) | `src/data/markets.ts` + 브라우저 계산 (`src/lib/markets.ts`) | `/v1/markets/latest` (Market Impact 출력) |
| 전세계 전망·리포트 (국가별 표, GDP 가중 지표, PDF) | `src/data/global.ts` + 브라우저 인쇄 | `/v1/global/latest`, `/v1/reports/{run_id}.pdf` |
| 정책 진단·제언 (스트레스 점수, 원인, 가상 연설, 해법) | `src/data/policy.ts` + 브라우저 계산 (`src/lib/policy.ts`) | `/v1/advisory/latest` (Policy Advisor 출력) |
| 직업군별 영향 (현재·시나리오별 유불리, 대응) | `src/data/policy.ts` + 브라우저 계산 | `/v1/occupations/latest` (Occupation Impact 출력) |
| 가계·개인 행동 진단 (행동 패턴, 스트레스 테스트) | `src/data/household.ts` + 브라우저 계산 | `/v1/household/latest` + 같은 계산 로직 |
| 대출·자산 시뮬레이션 | 브라우저 계산 (`src/lib/finance.ts`) | 같은 계산 로직 + 최신 시나리오 확률 |
| AI 질의응답 | 예시 질문 매칭 | `/v1/ask` |
| 신뢰도 검증 (Brier, Calibration) | 예시 수치 + 브라우저 계산 | `/v1/backtest/summary` |
| 아키텍처 | 정적 설명 | 운영 대시보드 지표 |
