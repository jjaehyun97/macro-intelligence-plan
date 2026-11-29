# toolsync — 7대 개발지원도구 일일 동기화

대상 소스: `macro/toolsync.py`, 테스트 `macro/tests/test_macro_toolsync.py`. 함께 쓰는 것: `macro/integrations.py`(비차단 호출), `macro/sink.py`(색인 문서 형식), 루트의 `*_client.py`.

## 기능(What)

연동된 개발지원도구 7개(Airbyte, Elasticsearch, n8n, Sim AI, Superset, Appsmith, Grafana)에 대해 하루 한 번 해야 할 일을 `run(db)` 하나로 묶었다.

| 도구 | `run()` 이 하는 일 |
| --- | --- |
| Elasticsearch | 예측·지표·백테스트 문서를 색인한다. `MACRO_ES_URL` 이 있을 때만 켜지고, 문서 형식은 `sink.forecast_doc` / `sink.indicator_docs` / `sink.backtest_docs` 그대로다 |
| Grafana | `Macro Intelligence` 대시보드에 담긴 값을 오늘 값으로 바꾼다 |
| n8n | 감시 워크플로 2개가 있는지, 켜져 있는지, 마지막 실행 상태가 무엇인지 읽는다 |
| Airbyte · Superset · Sim AI · Appsmith | 연결 상태와 리소스 수만 센다. 만들지 않고, 과금되는 동기화·실행은 부르지 않는다 |

원격 리소스를 새로 만드는 일은 `run()` 이 하지 않는다. `provision=True`(CLI 는 `--provision`)일 때만 없는 것을 만든다.

## 왜 필요한가(Why)

- 도구는 7개 모두 연결돼 있었지만 안에 든 것이 없었다. Grafana 는 데이터 소스·대시보드 0개, Superset 은 DB·대시보드 0개, Airbyte 는 소스·목적지·커넥션 0개였고 n8n 에만 상태 확인 워크플로가 1개 있었다.
- 운영 서버의 일일 실행(`POST /v1/hooks/run`)은 기본으로 수집·예측·진단·자기개선 주기만 하고 도구 쪽은 건드리지 않는다. 그래서 대시보드를 만들어도 값이 그날 것으로 바뀌지 않는다. 일일 실행에 이 동기화를 붙이려면 서버 환경변수 `MACRO_TOOLSYNC=1`을 준다(`api.after_run`. 값이 `1`이 아니면 `run()`을 부르지 않고 일일 로그에 `"toolsync": {"enabled": false}`만 남긴다).
- 도구 하나가 죽었다고 예측 파이프라인이 멈추면 안 된다. 그래서 도구별 작업을 `integrations.call` 로 감싸 실패를 결과에만 남긴다.

## Output

### 반환값

```python
{
  "as_of": "2026-11-29",            # 값의 기준일(KST)
  "origin": "db" | "api" | "none",  # 값을 어디서 읽었는지
  "tools": {
    "elastic":  {"ok": False, "status": "skipped", "reason": "MACRO_ES_URL 미설정"},
    "grafana":  {"ok": True, "status": "ok", "dashboard": "Macro Intelligence", "as_of": "2026-11-29", "panels": 13, "created": []},
    "n8n":      {"ok": True, "status": "ok", "alerts": [], "created": [],
                 "workflows": {"Macro Intelligence - Daily dashboard watch":
                               {"exists": True, "active": True, "last_status": "success", "last_started": "..."}}},
    "airbyte":  {"ok": True, "status": "ok", "workspaces": 1, "sources": 0, "destinations": 0, "connections": 0, "sync_triggered": False},
    "superset": {"ok": True, "status": "ok", "databases": 0, "dashboards": 0},
    "sim":      {"ok": True, "status": "ok", "workspaces": 1, "workflows": 1, "deployed": 0, "executed": False},
    "appsmith": {"ok": True, "status": "ok", "api": "sso_required"},
  },
  "ok": [...], "skipped": [...], "failed": [...],   # 도구 이름 목록
}
```

- `status`: `ok` / `skipped`(설정이 없거나 실을 값이 없음) / `missing`(원격 리소스가 없음. `--provision` 필요) / `failed`.
- `n8n.alerts`: 마지막 실행이 `error` 로 끝난 워크플로 이름. 감시가 문제를 잡았다는 뜻이다.
- 실패한 도구는 `{"ok": False, "status": "failed", "error": "예외 유형"}` 만 남는다. 주소·토큰·ID·오류 본문은 결과에 넣지 않는다.
- DB 를 읽다 실패하면 `snapshot_error` 에 예외 유형이 들어가고 상태 점검은 계속한다.

### 사이드 이펙트

- Grafana 대시보드 `Macro Intelligence`(uid `macro-intelligence`)를 새 값으로 덮어쓴다. 화면에서 손으로 고친 내용도 덮인다.
- `MACRO_ES_URL` 이 있으면 `macro_forecasts`, `macro_indicators`, `macro_backtest` 색인에 문서를 넣는다(ID 가 같아 중복되지 않는다).
- `provision=True` 일 때만: Grafana 데이터 소스 `Macro Intelligence Snapshot`, 대시보드, n8n 워크플로 `Macro Intelligence - Daily dashboard watch` 를 없으면 만든다.
- DB 는 읽기만 한다. DB 파일이 없으면 새로 만들지 않는다.

### 예외

`run()` 은 예외를 올리지 않는다. CLI `main()` 도 항상 0 으로 끝난다(도구 문제로 일일 실행이 실패 처리되지 않게).

## 사용 예시

```bash
# 프로젝트 루트에서 실행한다(루트의 *_client.py 가 여기서 .env 를 읽는다)
python -m macro.toolsync --from-api              # 운영 공개 API 값으로 갱신(DB 가 없는 PC)
python -m macro.toolsync --db data/macro.sqlite3 # DB 값으로 갱신(운영 DB 가 있는 서버에서)
python -m macro.toolsync --from-api --provision  # 없는 원격 리소스까지 만든다(처음 한 번)
```

개발 PC 의 `data/macro.sqlite3` 는 운영 값이 아니다. PC 에서는 `--from-api` 를 붙인다. 붙이지 않으면 PC 의 오래된 값이 대시보드에 올라간다.

코드에서:

```python
from macro import toolsync
out = toolsync.run("data/macro.sqlite3")   # 예외 없음. out["failed"] 로 판단
```

## 도구별 현황 (2026-11-29 확인)

| 도구 | 만든 것 | 못 한 것과 확인한 사실 |
| --- | --- | --- |
| Elasticsearch | 로컬 대체 서버에 `macro_forecasts` · `macro_indicators` · `macro_backtest` 색인([publish_to_es](../scripts/publish_to_es.md)) | 실제 ELK 에는 색인하지 못했다. 아래 참고 |
| Grafana | 데이터 소스 `Macro Intelligence Snapshot`, 대시보드 `Macro Intelligence` | 실시간 조회가 아니라 스냅샷이다. 아래 참고 |
| n8n | 워크플로 `Macro Intelligence - Daily dashboard watch`(활성) | 실패 알림 채널은 없다. 실행 기록에만 남는다 |
| Superset | 없음 | 연결할 DB 가 없다. 아래 참고 |
| Airbyte | 없음 | 맞는 커넥터가 없고 동기화는 크레딧을 쓴다. 아래 참고 |
| Sim AI | 없음 | 배포된 워크플로가 없다. 아래 참고 |
| Appsmith | 없음 | API 가 SSO 세션을 요구한다 |

### Elasticsearch

- `.env` 의 `ELASTICSEARCH_URL` 은 `http://localhost:9200` 이고 ES 인증 정보(API 키·계정)는 비어 있다. 그 주소에서 도는 것은 `local_es_server.py`(메모리 저장, `_bulk` 미지원)다. 지금까지 "ES 정상"으로 보인 것은 이 대체 서버다.
- `elk.aitestbed.kr` 은 인증서 검증을 통과한다. 다만 열려 있는 것은 Kibana 로그인뿐이다(`/api/status` 200, 그 밖의 경로는 `/login` 으로 302, `/api/console/proxy` 는 401). 9200 포트는 밖에서 연결되지 않는다.
- 그래서 실제 ELK 에는 넣지 못했고, `MACRO_ES_URL` 이 없어 `run()` 의 색인 단계는 `skipped` 다.
- 로컬 대체 서버의 색인은 그 프로세스가 꺼지면 사라지고, 원격의 Grafana·Superset 은 이 PC 의 localhost 를 읽을 수 없다.

### Grafana

- 버전 12.4.13(OSS). 서비스 계정에 대시보드·데이터 소스 생성 권한이 있다.
- 설치된 데이터 소스 플러그인 19종(Elasticsearch, Prometheus, PostgreSQL, MySQL, Loki, InfluxDB, Graphite, TestData 등) 가운데 인증 없는 공개 JSON API 를 읽을 수 있는 것은 없다(Infinity 플러그인 미설치).
- Elasticsearch 데이터 소스는 읽을 ES 가 없어 등록하지 않았다. 자격증명을 Grafana 에 넣는 일도 하지 않았다.
- 그래서 내장 TestData 데이터 소스의 `CSV Content` 를 썼다. 패널에 값을 CSV 로 적어 두면 그대로 돌려주는 기능이고 자격증명이 없다. 대시보드는 `toolsync` 를 실행한 시점의 스냅샷이며, 화면 맨 위 패널에 기준일·갱신 시각·값의 원천을 적는다.
- 패널 13개 가운데 값을 읽는 11개의 질의를 `/api/ds/query` 로 서버에서 실행해 값이 돌아오는 것을 확인했다(나머지 2개는 설명 글). 서버에 이미지 렌더러가 없어 화면에 그려진 모습은 확인하지 못했다.
- 주소: Grafana 의 `/d/macro-intelligence/macro-intelligence`(General 폴더).

대시보드 구성:

| 구역 | 패널 | 값의 원천 |
| --- | --- | --- |
| 기준과 출처 | 기준일, 갱신 시각, 값의 원천(공개 API 인지 DB 인지), 스냅샷이라는 안내 | - |
| 예측 | 최신 예측 확률(인하·동결·인상), 저장된 예측별 확률 추이, 예측 목록 | 저장된 예측(`/v1/forecasts/history`) |
| 수집 신선도 | 수집 현황, 지표별 최신 시점·수집일·경과일, 출처 기관별, 주기별 | 지표 목록(`/v1/indicators`) |
| 채점 점수 | 백테스트 점수(RPS·Brier·ECE·적중률), 기준선 비교, 기술 점수와 신뢰구간, 한계, 회의별 결과 | 백테스트(`/v1/backtest/summary`) |

새로 계산하는 값은 둘뿐이고 식을 패널 설명에 적었다.

- 경과일 = 기준일 − 최신 시점의 마지막 날(월간은 그 달 말일, 분기는 분기 말일, 연간은 12월 31일. 음수면 0)
- 실현된 결과에 준 확률 = 회의별 확률 가운데 실제로 나온 결정의 값

### n8n

- 기존 `Macro Intelligence - API heartbeat`: 매시 7분에 `/v1/health` 를 읽는다. 최근 실행은 모두 성공이었다. 건드리지 않았다.
- 추가한 `Macro Intelligence - Daily dashboard watch`: 매일 08:00 KST 에 `/v1/dashboard/KR` 을 읽어 아래 중 하나라도 해당하면 실행을 오류로 끝낸다.
  - `asOf.vintage` 가 오늘(KST)이 아니다
  - `real.diagnosis.asOf` 가 없거나 어제보다 이전이다
- 공개 주소만 읽는다. 노드에 자격증명·비밀값이 없다. 서버의 일일 실행은 07:30 에 시작하고, 2026-11-29 기록으로는 한 번에 3분쯤 걸렸다.
- 같은 노드 구성의 임시 복제본을 1분 간격으로 만들어 n8n 에서 실제로 한 번 실행되는 것을 확인한 뒤(세 노드 모두 성공) 그 복제본만 지웠다. 판정 스크립트는 `node` 로 통과·실패 사례 7개를 돌려 확인했다.

### Superset

- 로그인은 되고 DB·데이터셋·대시보드가 모두 0개다.
- 쓸 수 있는 드라이버는 PostgreSQL, SQLite, Google Sheets, Shillelagh 다. Elasticsearch 드라이버는 없다(연결 시험에서 `Could not load database driver: ElasticSearchEngineSpec`). ES 가 있어도 ES SQL 경로는 안 된다.
- `sqlite://`, `shillelagh://` 는 보안 설정으로 막혀 있다. `shillelagh+safe://` 와 `gsheets://` 는 연결 시험(`test_connection`, 저장하지 않음)을 통과했다.
- `shillelagh+safe://` 로 공개 API 를 SQL 로 읽을 수 있는지는 DB 연결을 저장해 질의해 봐야 알 수 있어 확인하지 않았다. 아무것도 만들지 않았다.

### Airbyte

- Airbyte Cloud 에 워크스페이스 1개가 있고 소스·목적지·커넥션은 0개다. 저장된 토큰은 만료됐지만 클라이언트가 자동으로 새로 받는다.
- 커넥터 정의를 조회했다(소스 587개 · 이름 기준 585개, 목적지 52개). ECOS, KOSIS, FRED, BIS, OECD, World Bank 용 커넥터는 없다. 관련 있는 것은 범용 `File (CSV, JSON, Excel, Feather, Parquet)` 과 `CoinGecko Coins` 정도다.
- 목적지에는 ElasticSearch, Postgres, Google Sheets, S3 등이 있지만 모두 이 프로젝트에 없는 저장소와 그 자격증명이 필요하다. 자격증명이 필요 없는 것은 받은 데이터를 버리는 시험용 `End-to-End Testing (/dev/null)` 뿐이다.
- 조회 경로: `GET /v1/workspaces/{workspaceId}/definitions/sources`, `.../definitions/destinations`.
- 기존 Python 수집기와 비교하면:

| 기준 | Python 수집기(`collect.py`, `ingest.py`, `extsources.py`) | Airbyte |
| --- | --- | --- |
| 소스 | 16개 기관, 지표 112개를 이미 받고 있다 | 맞는 커넥터가 없어 직접 만들어야 한다 |
| 수정 이력 | 같은 시점의 값이 바뀌면 새 vintage 로 쌓는다(as-of 조회) | 기본 동기화는 최신 값으로 덮거나 행을 덧붙인다. vintage 규칙을 따로 구현해야 한다 |
| ECOS 샘플 키 | 요청당 10행 제한에 맞춰 구간을 잘라 부른다 | 이 제한을 다루는 커넥터가 없다 |
| 저장소 | 서버의 SQLite | 원격 Airbyte 가 쓸 수 있는 DB 가 따로 있어야 한다 |
| 비용 | 없음 | 동기화마다 크레딧 |

- 결론: 수집에는 쓰지 않는다. 만든 리소스도 없다. `run()` 은 리소스 수만 세고 `trigger_sync` 를 부르지 않는다.

### Sim AI

- 워크스페이스 1개, 워크플로 1개(`default-agent`. 기본으로 생긴 빈 워크플로, 배포 안 됨, 실행 0회), 실행 기록 0건.
- 정책 진단의 두 번째 의견 용도로는 지금 쓸 수 없다. 블록이 든 워크플로를 만들어 배포해야 `execute_workflow` 로 부를 수 있고, 실행에는 LLM 사용량이 든다. 워크플로 생성·배포 API 는 시도하지 않았다.

### Appsmith

- 서버는 정상이다. `/api/v1/*` 경로는 모두 SSO 게이트웨이로 302 를 돌려준다. 브라우저 세션 없이는 앱을 만들 수 없다.

## 사용자 결정이 필요한 것

1. **실제 Elasticsearch**: `elk.aitestbed.kr` 의 ES API 주소와 색인 권한이 있는 키를 받을지. 받으면 서버 `.env` 에 `MACRO_ES_URL` 과 인증 정보를 두어야 색인이 켜진다.
2. **서버에서 매일 돌릴지**: 운영 서버에는 루트의 `*_client.py` 와 도구 자격증명이 없다. 지금 서버에서 `run()` 을 부르면 색인은 `skipped`, 나머지 6개는 `ModuleNotFoundError` 로 `failed` 가 된다(예외는 없다). 실제로 2026-11-29 일일 실행에서 6개가 `failed` 로 남아 실제 장애와 구분할 수 없었고, 그래서 일일 실행의 동기화를 `MACRO_TOOLSYNC=1` 일 때만 돌게 바꿨다(기본은 꺼짐). 매일 자동으로 돌리려면 클라이언트 파일과 Grafana 토큰·n8n 키 등을 서버에 두고 `.env` 에 `MACRO_TOOLSYNC=1` 을 넣거나, 이 PC 에서 `python -m macro.toolsync --from-api` 를 예약 실행한다.
3. **Grafana 실시간 조회**: Infinity 플러그인 설치는 서버 관리자 권한이 필요하다. 설치되면 스냅샷 대신 공개 API 를 직접 읽게 바꿀 수 있다.
4. **Superset**: `shillelagh+safe://` 연결을 저장해 볼지. 공유 서버에 "서버가 대신 URL 을 읽는" 연결을 두는 일이라 확인만 했다.
5. **Sim AI**: 두 번째 의견 워크플로를 화면에서 만들고 배포할지(LLM 사용량 발생).
6. **n8n 알림**: 감시 실패를 Discord·Slack·메일로 받으려면 그 자격증명을 n8n 에 넣어야 한다.

## 한계

- Grafana 대시보드는 `toolsync` 를 실행한 시점의 값이다. 실행하지 않으면 오래된 값이 남고, 그 사실은 맨 위 패널의 갱신 시각으로만 알 수 있다.
- 실현 채점(Live Track Record)은 공개 API 에 없어 대시보드에 없다. 채점 구역은 백테스트 결과다.
- 백테스트 회의별 확률은 공개 응답이 정수 % 로 반올림한 값이다.
- n8n 감시는 08:00 한 번만 본다. 그 뒤에 생긴 문제는 매시 heartbeat(`/v1/health`)가 잡는다.
- `--from-api` 로 실행하면 DB 가 없어 색인 단계는 항상 `skipped` 다.

## 클라이언트에 추가한 메서드

기존 메서드는 바꾸지 않았다. 추가한 메서드는 실패했을 때 응답 본문을 돌려주지 않고 HTTP 상태나 예외 유형만 돌려준다.

| 파일 | 메서드 | 용도 |
| --- | --- | --- |
| `grafana_client.py` | `get_datasource(uid)`, `get_dashboard(uid)` | 있는지 확인(없으면 `http_status` 404) |
| `grafana_client.py` | `create_datasource(name, ds_type, uid, url, json_data)` | 자격증명 없는 데이터 소스 생성. 비밀값을 받는 인자가 없다 |
| `grafana_client.py` | `upsert_dashboard(dashboard, message, overwrite)` | uid 기준으로 만들거나 덮어쓰기 |
| `grafana_client.py` | `query_datasource(queries, time_from, time_to)` | `/api/ds/query` 로 패널 질의 실행(검증용) |
| `n8n_client.py` | `find_workflow(name)` | 이름이 정확히 같은 워크플로 찾기 |
| `n8n_client.py` | `create_workflow(name, nodes, connections, settings)`, `activate_workflow(id)` | 워크플로 생성·활성화 |
| `elastic_client.py` | `index_document(index, doc_id, body, create_only)` | 문서 1건 색인. `create_only` 면 이미 있는 문서를 건드리지 않는다 |

테스트: `tests/test_toolsync_clients.py`.

## 테스트

```bash
python -m pytest macro/tests/test_macro_toolsync.py -q          # 31건
python -m pytest tests/test_toolsync_clients.py tests/test_publish_to_es.py -q
```

`macro/tests/test_macro_toolsync.py` 는 가짜 클라이언트로 `run()` 을 돌린다. 다루는 것: 경과일 계산, DB·공개 API 에서 값 읽기, 대시보드에 실린 값이 입력과 같은지, 감시 워크플로에 비밀값이 없는지, 감시 스크립트의 통과·실패(`node` 가 있을 때), 클라이언트가 없을 때·DB 가 깨졌을 때 예외 없이 끝나는지, `provision` 없이는 만들지 않는지, 빈 값으로 대시보드를 덮지 않는지, 동기화·실행 API 를 부르지 않는지.

## 관련 문서

- [ops.md](ops.md): 스케줄, 7대 도구의 역할과 폴백
- [serving.md](serving.md): 색인 문서 형식(`sink.py`)
- [publish_to_es](../scripts/publish_to_es.md): 공개 API → Elasticsearch 색인 스크립트
- [aitestbed-7tools-macro-integration.md](../aitestbed-7tools-macro-integration.md): 도구별 역할 명세
