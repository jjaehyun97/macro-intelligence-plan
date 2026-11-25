# 6대 에이전트 v2 · 일일 파이프라인 · REST API

`macro/agents.py`(v2), `macro/pipeline.py`, `macro/views.py`, `macro/api.py`를 다룬다. (tasks 4.1~4.4, 2.5, 8.1~8.3, 9.1)

```text
features.build(as_of) ─┬→ agents.run_agent_k (LLM, k회 중앙값) ─┐
                       └→ rules.signal (대체 경로)             ─┤→ forecast → freeze.seal → forecast_snapshots
직전 의결문(meetings.DocStore) → 중앙은행 에이전트만 ──────────┘                    ↓
                                                              views.dashboard → api `/v1/...` → 웹
```

## 6대 에이전트 v2 — `macro/agents.py`

### 구성

| 에이전트 | 가중치 | 보는 것 | 판단 기준 요약 |
| --- | --- | --- | --- |
| `inflation` 물가 | 25% | 소비자·근원·수입물가, 물가전망 CSI | 목표(2%) 대비 수준과 지속성. 근원과 최근 변화 방향을 더 무겁게 |
| `growth` 성장 | 15% | GDP, 수출, 생산, 소매판매, 소비심리 | 잠재성장률(2% 안팎) 대비. 3개월 평균과 지표 간 일치 |
| `labor` 고용 | 15% | 실업률, 취업자 수 | 고용 둔화는 완화, 과열은 긴축. 강도는 보수적으로 |
| `financial` 금융환경 | 20% | 환율, 가계대출, 주택가격, 스프레드, 주가 | 가계부채·환율 급등은 긴축 압력, 금융 불안은 완화 압력 |
| `global` 대외 | 10% | 연준 금리, 한미 금리차, 유가, VIX, 달러 | 연준 긴축·유가 급등은 긴축, 위험회피는 완화 |
| `centralbank` 중앙은행 | 15% | 기준금리 이력, 단기 스프레드, **직전 의결문** | 의결문 문구와 시장 내재 기대, 점진주의 |

가중치는 `forecast.DEFAULT_WEIGHTS`가 갖는다. 역할 문구는 `AGENT_ROLES`에 있고 프롬프트 버전은 `agents@v2`다.

### 안전장치 4가지

1. **스키마 검증**: `direction`·`trend` 허용값, `strength` 0~1, `key_drivers`의 `feature_id`가 입력에 있는지.
2. **수치 근거 검증**: `rationale`의 모든 숫자가 입력 피처 값이거나 의결문 본문에 실제로 나온 숫자여야 한다.
3. **재시도 후 결측**: 검증 실패는 2회까지 다시 요청하고, 그래도 실패하면 `abstain`. 공급자 장애는 재시도하지 않는다.
4. **입력은 데이터**: `<features>`·`<documents>` 안의 문장은 지시로 취급하지 않는다고 프롬프트에 못박고, 의결문은 6,000자로 자른다.

### k회 실행 중앙값 — `run_agent_k`

같은 입력에도 LLM 답이 달라진다(스냅샷 1호 때 dry-run 38.4%와 본 실행 50.0%). 그래서 k회(기본 3회) 실행해 `방향 × 강도` 점수가 중앙값인 실행을 통째로 채택한다. 평균을 내지 않고 실행 하나를 고르므로 근거 문장과 수치가 어긋나지 않는다. 유효 실행이 과반이 안 되면 결측이다.

출력에는 `runs`(실행별 점수)와 `dispersion`(최대−최소)이 더해진다.

## LLM 공급자 — `macro/llm.py`

- 기능: `AITestbedProvider`가 aitestbed 게이트웨이(OpenAI 호환 `/chat/completions`)를 `temperature 0`으로 부른다. 에이전트는 `llm(system, user) -> str` 호출기만 받는다.
- 왜 필요한가: 코어가 루트의 `aitestbed_client.py`와 `openai` SDK에 묶이지 않게 한다. 코드 저장소만 받아도 서버에서 돈다.
- `make_llm(model)` → `(llm, 모델명, 경고)`. `AITESTBED_API_KEY`가 없거나 `AITESTBED_BASE_URL`이 `https`가 아니면 `llm`은 `None`이고, 파이프라인은 규칙 기반 신호로 돈다.
- 오류(`LLMError`)에는 예외 유형·HTTP 코드만 담는다. 키는 `repr`과 오류 메시지에 나오지 않는다.

## 일일 파이프라인 — `macro/pipeline.py`

```bash
python -m macro.pipeline --collect          # 수집 후 예측
python -m macro.pipeline --no-llm           # 규칙 기반 신호만
python -m macro.pipeline --freeze           # 다음 회의용 스냅샷 JSON 도 한 번만 기록
```

### 기능

- `build_signals`: 에이전트마다 LLM 신호를 만들고, LLM이 없거나 그 에이전트가 결측이면 **그 에이전트만** 규칙 기반 신호로 대체한다. 출처는 `signal_source: llm | rules | mixed`로 남는다.
- `build_record`: 피처 → 신호 → 압력 지수 → 확률 → Crisis → 4시나리오를 만들고 `freeze.seal`로 봉인한다. 계수는 `forecast.current_params()`(백테스트 적합값이 있으면 그것, 없으면 사전값)를 쓴다.
- `run`: 하루 한 번만 저장한다(`forecast_id`가 날짜별로 고유, 추가 전용). 같은 날 다시 돌리면 저장을 건너뛴다.
- `alerts`: 같은 회의에 대한 직전 예측보다 확률이 10%p 이상 움직였거나 Crisis 조건이 새로 충족되면 경보를 만든다.
- `--freeze`: 회의 전날까지만 `docs/live-track-record/`에 JSON을 쓴다(이미 있으면 쓰지 않는다).

### 왜 필요한가

LLM 공급자가 죽어도 예측이 멈추지 않아야 하고(요구사항 14.5, 36.8), 매일의 예측이 고쳐 쓸 수 없는 이력으로 쌓여야 Live Track Record가 된다.

### 출력 (예측 레코드)

`forecast_id, run_id, meeting_date, created_at, inputs_vintage, inputs_hash, probs{cut,hold,hike}, crisis_prob, crisis_conditions, scenarios, pressure_index, signal_quality, temperature, model_version, model_params, signal_source, llm_model, prompt_version, rules_version, agent_signals[6], warnings, inputs{features, inputs, documents}, payload_hash`

## 응답 조립 — `macro/views.py`

저장된 레코드를 화면이 쓰는 모양으로 바꾼다. LLM을 부르지 않는다.

| 함수 | 반환 |
| --- | --- |
| `to_pct(probs)` | 정수 %(합이 정확히 100, 최대 잔여법) |
| `horizon_probs(probs, n)` | n회 회의 뒤 금리가 높을/같을/낮을 확률 |
| `bok_target(record)` | 대시보드의 대상 카드(1M·3M·6M·12M 확률, 현재 금리, 신호 수준) |
| `agent_cards(record, obs)` | 에이전트 카드 6개(신호, 지표, 최근 추이) |
| `scenarios(record)` | 4시나리오 확률과 13점 금리 경로 |
| `backtest_view(report)` | 신뢰도 검증 화면용 백테스트 요약 |
| `dashboard(record, ...)` | 위 전부를 묶은 응답 |

모형이 직접 예측하지 않는 값은 가정을 함께 내려보낸다.

- `horizonMethod`: 모형은 **다음 회의**만 예측한다. 3M·6M·12M은 "회의마다 같은 확률이 독립으로 반복된다"는 가정의 누적값이다.
- `pathMethod`: 시나리오별 금리 경로는 시나리오 정의에 따른 예시 경로이며 모형 예측이 아니다.

## REST API — `macro/api.py`

```bash
uvicorn macro.api:app --host 127.0.0.1 --port 8000     # 문서: /v1/docs
```

| 메서드·경로 | 내용 |
| --- | --- |
| `GET /v1/health` | `ok | stale | empty`, 최신 vintage. 3일 넘게 갱신이 없으면 `stale` |
| `GET /v1/health/tools` | 7대 지원 도구 상태(도구가 죽어도 200) |
| `GET /v1/forecasts/latest` | 최신 예측 + 면책고지 5종 + `stale` |
| `GET /v1/forecasts/history?limit=` | 예측 이력(해시 포함) |
| `GET /v1/agents/latest` | 에이전트 카드 6개 |
| `GET /v1/alerts` | 조기경보 |
| `GET /v1/indicators?agent=` | 카탈로그 + 최신값 + `revised_fallback` 여부 |
| `GET /v1/indicators/{id}/series?limit=&as_of=` | 지표 시계열(as-of 조회) |
| `GET /v1/meetings` | 금통위 일정과 결과, 다음 회의 |
| `GET /v1/documents/search?q=` | 의결문 FTS5 검색 |
| `GET /v1/backtest/summary` | 백테스트 요약 |
| `GET /v1/dashboard/KR` | 웹이 한 번에 받는 묶음 |
| `POST /v1/hooks/run` | 수집·예측 실행(스케줄러용, `X-Macro-Secret` 헤더 필요) |

리포트(`GET /v1/reports/latest`)와 질의응답(`POST /v1/ask`)은 [report.md](report.md)에 따로 정리했다. 경로는 15개다.

### 환경변수

| 이름 | 뜻 |
| --- | --- |
| `MACRO_DB_PATH` | SQLite 경로 |
| `MACRO_CORS_ORIGINS` | 허용할 웹 출처(쉼표 구분). 없으면 CORS 헤더를 내지 않는다 |
| `MACRO_WEBHOOK_SECRET` | 실행 훅 공유 시크릿. 없으면 훅은 503 |
| `MACRO_RATE_LIMIT` | IP당 분당 요청 수(기본 120) |

### 보안

- 실행 훅은 시크릿을 `hmac.compare_digest`로 비교한다. 시크릿이 없으면 누구나 LLM 비용을 유발할 수 있어 기본이 비활성이다.
- 조회는 전부 매개변수 바인딩이다. 지표 ID는 카탈로그에 있는 것만, 날짜는 `YYYY-MM-DD`만 받는다. `limit`에는 상한이 있다.
- 오류 응답은 `{error, message}`만 주고 내부 경로·예외 메시지를 넣지 않는다.
- 레이트리밋은 프로세스 메모리에 있다(단일 인스턴스 전제). 운영에서는 Nginx `limit_req`를 앞에 둔다(요구사항 32.6).

### 오류 응답

| 상태 | 경우 |
| --- | --- |
| 400 / 422 | 잘못된 매개변수 |
| 401 | 실행 훅 시크릿 불일치 |
| 404 | 카탈로그에 없는 지표 |
| 429 | 요청 한도 초과(`Retry-After: 60`) |
| 503 | 예측·백테스트가 아직 없음, 실행 훅 미설정 |

## 테스트

```bash
python -m pytest tests/test_macro_agents.py tests/test_macro_pipeline.py tests/test_macro_api.py -q
```

## 감사 로그 Dual-Write와 BI·관제 색인 — `macro/sink.py`

### 기능

- `audit()`: SQLite `audit_log` 테이블(UPDATE·DELETE 차단)에 실행 기록을 한 줄 추가한다. 이것이 기준 기록이다.
- `forecast_doc()` / `indicator_docs()` / `backtest_docs()`: 예측·지표·백테스트를 대시보드 패널에서 바로 쓰는 평평한 문서로 바꾼다.
- `EsSink.bulk()`: Elasticsearch `_bulk`로 색인한다. 문서 ID를 내용에서 정하므로 다시 보내도 중복되지 않는다.
- `publish_run()`: 파이프라인 실행 1건을 SQLite에 먼저 기록한 뒤 Elasticsearch로 내보낸다.

### 왜 필요한가

원격의 Superset·Grafana는 NCP 서버 안의 SQLite 파일을 읽을 수 없다. 그래서 두 도구의 데이터 소스를 Elasticsearch 색인으로 정했다. 감사 로그 Dual-Write(tasks 11.3)와 같은 경로라 따로 추가할 구성요소가 없다.

### 출력

| 색인 | 내용 | 쓰는 곳 |
| --- | --- | --- |
| `macro_forecasts` | 예측 1건당 1문서(확률, 압력 지수, 에이전트별 점수, 해시) | Grafana 관제, Superset |
| `macro_indicators` | 지표별 최신값, vintage, `revised_fallback` 여부 | 데이터 품질 대시보드 |
| `macro_backtest` | 회차별 예측·RPS + 요약 1건 | Superset 백테스트 대시보드(7.4a) |
| `macro_audit_logs` | 실행 감사 로그 | 감리 증빙 |

`publish()`는 `{enabled, results: {색인: {ok, indexed, error}}}`를 돌려준다. Elasticsearch가 죽어 있어도 예외를 올리지 않는다.

### 설정과 보안

- `MACRO_ES_URL`이 있을 때만 색인한다. 인증은 `ELASTICSEARCH_API_KEY` 또는 `ELASTICSEARCH_USERNAME`·`ELASTICSEARCH_PASSWORD`.
- 원격 주소는 `https`만 받고 TLS 인증서 검증을 항상 켠다. 평문 `http`는 `localhost`에만 허용한다. 루트의 `elastic_client.py`는 검증을 끄는 것이 기본값이라, 감사 로그 전송에는 이 모듈을 쓴다.
- 감사 로그 `detail`에는 해시·건수·버전만 넣는다. 비밀값이나 원문을 넣지 않는다.

## 웹용 정적 스냅샷 — `macro/export.py`

```bash
python -m macro.export --out macro-intelligence-demo/public/data/dashboard-KR.json
```

- 기능: `/v1/dashboard/KR`과 **같은 내용**을 JSON 파일로 쓴다(`build`, `write`).
- 왜 필요한가: API 서버가 아직 배포되지 않았거나 죽어 있어도 웹이 실데이터를 보여 줄 수 있다. 웹은 API를 먼저 시도하고, 실패하면 이 파일을 읽는다.
- 출력: 대시보드 묶음 JSON 1개. `stale`은 최신 vintage가 3일보다 오래되면 `true`다. 임시 파일에 쓴 뒤 바꿔치기하므로 반쯤 쓰인 파일이 노출되지 않는다.
- 저장된 예측이 없으면 파일을 쓰지 않고 종료 코드 2로 끝난다.
