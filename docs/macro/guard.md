# 입력·로그 보호, 질의응답 한도, 웹 검색 보조 (`macro/guard.py`, `macro/grounding.py`)

## 기능(What)

`/v1/ask`(질의응답)를 남용·유출·비용 폭주로부터 지키는 부품 모음이다. `macro/api.py`가 조립해 쓴다.

| 부품 | 위치 | 하는 일 |
| --- | --- | --- |
| `mask()` | `guard.py` | 개인정보(주민번호·전화·이메일·카드번호)와 비밀값(키·토큰·`Bearer …`·`api_key=…`·비밀 환경변수의 실제 값)을 가린다 |
| `install_log_masking()` | `guard.py` | 프로세스의 모든 로그 기록에 `mask()`를 건다 |
| `env_str()`, `env_int()` | `guard.py` | 환경변수를 앞뒤 공백·개행 없이 읽는다. 숫자 형식이 틀리면 기본값 |
| `injection_signals()` | `guard.py` | 프롬프트 인젝션·SQL·스크립트 삽입으로 보이는 표현을 찾아 이름 목록으로 돌려준다 |
| `session_key()`, `ip_key()` | `guard.py` | 세션 ID·IP를 SHA-256으로 해시한다(원문 미저장) |
| `UsageCounter` | `guard.py` | SQLite 일일 사용량 카운터(`ask_usage`)와 답변 신고 큐(`answer_reports`) |
| `CircuitBreaker` | `guard.py` | 외부 호출이 연속 실패하면 일정 시간 호출을 멈춘다 |
| `grounding.make_client()`, `parse()` | `grounding.py` | 웹 검색 보조 브리지(데모 저장소 `api/grounding.ts`)를 부르고 응답을 검사한다 |

## 왜 필요한가(Why)

- **로그 유출**: 외부 API 오류 메시지에는 요청 URL이 통째로 들어가는 일이 많고, URL에 `api_key=…`가 붙어 있다. 로그를 Elasticsearch·Grafana로 보내면 키가 함께 나간다.
- **환경변수 개행**: 키를 복사해 붙이다 끝에 개행이 들어가면 인증이 조용히 실패한다. 읽는 쪽에서 정리한다.
- **비용**: 질의응답 본문은 LLM을 쓰지 않아 무료지만, 웹 검색 보조는 호출마다 돈이 든다. 분당 한도만으로는 하루 종일 천천히 두드리는 남용을 못 막는다.
- **외부 응답 불신**: 웹 검색 보조의 글은 외부 LLM이 웹에서 만든 것이다. 링크·HTML·투자 권유 문구가 섞여 올 수 있다.

## `/v1/ask` 처리 순서

1. 분당 한도(IP, 기본 10) → 넘으면 `429 rate_limited`
2. 일일 전체 상한(기본 5000) → 넘으면 `503 ask_paused`. 질의응답만 멈추고 조회 API는 계속 동작한다
3. 일일 IP 상한(기본 200), 세션 상한(기본 50) → 넘으면 `429 daily_limit`
4. 답변 생성(`report.answer`, LLM 미사용). 질문은 데이터로만 쓰인다
5. 요청에 `web: true`가 있으면 웹 검색 보조를 시도한다
6. 감사 기록(`audit_log`, 이벤트 `ask`): 마스킹한 질문, 분류, 투자 권유 거절 여부, 인젝션 신호, 범위 밖 여부, 세션 해시

세션은 클라이언트가 `X-Session-Id` 헤더(영숫자·`_`·`-` 16~64자)로 보낸다. 형식이 틀리거나 없으면 IP 상한만 적용된다. 세션 ID를 바꿔 가며 보내도 IP 상한에 걸린다.

한도 판정은 "먼저 올리고 비교"다. 실패한 호출도 사용량에 들어간다.

## 웹 검색 보조 상태(`grounding_status`)

| 값 | 뜻 |
| --- | --- |
| `not_requested` | 요청에 `web`이 없다 |
| `off` | 브리지 설정(`MACRO_GROUNDING_URL`, `MACRO_GROUNDING_SECRET`)이 없다 |
| `blocked` | 투자 권유 질문이거나 인젝션 신호가 있어 외부로 보내지 않았다 |
| `paused` | 연속 실패로 서킷 브레이커가 열려 있다(기본 3회 실패, 5분) |
| `limit` | 일일 상한(기본 100)에 닿았다 |
| `unavailable` | 호출했지만 실패했거나 응답이 검사를 통과하지 못했다 |
| `ok` | `grounding` 필드에 결과가 있다 |

어떤 상태든 본문 답변(`answer`, `evidence`)은 그대로 나온다. 웹 검색 결과는 모형 확률의 근거로 쓰지 않는다.

`grounding.parse()`가 하는 검사:

- 본문은 문자열이어야 하고 1,500자로 자른다. 개인정보를 가린다
- 투자 권유 문구(`report.ADVICE_PATTERNS`)가 있으면 결과 전체를 버린다
- 출처 링크는 `https://`만, 최대 5개
- Google 검색 제안 HTML(`searchEntryPoint`)은 20,000자 이하일 때만 넘긴다. Google 이용 조건상 고치지 않고 보여 줘야 하므로 서버는 문자열로 전달만 하고, 웹은 스크립트가 꺼진 sandbox iframe 안에 그린다

브리지로 보내는 질문도 `mask_pii()`를 거친다. 시크릿은 서버 환경변수에만 있고 브라우저로 나가지 않는다.

## Output

### 응답 필드(추가분)

```json
{
  "answer": "…", "evidence": [], "refused_advice": false,
  "grounding_status": "ok",
  "grounding": {
    "text": "…", "queries": ["…"], "source_tier": "auxiliary_web_grounding",
    "sources": [{"title": "…", "url": "https://…", "domain": "…"}],
    "search_entry_html": "<div>…</div>"
  }
}
```

### `POST /v1/ask/report` (답변 신고)

요청 `{"question": "…", "reason": "…", "forecast_id": "…"}` → `{"received": true, "report_id": 1}`. 질문·사유는 마스킹해 `answer_reports`에 쌓인다(삭제 불가 트리거). 검토 화면은 아직 없고 `UsageCounter.open_reports()`로 읽는다.

### 테이블 (`data/macro.sqlite3`)

- `ask_usage(day, scope, key, count)`: `scope`는 `total`·`ip`·`session`·`grounding`. 키는 해시
- `answer_reports(id, at, forecast_id, question, reason, status)`

### 환경변수

| 이름 | 기본값 | 뜻 |
| --- | --- | --- |
| `MACRO_ASK_RATE_LIMIT` | 10 | IP당 분당 질문 수 |
| `MACRO_ASK_DAILY_SESSION` | 50 | 세션당 하루 질문 수 |
| `MACRO_ASK_DAILY_IP` | 200 | IP당 하루 질문 수 |
| `MACRO_ASK_DAILY_TOTAL` | 5000 | 전체 하루 질문 수 |
| `MACRO_GROUNDING_DAILY` | 100 | 전체 하루 웹 검색 보조 호출 수 |
| `MACRO_GROUNDING_URL` | 없음 | 브리지 주소(https만) |
| `MACRO_GROUNDING_SECRET` | 없음 | 브리지 공유 시크릿 |

## 로그 마스킹 방식

`install_log_masking()`은 로거 필터가 아니라 `logging.setLogRecordFactory`를 감싼다. 로거 필터는 하위 로거에서 올라온 기록에 적용되지 않고, 나중에 붙는 핸들러(uvicorn)도 놓치기 때문이다. 기록이 만들어지는 시점에 메시지와 예외 문자열을 가린다. `create_app()`이 호출한다.

예외(2026-11-29): `uvicorn.access` 로거의 기록은 인자(`args`)를 비우지 않고, 문자열 인자를 하나씩 가린다. uvicorn의 접속 로그 포매터가 `args` 5개(주소, 메서드, 경로, HTTP 버전, 상태 코드)를 직접 꺼내 쓰기 때문이다. 인자를 비우면 요청마다 `ValueError: not enough values to unpack`가 찍히고 접속 로그가 남지 않는다. 운영 서버에서 이 오류가 하루 196건 쌓인 것을 보고 고쳤다.

## 테스트

`macro/tests/test_macro_guard.py`(53건): 마스킹(정상 수치는 건드리지 않음), 로그·예외 마스킹, 환경변수 정규화, 인젝션 탐지와 오탐 없음, 세션 해시, 일일 상한(세션·IP·전체, 날짜 변경 시 초기화), 서킷 브레이커, 신고 큐 마스킹·삭제 불가, 브리지 응답 검사와 실패 경로, 감사 기록에 원문 개인정보·세션 ID가 남지 않음, CORS.

```bash
python -m pytest macro/tests/test_macro_guard.py -q
```

## 한계

- 인젝션 탐지는 표현 목록이라 우회할 수 있다. 방어의 본체는 "질문을 명령으로 쓰지 않는다"는 구조이고, 탐지는 기록·외부 전송 차단용이다.
- Nginx 뒤에 두면 `request.client.host`가 프록시 주소가 된다. uvicorn을 `--proxy-headers --forwarded-allow-ips`로 띄워야 IP 한도가 사용자 단위로 동작한다.
- 분당 한도와 서킷 브레이커는 프로세스 메모리에 있다(단일 인스턴스 전제). 일일 상한만 SQLite에 있다.
- 업로드 파일 검사와 관심 자산 IDOR 테스트(tasks 11.5의 나머지)는 대상 기능(업로드, 관심 자산 백엔드)이 아직 없어 만들지 않았다.
- 웹 검색 보조는 실제 브리지에 대고 호출해 보지 않았다(모의 응답으로만 검증).
