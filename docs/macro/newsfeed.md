# 최근 결정 배경 · 뉴스 근거 · 전문가 설문 · 새로 조회

대상: `macro/newsfeed.py`(신규), `macro/meetings.py`의 `statement_brief`·`_unwrap`, `macro/views.py`의 `latest_decision`·`next_meeting_view`·`expert_view`·`dashboard`, `macro/api.py`의 `/v1/refresh`·`/v1/news`, `macro/export.py`.

## 기능(What)

1. **최근 결정 배경** — 방금 끝난 금통위의 결과(인상·동결·인하, 변동폭, 표결)와 의결문 원문을 주제별로 나눠 보여 준다.
2. **뉴스 근거 적재** — Google 뉴스 RSS에서 금통위·기준금리 기사 목록을 받아 날짜별로 쌓는다.
3. **전문가 설문 추출** — 기사 제목의 정형 표현에서 회의 전 전문가 전망을 읽는다.
4. **다음 회의 확률** — 모형이 직접 예측하는 "다음 금통위 한 번"의 확률을 따로 낸다.
5. **새로 조회** — 화면 버튼이 수집·예측을 다시 돌리고 그 결과를 받는다.

## 왜 필요한지(Why)

- 화면에 확률만 있고 "방금 회의에서 무엇을 왜 결정했는지"가 없었다.
- 2026-11-26 회의에서 전문가 대부분이 인상을 예상했는데 모형은 동결 58%를 줬다. 전문가 전망을 모형 옆에 나란히 놓아야 이 차이가 보인다.
- 대시보드의 `3M`은 가정으로 만든 누적값이다. 사용자가 궁금한 것은 다음 회의 한 번의 결과다.
- 화면 수치는 정적 파일이라 눌러서 갱신할 방법이 없었다.
- LLM API만으로는 최신 수치를 알 수 없다. LLM에는 검색 기능이 없으므로, 수치는 수집기(ECOS·FRED 등)가, 기사 목록은 RSS가 가져오고 LLM은 그 결과를 설명하는 데만 쓴다.

## `macro/meetings.py` — `statement_brief(body)`

의결문 원문을 요약·해석 없이 문단 단위로 나눈다. LLM을 쓰지 않으므로 원문에 없는 말이 생기지 않는다.

| 반환 키 | 내용 |
| --- | --- |
| `sections` | `decision`(결정과 이유), `global`, `domestic`, `inflation`, `financial`, `outlook`(향후 방향), `vote`(표결). 문단 첫머리로 분류하고 1,500자로 자른다 |
| `rate_path` | 금통위원의 6개월 후 조건부 금리전망 점 분포 `[{rate, count}]`. 경제전망 발표 회의(2·5·8·11월)에만 있다 |

- `(붙임)`과 `(별첨)` 사이를 본문으로 본다. 형식이 달라 찾지 못한 항목은 빠지고 예외는 나지 않는다.
- `_unwrap`은 PDF 줄바꿈을 잇는 어림 규칙이다. 앞줄이 한글이고 조사·어미(`_WORD_END`)로 끝나지 않으면 낱말 중간으로 보고 붙인다. 괄호·`%` 뒤에 조사(`_PARTICLE`)로 시작하는 줄도 붙인다. 그 밖에는 띄운다.
- **한계**: 띄어쓰기가 원문과 다를 수 있다(예: "반도체경기"). 화면에는 원문 PDF 링크와 이 안내를 같이 싣는다.

## `macro/newsfeed.py`

| 함수 | 반환 |
| --- | --- |
| `fetch(query, days)` | RSS 요청. 실패·비200·2MB 초과는 `NewsError` |
| `parse_rss(xml)` | `[{title, url, source, published, query}]`. 링크가 `https`가 아니거나 날짜·제목이 없는 항목은 버린다 |
| `extract_view(title)` | `{label, share, n, k}` 또는 `None` |
| `NewsStore` | `news_items` 테이블. 추가 전용(UPDATE·DELETE 차단), 같은 링크는 한 번만 |
| `by_date(items)` | `[{date, items[{title, url, source}]}]` 최신순, 하루 12건까지 |
| `consensus(items, meeting_date)` | 회의 전 14일(당일 제외)의 설문 묶음과 다수 의견 |
| `sync(store)` | 질의 3개를 받아 저장. 한 질의가 실패해도 계속한다 |

`extract_view`가 읽는 표현:

| 제목 예 | 결과 |
| --- | --- |
| 채권전문가 54% "11월 금통위, 기준금리 인상 전망" | 인상 54% |
| [인포맥스 POLL] 19명 전문가 중 18명 … 인상 전망 | 인상 94.7% (18/19) |
| 전문가 10명 전원 "11월 금리인상" | 인상 100% (10/10) |

숫자 표현 뒤에 처음 나오는 인상·인하·동결을 그 설문의 답으로 본다. 같은 설문을 여러 매체가 보도하면 (답, 비율, 표본 수)가 같은 것끼리 묶고 보도 건수를 센다.

### 안전장치

- 저장하는 것은 제목·링크·매체·게시일뿐이다. 본문은 받지 않는다(저작권, 인젝션 면적).
- 제목은 외부 텍스트라 데이터로만 다룬다. 태그·제어문자를 지우고 160자로 자른다.
- 전문가 설문은 **모형 확률의 입력이 아니다.** 검증 이력이 없으므로 참고 정보로만 보여 준다.

### 한계

- 제목에 숫자가 정형으로 들어간 설문만 잡힌다. 본문에만 수치가 있는 기사는 놓친다.
- 금융투자협회 설문(채권전문가 54%)과 증권사 이코노미스트 설문(19명 중 18명)은 응답자 집단이 달라 수치가 크게 다르다. 평균을 내지 않고 따로 보여 준다.
- RSS 링크는 Google 뉴스 경유 주소다.

```bash
python -m macro.newsfeed --meeting-date 2026-11-26
# 수집 114건, 신규 102건, 실패 0건
#   2026-11-23 hike  54.0% (표본 수 미상, 보도 5건) …채권시장 전문가 54% "11월 기준금리 인상"
#   2026-11-20 hike  94.7% (18/19명, 보도 1건) [인포맥스 POLL] 19명 전문가 중 18명 …
# 전문가 다수 의견: hike (설문 6건, 일치 True)
```

## `macro/views.py` — 화면 묶음에 추가된 키

`dashboard(record, …, docs=, news=, today=)`에 세 인자를 주면 아래가 채워진다. 주지 않으면 `latestDecision`·`expertViews`는 `None`, `news`는 빈 목록이다(이전 호출과 호환).

| 키 | 내용 |
| --- | --- |
| `latestDecision` | `meetingDate`, `label`(`up|hold|down`), `labelKo`, `changeBp`, `rateBefore`, `rateAfter`, `status`(`confirmed|provisional`), `statementUrl`, `summary`, `vote`, `sections[{topic, title, text}]`, `ratePath`, `sourceNote` |
| `nextMeeting` | `date`(일정 미공개면 `null`), `probs{up, hold, down}`(합 100), `top`, `topKo`, `note`, `method` |
| `expertViews` | `meetingDate`, `top`, `agree`, `surveys[{title, url, source, published, label, sharePct, n, reports}]`, `note`. 다음 회의 설문이 없으면 방금 끝난 회의의 설문 |
| `news` | `[{date, items[{title, url, source}]}]` 최근 45일 중 30일치 |

결과 판정은 `live_score.resolve_outcome`을 쓴다. 회의 다음 날 금리 값이 없으면 `provisional`이다.

## `macro/api.py`

| 경로 | 내용 |
| --- | --- |
| `GET /v1/dashboard/KR` | 위 키가 포함된 화면 묶음 |
| `GET /v1/news?days=30` | 날짜별 뉴스(`days` 1~90) |
| `POST /v1/refresh` | 수집 → 회의 일정 → 뉴스 → 예측을 다시 돌리게 하고 화면 묶음 + `refresh{refreshed, reason, running, retryAfterSec, servedAt}` |
| `GET /v1/refresh/status` | 백그라운드 실행 상태 `{running, lastReason, finishedAt, retryAfterSec}` |

`/v1/refresh`의 동작:

- 누구나 누를 수 있으므로 **전체 공용 간격**(`MACRO_REFRESH_COOLDOWN`, 기본 600초)을 둔다. 간격 안의 요청은 다시 돌리지 않고 방금 결과를 준다(`reason: cooldown`).
- 실행이 실패해도 200으로 저장된 최신 예측을 준다(`reason: run_failed`). 실패해도 간격은 지켜 외부 API를 연속으로 두드리지 않는다.
- 실행기가 없으면 `reason: runner_unavailable`.
- 하루에 예측은 한 건만 저장되지만, 응답은 방금 계산한 결과로 만든다. 그래서 같은 날 다시 눌러도 시세가 바뀌었으면 수치가 바뀐다.
- 오류 응답에 예외 메시지를 넣지 않는다.
- **백그라운드 실행(2026-11-29)**: 운영(`create_app(spawn=...)`)에서는 실행을 스레드로 넘기고 바로 답한다(`reason: started`, `running: true`, 화면 묶음은 저장된 최신 결과). 도는 중에 또 오면 새로 시작하지 않는다(`reason: running`). 화면은 `GET /v1/refresh/status`가 `running: false`가 되면 `POST /v1/refresh`를 다시 불러 방금 결과를 받는다(간격 안이라 다시 돌지 않는다). 전체 실행이 LLM 경로에서 4분을 넘겨, 요청 하나로 기다리던 화면이 시간 초과로 끊기던 문제를 고친 것이다.
- `spawn`을 주지 않으면(테스트 기본값) 끝날 때까지 기다렸다가 `reason: ok|run_failed`로 답한다.
- **동시 호출**: `pipeline.run(..., workers=6)`은 에이전트 6개의 LLM 호출을 스레드로 동시에 보낸다. 에이전트끼리 입력이 독립이라 결과와 순서는 순차 실행과 같다. 실제 전체 실행이 258초에서 약 90~110초로 줄었다. 기본값은 `workers=1`(순차)이다.

## 테스트

```bash
python -m pytest macro/tests/test_macro_newsfeed.py macro/tests/test_macro_decision.py -q   # 37건
```

RSS 해석(깨진 XML, 누락 항목, 상한), 요청 실패 3종, 설문 제목 7종과 비설문 6종, 추가 전용 트리거, 회의 창 경계, 의결문 줄 잇기, 잠정·확정 판정, 새로 조회의 간격·실패·실행기 없음을 검증한다.

## 관련 문서

- 결과 판정·채점: [`live-score.md`](live-score.md)
- API 전반: [`serving.md`](serving.md)
- 웹 연결: [`../macro-intelligence-demo/live-data.md`](../macro-intelligence-demo/live-data.md)
