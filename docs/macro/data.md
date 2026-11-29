# 데이터 확보: 소스 점검 · 지표 카탈로그 · 수집기

`macro/sources.py`, `macro/catalog.yaml`·`macro/catalog.py`, `macro/collect.py` 세 부분을 다룬다. (tasks 1.3, 1.5, 2.2~2.5c, 5.1)

## 왜 필요한가

`Macro_Intelligence_데이터소스_목록.txt`에는 소스가 30개 넘게 적혀 있지만, 적혀 있는 것과 지금 실제로 받아올 수 있는 것은 다르다. 키가 없거나, 주소가 바뀌었거나, 자동 호출을 막는 곳이 있다. 그래서 세 단계로 나눴다.

1. **소스 점검**(`sources.py`): 소스를 한 번씩 호출해 쓸 수 있는지 판정한다.
2. **지표 카탈로그**(`catalog.yaml`): "어떤 지표를 어느 소스의 어떤 코드로 받는가"를 한 파일에 둔다. 수집기·피처·문서가 모두 이 파일을 기준으로 삼는다.
3. **수집기**(`collect.py`): 카탈로그의 지표를 받아 `ObservationStore`에 vintage 단위로 쌓는다.

## 1. 소스 점검 — `macro/sources.py`

```bash
python -m macro.sources               # 전체 점검
python -m macro.sources --priority 1  # MVP 필수 소스만
python -m macro.sources --json
```

- `SOURCES`: 소스 레지스트리(이름, 우선순위, 방식, 점검 주소, 필요한 환경변수, 대체 경로).
- `probe(src)` / `probe_all()`: 호출 결과를 `Probe(id, name, priority, method, status, detail, fallback)`로 돌려준다.
- 상태: `ok`(성공) · `limited`(키 없이 제한 경로로만 성공) · `need_key`(환경변수 없음, 호출하지 않음) · `fail` · `manual`(API 없음).
- 키는 URL·헤더에만 넣고 결과·로그에는 남기지 않는다. 실패 사유는 HTTP 코드나 예외 유형만 남긴다.
- 일시적 오류(시간 초과, 429, 5xx)는 한 번 더 시도한다.

### 점검 결과 (2026-11-25)

| 상태 | 소스 |
| --- | --- |
| 키 없이 사용 가능 | FRED 공개 CSV, BLS, 미 재무부, 연준 RSS, 한국은행 보도자료 RSS, World Bank, OECD, BIS, 업비트, 바이낸스, 코인베이스, CoinGecko, GDELT, ECB, Eurostat, 브라질 BCB·IBGE |
| 제한적으로 가능 | ECOS(샘플 키, 요청당 10행) |
| 키 필요 | KOSIS, R-ONE, OpenDART, 네이버 뉴스, ALFRED(FRED API), 공공데이터포털, FISIS, KRX, BEA, EIA, e-Stat, EVDS |
| 자동 호출 차단 | IMF DataMapper(403) → World Bank·OECD·BIS로 대체 |
| 주소 확인 필요 | 정책브리핑 RSS(404) |
| API 없음 | 금융투자협회 FreeSIS |

키가 필요한 한국 소스 중 KOSIS·R-ONE·KRX·관세청 지표는 ECOS에 같은 통계가 재수록돼 있어, ECOS만으로 대부분 대체된다(아래 카탈로그 참고).

## 2. 지표 카탈로그 — `macro/catalog.yaml`, `macro/catalog.py`

항목 하나의 형식:

```yaml
- {id: KR_CPI, name: 소비자물가지수, source: ecos, code: 901Y009/0, cycle: M, unit: 지수, agent: inflation, lag_days: 5}
```

| 필드 | 뜻 |
| --- | --- |
| `source` | `ecos` · `fred` · `upbit` · `coinbase` · `bis` · `ecb` · `oecd` · `eurostat` · `worldbank` · `bls` · `treasury` · `binance` · `coingecko` · `gdelt` · `bcb` · `ibge` |
| `code` | ECOS는 `통계표/항목경로`, FRED는 시리즈 ID, 거래소는 마켓 코드. 그 밖의 소스는 3.1절 표 참고 |
| `cycle` | `D` · `M` · `Q` · `A`(연간, period는 `YYYY`) |
| `agent` | 담당 에이전트(6대 에이전트 + `market`, `household`) |
| `lag_days` | period 종료일부터 발표까지 걸리는 대략적인 일수. 과거 백필의 vintage 추정에 쓴다 |
| `status` | `active`(수집) · `planned`(소스 미확보, 수집 안 함) |
| `terms` | 이용조건 메모 |

- `catalog.load()` → `{id: Indicator}`, `catalog.active()` → 수집 대상 목록.
- 형식이 틀리면(허용값 밖의 `source`·`cycle`·`agent`, 중복 `id`, `active`인데 `code` 없음, 모르는 필드) `CatalogError`로 즉시 실패한다.

### 지표별 확보 결과 (2026-11-25, `python -m macro.collect --check`)

114개 중 112개를 실제로 조회해 2018년 6월부터 저장했다(약 7.1만 행). 나머지 2개는 `planned`다.

| 구분 | 확보된 지표 | 소스 |
| --- | --- | --- |
| 중앙은행·금리 | 기준금리, 콜금리, CD 91일, 통안증권 1년, 국고채 3·10년, 회사채 AA- 3년 | ECOS |
| 물가 | 소비자물가, 근원물가, 수입물가, 물가수준전망 CSI, 기대인플레이션율(향후 1년·3년 후) | ECOS |
| 성장 | GDP(전기비·전년동기비), 수출금액, 전산업생산, 소매판매, 소비자심리지수, 경상수지, OECD 경기선행지수, 연간 성장률 | ECOS, OECD, World Bank |
| 고용 | 실업률(원계열·계절조정), 취업자 수 | ECOS |
| 금융환경·가계 | 원/달러, 주택관련대출, 가계신용, 주택매매가격지수, 서울 아파트 가격지수·실거래가격지수, 주택가격전망 CSI, 가계대출·주담대 금리, 개인 현금서비스 이용금액, 은행 신용카드대출·가계대출 연체율 | ECOS |
| 자산시장 | KOSPI, KOSDAQ, 외국인 순매수, 신용융자 잔고·투자자 예탁금(월말), S&P 500, 나스닥, BTC·ETH(원), BTC(달러·USDT), 비트코인 도미넌스, 가상자산 시가총액 | ECOS, FRED, 업비트, 코인베이스, 바이낸스, CoinGecko |
| 대외 | 연준 정책금리, 미 국채 2·10년, TIPS 10년, 하이일드 스프레드, VIX, 달러지수, WTI, 브렌트, 구리, 미 CPI·근원 PCE·실업률·비농업 취업자 | FRED |
| 대외(추가) | 일본·유로존·중국·영국 정책금리, ECB 예금금리, 유로존 HICP, 미 시간당 임금·CPI 원계열, 미 연방정부 부채, 세계 성장률, 관세 기사 비중, 브라질 Selic·실업률 | BIS, ECB, Eurostat, BLS, 미 재무부, World Bank, GDELT, BCB, IBGE |

2026-11-25 오후에 추가한 27개(ECOS 8개, 해외·시장 19개)는 **수집만 한다.** `features.py`가 지표를 하나씩 지정해 피처를 만들기 때문에, 새 지표는 에이전트 입력과 예측 모형에 아직 들어가지 않는다. 넣으려면 피처를 추가하고 백테스트를 다시 돌려야 한다.

다국가 확장용으로 34개를 더 넣었다(수집만 함).

| 대상 | 지표 | 소스 |
| --- | --- | --- |
| 미국 | 실질 GDP, 산업생산, 소매판매, 주택착공, 미시간대 소비자심리, 근원 CPI, 10년-2년 스프레드, 30년 모기지 금리, 신규 실업수당 청구, 연간 성장률 | FRED, World Bank |
| 일본 | 엔/달러, 닛케이 225, 경기선행지수, 연간 성장률·물가 | FRED, OECD, World Bank |
| 유로존 | 달러/유로, 실업률 | FRED, Eurostat |
| 중국 | 위안/달러, 경기선행지수, 연간 성장률·물가 | FRED, OECD, World Bank |
| 튀르키예·브라질 | 정책금리, 튀르키예 연간 물가 | BIS, World Bank |
| 인도네시아 | 정책금리, 경기선행지수, 연간 성장률·물가·환율·실업률 | BIS, OECD, World Bank |
| 베트남 | 연간 성장률·물가·환율·실업률(BIS·OECD에는 베트남이 없다) | World Bank |

원래 목록과 다르게 확보한 것:

| 원래 목록 | 실제로 확보한 것 | 차이 |
| --- | --- | --- |
| 신용융자 잔고(일별, FreeSIS) | ECOS `901Y056/S23E` 월말 잔고 | 일별이 아니라 월별 |
| 카드론 잔액(FISIS) | 대용 지표 2개: 개인 현금서비스 이용금액(`601Y003`), 은행 신용카드대출 연체율(`901Y054`) | 카드론 잔액 자체는 아님 |
| 주간 아파트 가격(R-ONE) | 대용 지표: 서울 아파트 실거래가격지수(`901Y089`, 월별) | 주간이 아니라 월별, 발표가 약 45일 늦음 |

`planned`(아직 확보 못 함):

| 지표 | 막힌 이유 | 필요한 것 |
| --- | --- | --- |
| 주간 아파트 매매가격지수 | R-ONE 키 없음 | `RONE_API_KEY` |
| 카드론 잔액 | FISIS 키 없음 | `FISIS_API_KEY` |

## 3. 수집기 — `macro/collect.py`

```bash
python -m macro.collect --check               # 지표별로 한 번씩 조회만(저장 안 함)
python -m macro.collect --start 2020-01-01    # 과거 백필
python -m macro.collect                       # 최근 구간만 갱신(일일 실행)
python -m macro.collect --only KR_CPI,VIX
python -m macro.collect --cycle D --days 7    # 일(D) 주기 지표만, 최근 7일 구간으로(매시 수집용. ops-hourly.md)
```

- `fetch_ecos` / `fetch_fred` / `fetch_upbit` / `fetch_coinbase`: 소스별 조회. period 표기를 `YYYY-MM-DD`(일) · `YYYY-MM`(월) · `YYYYQn`(분기) · `YYYY`(연)로 통일한다.
- 그 밖의 소스는 `macro/extsources.py`의 수집기를 쓴다(3.1절). `collect.FETCHERS`에 함께 등록돼 있다.
- `fetch_fred`는 요청한 구간(`start`~`end`) 밖의 행을 버린다. FRED는 시작일이 그 계열의 마지막 관측일보다 뒤면 구간을 무시하고 전체 이력을 돌려주기 때문이다(주간 발표 환율·실업수당 계열에서 실제로 일어났다). 버리지 않으면 과거 값 전체가 오늘 날짜 vintage로 쌓인다.
- ECOS 연간 통계(가계금융복지조사 등 `cycle: A`)는 `FETCHERS["ecos"]`가 `sectorsources.fetch_ecos_annual`로 넘긴다(`sectorsources.with_annual(fetch_ecos)`). 일·월·분기는 그대로 `fetch_ecos`가 받는다. 산업·직업군 지표는 [sectors.md](sectors.md) 참조.
- `windows()`: ECOS 샘플 키는 요청당 10행이라 구간을 10행씩 잘라 여러 번 부른다. `ECOS_API_KEY`가 있으면 한 번에 받는다.
- `collect_one()`: 지표 하나를 받아 저장하고 `{id, ok, added, rows, last, error}`를 돌려준다. 예외를 올리지 않는다. 소스에 맞는 수집기가 없으면 `error: 수집기 없음: <source>`로 건너뛴다. 동시에 도는 다른 수집(매시 수집, 화면의 새로 조회)이 같은 행을 먼저 넣었으면 그 행만 건너뛰고, 저장소가 잠겨 있으면 그 지표만 `error: 저장 실패(OperationalError)`로 남긴다(다음 실행에서 다시 받는다).
- `run()`: 활성 지표 전체를 돈다. 하나가 실패해도 나머지는 계속한다. `cycles={"D"}`를 주면 그 주기의 지표만, `recent_days=7`을 주면 다시 보는 구간을 주기별 기본값(`RECENT`: 일 14, 월 150, 분기 400, 연 1100일) 대신 7일로 쓴다. 명령줄의 `--cycle`, `--days`가 이 두 인자다.
- `trigger_airbyte()`: `AIRBYTE_CONNECTION_ID`가 있으면 Airbyte 동기화를 깨운다. 실패해도 직접 수집은 그대로 진행한다(요구사항 36.1, 36.8). `--cycle`을 준 가벼운 수집은 동기화를 깨우지 않는다(동기화는 크레딧을 쓴다).

### 3.1 해외·시장 소스 수집기 — `macro/extsources.py`

**무엇을 하나.** 인증키 없이 공개된 12개 소스에서 시계열을 받아 `collect.py`가 쓰는 공통 형식 `[{period, value, source_url}]`으로 바꾼다.

**왜 필요한가.** 데이터소스 목록에 있지만 점검(`sources.py`)만 하고 수집은 하지 않던 소스들이다. 한국 외 국가의 정책금리·물가와 가상자산 시장 지표는 ECOS·FRED만으로는 채울 수 없다.

| `source` | 함수 | `code` 형식 | 예 |
| --- | --- | --- | --- |
| `bis` · `ecb` · `oecd` | `fetch_sdmx` | `<dataflow>/<series key>` | `WS_CBPOL/M.JP` |
| `eurostat` | `fetch_eurostat` | `<dataset>?<차원 필터>` | `prc_hicp_minr?geo=EA&coicop18=TOTAL&unit=RCH_A` |
| `worldbank` | `fetch_worldbank` | `<국가>/<지표>` (연간) | `KR/NY.GDP.MKTP.KD.ZG` |
| `bls` | `fetch_bls` | 시리즈 ID | `CES0500000003` |
| `treasury` | `fetch_treasury` | `<엔드포인트>:<필드>` | `v2/accounting/od/debt_to_penny:tot_pub_debt_out_amt` |
| `binance` | `fetch_binance` | 심볼 | `BTCUSDT` |
| `coingecko` | `fetch_coingecko` | `btc_dominance` · `total_mcap_usd` | |
| `gdelt` | `fetch_gdelt` | 검색어 | `tariff` |
| `bcb` | `fetch_bcb` | SGS 시리즈 번호 | `432` |
| `ibge` | `fetch_ibge` | `<집계표>/<변수>` | `6381/4099` |

**Output과 실패 처리**

- 반환: period 오름차순의 `[{period, value, source_url}]`. 요청 구간 밖의 period, 숫자가 아닌 값(`"-"`, `"..."`, `NaN`, 빈 칸)은 버린다.
- HTTP 오류·연결 실패·예상과 다른 응답 형식은 `ingest.IngestError`. 메시지에는 예외 종류나 상태 코드만 담고 URL·본문은 넣지 않는다. `collect_one()`이 이를 받아 그 지표만 실패로 기록한다.
- 응답 본문은 외부 입력이다. 숫자로 변환되는 값만 저장한다.

**소스별 주의점**

- BLS 공개 v1: 한 번에 10년, 하루 25회까지. 10년보다 긴 구간을 요청하면 최근 10년만 받는다.
- CoinGecko 무료 경로는 과거 값을 주지 않는다. 조회한 날 하루치만 쌓이므로 매일 실행해야 시계열이 된다.
- GDELT는 5초에 1회로 제한한다. 수집기가 직전 호출과 6초 간격을 두고 기다린다. 값은 전 세계 기사 중 검색어가 차지하는 비중(%)이다.
- 바이낸스는 1,000일씩 나눠 받는다. 진행 중인 당일 일봉은 저장하지 않는다.
- BCB Selic 목표금리는 다음 회의일까지의 미래 날짜도 돌려준다. 요청 구간 밖이라 버려진다.
- Eurostat의 기존 `prc_hicp_manr`는 2025-12에서 끝났다. 2026년부터는 `prc_hicp_minr`(ECOICOP ver.2)를 쓴다.

### 3.2 연준 보도자료 — `meetings.sync_fed_press()`

```bash
python -m macro.meetings --from 2026 --fed
```

연준 통화정책 보도자료 RSS의 제목과 요약을 `documents` 테이블에 `kind='fed_press'`로 저장한다. `doc_id`는 `FED_PRESS_<파일명>`이고 이미 있으면 다시 넣지 않는다. 링크가 `federalreserve.gov`가 아니거나 날짜를 읽을 수 없는 항목은 버린다. RSS는 최근 항목만 주므로 과거분은 없다. 중앙은행 에이전트는 `kind='bok_statement'`만 읽기 때문에 이 문서는 예측 입력에 섞이지 않는다.

### vintage 규칙

| 실행 | vintage | 표시 |
| --- | --- | --- |
| 일일 실행 | 처음 본 날(오늘) | `source: ecos` |
| 백필 | period 종료일 + `lag_days`(추정 발표일, 오늘을 넘지 않음) | `source: ecos:revised_fallback` |

ECOS와 FRED 공개 경로는 과거 시점의 최초 발표치가 아니라 현재 수정치를 준다. 그래서 백필한 값에는 `revised_fallback`을 붙여 "발표 시점은 맞췄지만 값은 수정치"임을 구분한다(tasks 2.4a). 발표일을 추정해 넣기 때문에 `get_as_of(T)`는 T 이후에 발표된 period를 돌려주지 않는다.

### 출력

- `data/macro.sqlite3`의 `observations` 테이블(추가 전용).
- 표준 출력: 지표별 한 줄 요약과 `완료: N/M 성공`.

### 알려진 한계

- 샘플 키로 일별 지표 6년치를 받으면 지표당 요청이 200회 넘는다. `ECOS_API_KEY`를 넣으면 지표당 1~2회로 줄어든다.
- 업비트·코인베이스는 최근 200~300일만 받는다(과거 구간은 페이지 조회 미구현).
- 한국 지표의 최초 발표치는 확보하지 못했다. 수정 폭이 큰 GDP·산업생산은 백테스트 해석 때 주의한다.

## 4. 인증키 옮기기 — `macro/envsync.py`

**무엇을 하나.** 다른 프로젝트의 `.env`에서 데이터 소스 인증키만 골라 이 프로젝트의 `.env`(저장소 루트)에 옮긴다.

```bash
python -m macro.envsync "C:/Users/.../AWS Project-cloud/.env" "C:/Users/.../AWS Project-cloud/securefinclick/.env"
```

**왜 필요한가.** 인증키 12종이 다른 프로젝트 `.env`에 이미 있는데 이름이 다를 수 있고, 손으로 옮기면 값이 화면이나 채팅에 노출되기 쉽다.

**동작과 Output**

- `WANTED`에 적힌 키만 옮긴다(`ECOS_API_KEY`, `FRED_API_KEY`, `KOSIS_API_KEY`, `RONE_API_KEY`, `DART_API_KEY`, `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`, `FISIS_API_KEY`, `KRX_API_KEY`, `DATA_GO_KR_API_KEY`, `BEA_API_KEY`, `EIA_API_KEY`, `ESTAT_APP_ID`, `EVDS_API_KEY`). 다른 이름으로 저장돼 있을 때를 위해 별칭도 본다(예: `OPENDART_API_KEY` → `DART_API_KEY`). 그 밖의 비밀값은 가져오지 않는다.
- 대상 `.env`에 이미 값이 있는 키는 덮어쓰지 않는다. 다른 줄은 그대로 둔다.
- 화면에는 키 **이름**만 나온다: 새로 옮긴 키, 이미 있던 키, 아직 없는 키, 읽지 못한 파일. 값은 출력하지 않는다.
- 공백·제어문자가 든 값은 옮기지 않는다. 읽을 수 없는 파일은 건너뛴다.
- 별칭 목록에 없는 이름으로 저장된 키는 찾지 못한다. "아직 없는 키"에 나오면 `WANTED`에 별칭을 더하거나 직접 옮긴다.

## 테스트

```bash
python -m pytest macro/tests/test_macro_sources.py macro/tests/test_macro_catalog.py macro/tests/test_macro_collect.py macro/tests/test_macro_extsources.py macro/tests/test_macro_meetings.py -q
```
