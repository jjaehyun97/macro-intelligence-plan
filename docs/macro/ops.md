# 운영: 스케줄 · 7대 지원 도구 · 배포 · 필요한 키

코어(`macro/`)를 매일 돌리고 7대 aitestbed 도구와 연결하는 방법, 그리고 사람이 직접 해야 하는 일을 정리한다. (tasks 2.5, 1.1a, 7.4a, 11.3, 11.4n, 11.4a)

## 원칙

도구가 죽어도 코어는 멈추지 않는다(요구사항 36.8). 그래서 모든 도구에는 내장 대체 경로가 있다.

| 도구 | 맡는 일 | 죽었을 때 | 코드 |
| --- | --- | --- | --- |
| n8n | 매일 07:00 실행 훅 호출, 경보 알림 | 서버의 cron이 같은 명령을 실행 | `macro/ops/n8n_daily_workflow.json`, `POST /v1/hooks/run` |
| Elasticsearch | 감사 로그 2차 기록, BI·관제용 색인 | SQLite `audit_log`만 남는다 | `macro/sink.py` |
| Superset | 백테스트·데이터 품질 대시보드 | 웹의 신뢰도 검증 탭이 같은 수치를 보여 준다 | 데이터 소스: `macro_backtest`, `macro_indicators` 색인 |
| Grafana | 예측 실행·신선도 관제 | `GET /v1/health`로 확인 | 데이터 소스: `macro_forecasts`, `macro_audit_logs` 색인 |
| Appsmith | 운영자 백오피스(실행 이력, 수동 실행) | CLI로 직접 실행 | `GET /v1/forecasts/history`, `POST /v1/hooks/run` |
| Sim AI | 프롬프트 A/B 비교 | 건너뛴다(예측에 영향 없음) | 루트 `sim_client.py` |
| Airbyte | ELT 동기화 | Python 직접 수집(`macro/collect.py`) | `collect.trigger_airbyte()` |

## 일일 실행

### 서버 한 대에서 도는 명령

```bash
python -m macro.pipeline --collect --freeze     # 수집 → 예측 → 저장 → 감사 로그·색인
python -m macro.export --out <웹 public>/data/dashboard-KR.json
```

### n8n으로 깨우기

1. n8n 화면에서 `macro/ops/n8n_daily_workflow.json`을 가져온다(Import from File).
2. n8n 환경변수 `MACRO_API_BASE`에 API 주소를 넣는다.
3. HTTP Header Auth 자격증명을 만든다. 이름 `X-Macro-Secret`, 값은 서버의 `MACRO_WEBHOOK_SECRET`과 같은 값.
4. "조기경보 있음?" 뒤에 알림 노드(메일·메신저)를 붙인다.

시크릿이 없으면 실행 훅은 꺼져 있다(503). 누구나 호출해 LLM 비용을 유발하는 것을 막기 위해서다.

### n8n이 죽었을 때의 대체 경로 (cron)

```cron
0 7 * * *  cd /srv/macro-intelligence && python -m macro.pipeline --collect --freeze >> logs/daily.log 2>&1
```

n8n과 cron이 같은 날 둘 다 돌아도 문제없다. 예측은 날짜별로 한 번만 저장된다.

## Superset · Grafana 데이터 소스

원격 Superset·Grafana는 NCP 서버 안의 SQLite 파일을 읽을 수 없다. 그래서 `macro/sink.py`가 Elasticsearch에 색인하고, 두 도구는 그 색인을 읽는다.

| 색인 | 패널 예시 |
| --- | --- |
| `macro_forecasts` | 인하·동결·인상 확률 추이, 압력 지수, 에이전트별 점수, 결측 에이전트 수 |
| `macro_indicators` | 지표별 최신 period·vintage(신선도), `revised_fallback` 비율 |
| `macro_backtest` | 회차별 RPS, 요약(RPS·Brier Skill, ECE) |
| `macro_audit_logs` | 실행 이력, 저장 여부, 경보 건수 |

설정: 서버 `.env`에 `MACRO_ES_URL`과 인증 정보를 넣는다. 원격 주소는 `https`만 받고 인증서 검증을 항상 켠다.

대시보드 자체는 Superset·Grafana 화면에서 만든다(루트의 두 클라이언트는 조회 전용이다).

## Airbyte를 쓰려면 필요한 것

2026-11-25 진단에서 Airbyte는 연결되지 않았다(`localhost:8000` 응답 없음, 토큰 만료). 쓰려면 아래가 필요하다.

1. **접속할 Airbyte 인스턴스 주소**: aitestbed가 제공하는 Airbyte 주소, 또는 직접 띄운 인스턴스(`abctl local install`). `.env`의 `AIRBYTE_API_URL`에 `<주소>/api/public/v1`을 넣는다.
2. **애플리케이션 자격증명**: Airbyte 화면(Settings → Applications)에서 Application을 만들어 `AIRBYTE_CLIENT_ID`, `AIRBYTE_CLIENT_SECRET`을 받는다. 이 값이 있으면 클라이언트가 만료된 토큰을 스스로 갱신한다. 이 단계는 로그인이 필요하다.
3. **Source · Destination · Connection**: Airbyte 화면에서 만든다. Destination은 Airbyte가 쓸 수 있는 DB여야 한다(SQLite 파일은 원격 Airbyte가 쓸 수 없다).
4. **Connection ID**: 만든 Connection의 ID를 `.env`의 `AIRBYTE_CONNECTION_ID`에 넣는다. 그러면 `collect`가 실행 때마다 동기화를 깨운다.

Airbyte 없이도 수집은 완결된다. ECOS·FRED는 Python 직접 수집으로 51개 지표를 모두 받고 있다. Airbyte가 해 줄 일은 "같은 데이터를 다른 저장소에도 복제"하는 것이라, 3번의 Destination을 무엇으로 둘지부터 정해야 의미가 생긴다.

## 받아 두면 좋은 API 키

없어도 지금 동작한다. 있으면 아래가 나아진다.

| 키 | 효과 | 발급처 |
| --- | --- | --- |
| `ECOS_API_KEY` | 백필이 약 1시간 → 1분. 일일 수집 요청 수도 크게 준다 | ecos.bok.or.kr → Open API |
| `FRED_API_KEY` | 미국 지표의 최초 발표치(ALFRED vintage) 확보 | fred.stlouisfed.org |
| `RONE_API_KEY` | 주간 아파트 가격지수 | r-one.co.kr |
| `FISIS_API_KEY` | 카드론 잔액·연체율 | fisis.fss.or.kr |
| `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET` | 뉴스 엔진(tasks 5.3) | developers.naver.com |
| `DART_API_KEY` | 기업 공시(직업군·자산시장 탭) | opendart.fss.or.kr |
| `KOSIS_API_KEY` | ECOS에 없는 세부 고용·산업 통계 | kosis.kr/openapi |

키는 작업 폴더의 `.env`에만 둔다. 키 이름 목록은 `macro/.env.example`에 있다.

## NCP 배포 순서 (아직 실행하지 않음)

1. 서버에 코드 저장소를 `macro` 폴더로 받고 `pip install -r macro/requirements.txt`.
2. `.env`를 만들고 `MACRO_WEBHOOK_SECRET`, `MACRO_CORS_ORIGINS`(웹 주소), LLM·ES 설정을 넣는다.
3. 최초 1회: `python -m macro.collect --start 2018-06-01`, `python -m macro.meetings --from 2021`, `python -m macro.backtest`.
4. `uvicorn macro.api:app --host 127.0.0.1 --port 8000`을 서비스로 등록하고, Nginx가 443에서 받아 넘기게 한다(`limit_req` 설정 포함). 방화벽은 80·443만 연다.
5. cron 또는 n8n으로 일일 실행을 건다.
6. 웹(Vercel)의 환경변수 `VITE_API_BASE`에 API 주소를 넣고 다시 배포한다.
7. `data/macro.sqlite3`를 Object Storage로 매일 백업한다.
