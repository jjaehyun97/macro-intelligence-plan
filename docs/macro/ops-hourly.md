# 매시 수집 (`/usr/local/bin/macro-hourly.sh`)

## 기능(What)

운영 서버(NCP VM)에서 매시 5분에 도는 가벼운 수집이다. 일(D) 주기 지표 40개, 뉴스 제목, 정책 발표 목록만 다시 받는다.

- 지표: `python -m macro.collect --cycle D --days 7` (카탈로그에서 `cycle: D`인 지표만, 최근 7일 구간)
- 뉴스: `python -m macro.newsfeed --days 3` (질의 3개, 제목·링크만)
- 정책 발표: `python -m macro.policyfeed` (기획재정부·연준 보도자료 RSS 2개)

예측, 정책 진단, 자기개선 주기는 돌리지 않는다. LLM 호출이 없다. 이미 저장된 예측 기록은 건드리지 않는다.

## 왜 필요한지(Why)

일일 실행(07:30)만 있으면 그 뒤에 발표되는 값이 다음 날 아침까지 화면에 보이지 않는다. 한국 시장 종가·금리는 오후에, 미국 시장 값은 다음 날 오전에 올라온다. 금통위 당일의 기준금리 변경도 하루 늦게 보였다.

매시 수집이 새 관측값을 넣으면 API가 다음 화면 조회 때 실데이터 묶음(`real`)을 다시 만든다(`api.observation_stamp`, [serving.md](serving.md)의 화면 묶음 캐시). 서버를 다시 띄울 필요가 없다. 예측 확률은 하루 한 번만 만든다는 규칙은 그대로다.

## 동작

1. 앞선 매시 수집이 아직 돌고 있으면 건너뛴다(`flock`).
2. 일일 실행(`macro-daily.sh`)이나 화면의 "지금 새로 조회"(`GET /v1/refresh/status`의 `running`)가 수집 중이면 건너뛴다. 같은 값을 두 번 받지 않기 위해서다.
3. 서비스 계정 `macro`로, 서비스와 같은 환경 파일을 읽어 세 명령을 차례로 실행한다. 한 명령은 최대 10분(`timeout 600`).
4. 로그에는 실패한 지표, 새 값이 들어온 지표, 요약 줄만 남긴다.

cron(root): `5 * * * * /usr/local/bin/macro-hourly.sh`. 일일 실행은 07:30에 시작해 길어도 07:45에 끝나므로(훅 호출 제한 900초) 07:05·08:05 실행과 겹치지 않는다.

## 스크립트

```bash
#!/bin/bash
# 매시 5분: 일(D) 주기 지표·뉴스·정책 발표만 다시 수집한다. 예측·진단(LLM 호출)은 하지 않는다.
# 새 값이 들어오면 API 가 다음 화면 조회 때 실데이터 묶음(real)을 다시 만든다. 예측 기록은 건드리지 않는다.
set -u
APP=/opt/macro-intelligence
DB=$APP/data/macro.sqlite3
LOG=/var/log/macro-hourly.log
stamp() { date -Is; }

exec 9>/run/lock/macro-hourly.lock
if ! flock -n 9; then echo "[$(stamp)] skip: 앞선 매시 수집이 아직 돌고 있다" >> "$LOG"; exit 0; fi
# 일일 실행(07:30)이나 화면의 '새로 조회'가 수집 중이면 같은 값을 두 번 받지 않게 건너뛴다
if pgrep -f /usr/local/bin/macro-daily.sh > /dev/null; then echo "[$(stamp)] skip: 일일 실행 중" >> "$LOG"; exit 0; fi
if curl -s -m 5 http://127.0.0.1:8000/v1/refresh/status | grep -q '"running":true'; then
  echo "[$(stamp)] skip: 새로 조회 실행 중" >> "$LOG"; exit 0
fi

# 서비스 계정으로, 서비스와 같은 환경 파일을 읽어 실행한다. 한 단계는 최대 10분.
# AIRBYTE_CONNECTION_ID 는 지워 둔다(매시 수집이 과금되는 동기화를 깨우지 않게).
run() {
  sudo -u macro bash -c "cd $APP && set -a && . ./.env && set +a && unset AIRBYTE_CONNECTION_ID && \
    PYTHONPATH=$APP timeout 600 .venv/bin/python -m $*" 2>&1
}

echo "[$(stamp)] run" >> "$LOG"
# 지표: 실패한 줄, 새 값이 들어온 줄, 마지막 요약 줄만 남긴다(로그가 불어나지 않게)
run macro.collect --cycle D --days 7 --db "$DB" | grep -E 'FAIL|added=[1-9]|^완료' >> "$LOG"
run macro.newsfeed --days 3 --db "$DB" | head -n 1 | sed 's/^/news: /' >> "$LOG"
run macro.policyfeed --db "$DB" | tail -n 1 | sed 's/^/policy: /' >> "$LOG"
echo "[$(stamp)] done" >> "$LOG"
```

스크립트에는 비밀값이 없다. 환경 파일(`/opt/macro-intelligence/.env`)은 셸이 읽기만 하고 내용을 출력하지 않는다. 파일 권한은 `700 root`다.

로그 회전: `/etc/logrotate.d/macro-hourly` (월 1회, 6개 보관, 압축).

## Output

- 새 관측값: `observations` 표에 오늘 날짜 vintage로 추가된다(값이 같으면 추가하지 않는다).
- 새 뉴스·정책 발표: `news_items`, `policy_items` 표.
- 로그 `/var/log/macro-hourly.log`. 2026-11-29 수동 실행:

```text
[2026-11-29T19:20:27+09:00] run
FAIL GDELT_TARIFF_VOL       rows=0     added=0     last=None 요청 실패(HTTP 429)
완료: 39/40 성공, 실패 ['GDELT_TARIFF_VOL']
news: 수집 38건, 신규 5건, 실패 0건
policy: 받음 55건, 새로 저장 0건
[2026-11-29T19:20:46+09:00] done
```

- 한 번 실행에 19~24초 걸렸다. cron과 같은 최소 환경(`env -i PATH=/usr/bin:/bin`)으로도 한 번 돌려 같은 결과를 확인했다.
- 실패는 종료 코드로 알리지 않는다(항상 0). 지표 하나가 실패해도 나머지는 계속 수집하고, 실패한 지표는 로그의 `FAIL` 줄로 남는다.

## 외부 API 요청 수

한 번 실행에 약 45건, 하루 약 1,080건이다.

| 출처 | 한 번 실행 | 비고 |
| --- | --- | --- |
| 한국은행 ECOS(sample 키) | 11 | 일 주기 지표 11개. 7일 구간은 10행 이하라 지표당 1건이다(`--days` 없이 14일이면 2건) |
| FRED(`fredgraph.csv`, 키 없음) | 19 | 지표당 1건 |
| 업비트 2, Coinbase 1, Binance 1, CoinGecko 2, ECB 1, 브라질 중앙은행 1, 미 재무부 1, GDELT 1 | 10 | 모두 키 없는 공개 조회 |
| Google 뉴스 RSS | 3 | 질의 3개 |
| 기획재정부·연준 RSS | 2 | |

- 거래소·시세 출처(업비트, Coinbase, Binance, CoinGecko)의 공개 조회 한도는 초·분 단위로 걸린다. 출처당 시간에 1~2건이라 한도에 닿을 규모가 아니다. 다만 각 출처의 현재 한도 수치를 이번에 다시 확인하지는 않았다.
- GDELT는 5초에 1건으로 제한한다(수집기가 6초 간격을 지킨다, `extsources.GDELT_GAP`). 매시 1건이다.
- ECOS sample 키와 FRED `fredgraph.csv`는 호출 횟수 한도가 공개 문서에 없어 확인하지 못했다. ECOS는 매시 수집으로 하루 264건이 늘어난다. 견줄 값으로, 일일 실행 한 번은 ECOS 지표 145개를 지표당 1~2건씩 조회한다. 2026-11-29 수동 실행 2회에서는 ECOS·FRED 지표 30개가 모두 성공했다(실패는 GDELT 1건뿐). 일일 실행은 지표별 결과를 로그에 남기지 않아 같은 확인을 하지 못했다.
- GDELT는 한도 안인데도 HTTP 429를 자주 돌려준다. 2026-11-29 수동 실행 3회에서 모두 429였고, 같은 지표만 따로 조회한 5회 중 4회는 성공했다(구간을 7·10·14일로 바꿔도 차이가 없었다). GDELT 쪽의 간헐적 제한으로 보이며 원인은 확인하지 못했다. 실패하면 그 시각 값만 빠지고 다음 실행이나 일일 실행에서 다시 받는다.

## 한계

- 일 주기 지표라도 원출처가 하루 한 번만 갱신하면 매시 받아도 값은 하루 한 번 바뀐다. 장중 시세가 아니다.
- 최근 7일만 다시 본다. 발표가 7일 넘게 늦는 계열(연준 H.10 환율, 주간 실업수당 청구)은 매시 수집에서 `데이터 없음`으로 지나가고 일일 실행(14일 구간)이 받는다.
- 진행 중인 날의 일봉(업비트·Coinbase·Binance)과 당일 기사 집계(GDELT)는 값이 계속 바뀌어 저장하지 않는다(`collect_one`).
- 예측 확률과 정책 진단은 다음 일일 실행까지 그대로다. 화면의 예측 기준일(`asOf.vintage`)도 바뀌지 않는다.
- 매시 수집과 "지금 새로 조회"가 같은 순간에 같은 값을 넣으려 하면 한쪽은 그 행을 건너뛴다([data.md](data.md)의 `collect_one`). 시작 전에 서로 확인하지만 동시에 시작하는 경우까지 막지는 않는다.
- 실패 알림이 없다. 로그를 직접 봐야 한다.

## 첫 실행에서 생긴 일 (2026-11-29 19:15)

첫 수동 실행에서 FRED 5개 계열(`DXY_BROAD`, `USDJPY`, `USDCNY`, `EURUSD`, `US_JOBLESS_CLAIMS`)의 2020년 이전 과거 값 32,306행이 오늘 날짜 vintage(`2026-11-29`, source `fred`)로 저장됐다.

- 원인: 이 계열들은 발표가 일주일 넘게 늦다. 7일 구간의 시작일이 마지막 관측일보다 뒤가 되자 FRED가 구간을 무시하고 전체 이력을 돌려줬고, `fetch_fred`에 시작일 이전 행을 거르는 조건이 없었다. 일일 실행(14일 구간)에서도 발표가 14일 넘게 밀리면 생길 수 있던 문제다.
- 조치: `fetch_fred`가 요청 구간 밖의 행을 버리게 고쳤다([data.md](data.md) 3절, 테스트 `test_fetch_fred_drops_rows_before_start`). 고친 뒤 실행 2회에서는 새로 들어간 행이 0건이다.
- 남은 것: 들어간 행은 그대로 있다. 관측값 표는 추가 전용(삭제·수정 트리거)이라 지우지 않았다. 값 자체는 FRED의 실제 과거 값이다. 과거 시점 조회(`as_of` < 2026-11-29)에는 보이지 않아 백테스트에는 영향이 없다. 화면 계산은 최근 구간만 쓴다. 들어가기 전(19:14)과 뒤(19:34)의 화면 묶음을 견줘 `markets`·`household`·`stress`가 같은 값임을 확인했다. 달라지는 것은 관측값 행 수(78,159 → 110,467)와 다음 예측 기록의 입력 요약에서 `DXY_BROAD` 행 수(`inputs.DXY_BROAD.n`)다.
- 이 행을 가려내는 조건은 `vintage = '2026-11-29' AND source = 'fred' AND indicator IN ('DXY_BROAD','USDJPY','USDCNY','EURUSD','US_JOBLESS_CLAIMS') AND period < '2020-01-01'`이다. 2026-11-29 운영 DB 읽기 전용 조회(`SELECT indicator, COUNT(*), MIN(period), MAX(period) FROM observations WHERE … GROUP BY indicator`)에서 이 조건의 행은 32,306건(`USDJPY` 11,893, `USDCNY` 9,339, `EURUSD` 4,878, `DXY_BROAD` 3,514, `US_JOBLESS_CLAIMS` 2,682)이었고, 이 다섯 지표에 그날 vintage 로 들어간 다른 행은 없었다. 2026-11-29 이후의 `as_of` 조회로 "그날 실제로 알 수 있던 값"을 다시 만들 때는 이 조건의 행을 빼고 읽어야 한다. 이 행들에는 `revised_fallback` 표시가 없어 source 만으로는 가려지지 않는다.
- 2026-11-29 검수에서 다시 확인했다. 재발 방지 코드와 테스트는 들어가 있고, 삭제는 하지 않았다(사용자 결정 대기).
- 지우려면 사용자 결정이 필요하다. 방법은 둘이다: (1) 서비스를 멈추고 삭제 트리거를 잠시 내린 뒤 위 조건의 행만 지운다, (2) 변경 전 백업(`/var/backups/macro/pre-allgreen.sqlite3`)으로 되돌린 뒤 산업·직업군 지표와 `FED_LOWER`를 다시 백필한다(그 사이의 질의응답 기록·학습 주기 기록이 사라진다).

## 되돌리기

```bash
crontab -l | grep -v macro-hourly.sh | crontab -     # 예약 해제
rm /usr/local/bin/macro-hourly.sh /etc/logrotate.d/macro-hourly
```

## 관련 문서

- 수집기 옵션: [data.md](data.md) 3절
- 일일 실행과 서버 구성: [ncp-vm.md](ncp-vm.md), [ops.md](ops.md)
- 화면 묶음 캐시: [serving.md](serving.md)
