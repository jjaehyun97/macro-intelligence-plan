# macro 패키지 문서

`macro/`는 Macro Intelligence 백엔드 패키지다(별도 코드 저장소). 이 문서는 스냅샷 1호를 만든 초기 경로를 설명하고, 이후 추가된 부분은 아래 문서로 나눴다.

| 문서 | 다루는 것 |
| --- | --- |
| [data.md](data.md) | 데이터 소스 점검, 지표 카탈로그, 수집기, 지표별 확보 결과 |
| [pipeline.md](pipeline.md) | 금통위 일정·의결문, 결정론 연산, 피처, 규칙 기반 신호 |
| [model-backtest.md](model-backtest.md) | 확률 모형 적합, 백테스트 방법 |
| [backtest-report.md](backtest-report.md) | 백테스트 결과(자동 생성) |
| [serving.md](serving.md) | 6대 에이전트 v2, 일일 파이프라인, REST API, 색인, 웹용 스냅샷 |
| [ops.md](ops.md) | 스케줄, 7대 지원 도구, 배포, 필요한 키 |
| [guard.md](guard.md) | 입력·로그 보호(마스킹), 질의응답 일일 상한·서킷 브레이커, 웹 검색 보조, 답변 신고 |
| [quality-plan.md](quality-plan.md) | 품질관리계획서 v1: 품질 목표·지표, 역할, 점검 주기, 데이터 명세서, 변경 관리 |

아래는 tasks 0.1 "금통위 T-1 전향적 예측 스냅샷 동결"에 쓴 초기 경로다.

## 왜 필요한가

LLM은 과거 금리 결정을 이미 학습했기 때문에 백테스트 성적만으로는 신뢰를 주기 어렵다. 결정 **전에** 만든 예측을 시각·입력 해시와 함께 고쳐 쓸 수 없게 남겨야 전향적 성적(Live Track Record)이 된다(요구사항 8.3, 13.3, 13.4). 금통위는 12월에 열리지 않으므로 2026-11-26 회의가 마감(12/12) 전 마지막 기회다.

## 실행

```bash
python -m macro.live_snapshot --meeting-date 2026-11-26 --dry-run   # 저장하지 않고 결과만 확인
python -m macro.live_snapshot --meeting-date 2026-11-26             # 동결 저장
python -m macro.live_snapshot --meeting-date 2026-11-26 --no-llm    # LLM 없이 결정론 경로만
```

- `ECOS_API_KEY`가 환경변수에 없으면 ECOS 공개 샘플 키(요청당 10행)로 조회한다. 그래서 조회 구간을 10행 이하로 잘라 여러 번 부른다.
- FRED는 키가 필요 없는 공개 CSV(`fredgraph.csv`)를 쓴다.
- LLM은 `macro/llm.py`의 `AITestbedProvider`(`.env`의 `AITESTBED_API_KEY`)를 쓴다. 키가 없거나 호출이 실패하면 해당 에이전트를 결측 처리하고 끝까지 진행한다.

## 처리 흐름

```text
ingest.py (ECOS·FRED 원자료) → live_snapshot.py (지표 가공)
  → agents.py (6대 에이전트: 방향·강도) → forecast.py (압력 지수 → 3구간 확률, Crisis)
  → freeze.py (해시·append-only 저장)
```

## 모듈

### `macro/ingest.py` — 원자료 수집

- 하는 일: ECOS `StatisticSearch`와 FRED 공개 CSV를 조회해 `{time, value, ...}` 행 목록으로 돌려준다. 실패하면 지수 백오프로 3회까지 재시도한다.
- 출력: 행 목록. 저장용 `source_url`에는 API 키 자리를 `{KEY}`로 바꿔 키가 기록에 남지 않게 한다.

### `macro/agents.py` — 6대 에이전트와 출력 검증

- 하는 일: 에이전트별 지표를 프롬프트로 넘기고, 돌아온 JSON을 검증한다.
- 검증 규칙: `direction`·`trend` 허용값, `strength` 0~1, `key_drivers`의 `feature_id`가 입력에 있는지, `rationale` 속 모든 숫자가 입력 지표 값(반올림 포함)과 일치하는지.
- 실패 처리: 검증 실패는 2회까지 재요청, 그래도 실패하거나 공급자 장애면 `abstain: true`(결측).
- 출력: `AgentSignal` (`agent, direction, strength, trend, key_drivers, rationale, abstain, warnings, prompt_version`). LLM은 확률을 내지 않는다.

### `macro/forecast.py` — 결정론 확률 산출

- `pressure_index(signals)`: `direction × strength`를 가중 평균한 정책 압력 지수 P(−1 완화 ~ +1 긴축)와 신호 품질(유효 가중치 비율)을 낸다. 결측 에이전트는 가중치에서 뺀다.
- `ordinal_probs(P)`: 순서형 로짓 `P(Y≤k) = σ((θ_k − β·P)/T)`로 인하·동결·인상 확률(합 1)을 낸다.
- `crisis_prob(conditions)`: Crisis 조건 충족 개수로 별도 축 확률을 낸다.
- `project_scenarios(probs, crisis)`: 4시나리오 호환 뷰 `P3(k)·(1−P_crisis)`를 만든다.
- **한계**: 계수(`θ_cut=-2, θ_hold=2, β=4, T=1`)는 적합값이 아니라 사전값이다. P=0이면 [12%, 76%, 12%]가 나온다. 그래서 `model_version`을 `prior_ord_logit@v0-uncalibrated`로 기록한다. 백테스트(tasks 7) 뒤 LOO 적합값으로 바꾼다.

### `macro/freeze.py` — 동결 저장

- `seal(record)`: 정규화 JSON(키 정렬)의 SHA-256을 `payload_hash`로 붙인다. `verify()`로 변조 여부를 확인한다.
- `SnapshotStore`: SQLite `forecast_snapshots` 테이블. UPDATE·DELETE는 트리거가 막고, 같은 `forecast_id`는 다시 넣을 수 없다.
- `write_once(path, sealed)`: 사람이 읽는 JSON 파일을 한 번만 쓴다(이미 있으면 실패).
- **한계**: 트리거는 DB 파일 권한이 있으면 지울 수 있다. 사후 수정 불가의 증빙은 스냅샷 JSON을 원격 Git에 push해 서버 시각을 남기는 것으로 보완한다.

### `macro/live_snapshot.py` — 실행 스크립트

- 하는 일: 수집 → 지표 가공(YoY·MoM·1개월 변화·스프레드·VIX Z-score) → 에이전트 → 확률 → 동결.
- 안전장치: 회의일 당일 이후에는 실행을 거부한다(사후 기록 방지). `--dry-run`은 저장하지 않는다.

### `macro/integrations.py` — 7대 aitestbed 도구 비차단 어댑터 (요구사항 36.8)

- 왜 필요한가: Airbyte·Elasticsearch·n8n·Sim AI·Superset·Appsmith·Grafana는 외부 도구라 점검·토큰 만료가 생긴다. 이들이 죽어도 예측 계산과 웹 응답은 멈추면 안 된다.
- `call(tool, fn, fallback=None)`: 도구 호출이 예외를 내거나 실패 상태(`status`가 `"ok"`·`"healthy"`가 아니거나 `success: False`)를 돌려주면 `fallback`을 실행한다. 어떤 경우에도 예외를 올리지 않는다.
- `health()`: 루트의 `*_client.py` 7종의 `check_health()`를 차례로 부른다. 하나가 실패해도 나머지를 계속 점검한다.
- 출력: `ToolResult(tool, ok, value, error, used_fallback)`, `health()`는 `{도구: {ok, status, error}}`.
- 오류에는 예외 유형만 남긴다(메시지에 URL·토큰이 섞일 수 있어서).
- 사용 예: `call("airbyte", lambda: client.trigger_sync(cid), fallback=lambda: ingest.ecos_rows(...))`.

### `macro/store.py` — Observation 저장소 (vintage, as-of)

- 왜 필요한가: 경제지표는 나중에 수정된다. 백테스트가 수정치를 쓰면 당시에 없던 정보를 쓴 셈이 된다(look-ahead bias).
- `add(obs)`: 같은 `(indicator, period)`에 다른 값이 오면 덮어쓰지 않고 새 vintage로 추가한다. 값이 같으면 건너뛴다(`False`). 기존 vintage 이전·같은 날짜에 다른 값은 거부한다.
- `get_as_of(indicator, T)`: period별로 `vintage ≤ T` 중 최신 값만 돌려준다.
- `vintages(indicator, period)`: 한 period의 수정 이력.
- 저장: SQLite `observations` 테이블(UPDATE·DELETE 트리거 차단). `vintage`와 `T`는 `YYYY-MM-DD`만 받는다.

## 7대 도구 연결 진단 결과 (2026-11-25, `scripts/verify_all_tools.py`)

| 도구 | 상태 | 계획(요구사항 36)과의 차이 |
| --- | --- | --- |
| n8n | 연결·인증 정상 | 클라이언트에 조회 기능만 있다. 워크플로우 등록·Webhook 호출은 n8n 화면에서 만들거나 코드를 추가해야 한다 |
| Elasticsearch | 로컬 `:9200` 정상 | 클라이언트에 색인(쓰기) 기능이 없다. 감사 로그 Dual-Write에는 색인 메서드 추가가 필요하다. `elk.aitestbed.kr`는 TLS 인증서 검증이 꺼져 있다 |
| Sim AI | 연결 정상 | `execute_workflow`가 있어 A/B 실험에 바로 쓸 수 있다 |
| Superset | 로그인 정상 | 조회 기능만 있다. 원격 Superset은 NCP의 SQLite 파일을 읽을 수 없어, 접근 가능한 데이터 소스가 따로 필요하다 |
| Grafana | 연결 정상 | 조회 기능만 있다. Superset과 같은 데이터 소스 문제가 있다 |
| Appsmith | 가동 정상 | 조회 기능만 있다. 백오피스 화면은 Appsmith에서 직접 만들어야 하고, 권한 검사는 NCP API가 요청마다 해야 한다 |
| Airbyte | **미가동**(로컬 `:8000` 연결 실패, 토큰 만료) | 진단 스크립트는 "정상"으로 표시하지만 실제로는 쓸 수 없다. 수집은 Python 직접 수집(`ingest.py`)이 담당한다 |

## 산출물

| 위치 | 내용 |
| --- | --- |
| `docs/live-track-record/snap_BOK_<회의일>.json` | 동결 스냅샷(Git 추적 대상). 확률, 에이전트 신호, 입력 지표·원자료, `inputs_hash`, `payload_hash`, 코드 해시 |
| `data/macro.sqlite3` | append-only 예측 이력(로컬) |

스냅샷 주요 필드: `probs`(cut/hold/hike), `crisis_prob`, `scenarios`, `pressure_index`, `signal_quality`, `model_version`, `model_params`, `agent_signals`, `warnings`, `inputs`.

## 알려진 한계 (v0)

- 중앙은행 에이전트는 의결문 텍스트 없이 금리 이력·스프레드만 본다(의결문 수집은 tasks 5.1~5.2).
- Crisis 조건 3개 중 단기 스프레드 Z-score는 이력 부족으로 판정 불가(`null`)다.
- 샘플 키로는 ECOS 일별 지표의 1년 Z-score를 계산하지 않는다.

## 테스트

```bash
python -m pytest macro/tests -q      # 전체
```
