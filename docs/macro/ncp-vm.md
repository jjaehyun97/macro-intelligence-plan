# NCP VM 운영 배포 (2026-11-29)

## 기능(What)

네이버 클라우드 VM(`naver-vm`)에서 백엔드 API를 상시 실행하고, 무료 HTTPS 주소로 웹(Vercel)과 연결한 구성이다. 하루 한 번 수집·예측·백업이 자동으로 돌고, n8n이 매시간 상태를 감시한다. 비용은 0원이다.

## 왜 필요한지(Why)

웹의 "지금 새로 조회" 버튼, 질의응답, 일일 자동 갱신은 수집기가 도는 서버가 있어야 동작한다. 이전에는 운영 사이트가 사람이 내보낸 정적 스냅샷만 읽었다.

## 구성

```
브라우저 ──HTTPS──> Caddy(:443, VM) ──> uvicorn macro.api (127.0.0.1:8000)
                                              │
cron 07:30 ── macro-daily.sh ── POST /v1/hooks/run ─┘ + SQLite 백업
n8n (매시 7분) ── GET /v1/health ── 상태·신선도 확인
```

| 항목 | 값 |
| --- | --- |
| API 주소 | `https://211-233-203-16.sslip.io` (`/v1/health`, `/v1/dashboard/KR`, `/v1/refresh` 등) |
| 인증서 | Caddy가 Let's Encrypt에서 자동 발급·갱신. VM의 80 포트를 다른 서비스가 써서 443 포트(TLS-ALPN) 방식만 쓴다 |
| 무료 주소 | `sslip.io`: 주소 안의 IP로 그대로 해석되는 무료 DNS. 도메인을 사지 않아도 인증서를 받을 수 있다 |
| 서비스 | `macro-api.service`, `caddy.service` (systemd, 부팅 시 자동 시작, 실패 시 5초 뒤 재시작) |
| 코드 위치·실행 계정 | `/opt/macro-intelligence/`, 전용 계정 `macro`(로그인 불가). 유닛에 `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`를 걸어 이 폴더 밖에는 쓰지 못한다(2026-11-29, 이전에는 root로 `/root/workspace`에서 실행) |
| 설정 파일 | `/etc/caddy/Caddyfile`, `/etc/macro/macro.env`(권한 600: CORS 허용 출처, 새로 조회 간격, 실행 훅 시크릿) |
| 비밀값 | `/opt/macro-intelligence/.env`(권한 600). uvicorn `--env-file`로 읽는다. `macro.env`에 같은 이름이 있으면 `macro.env`가 우선한다 |
| 일일 실행 | `crontab` `30 7 * * *` → `/usr/local/bin/macro-daily.sh`: 실행 훅 호출(수집 → 예측 → 진단 → 자기개선 주기 → 도구 동기화), DB 백업(`/var/backups/macro/`, 14일 보관), 로그 `/var/log/macro-daily.log` |
| 매시 수집 | `crontab` `5 * * * *` → `/usr/local/bin/macro-hourly.sh`: 일 주기 지표·뉴스·정책 발표만 다시 수집(LLM 호출 없음), 로그 `/var/log/macro-hourly.log`. 설명과 스크립트 사본은 [ops-hourly.md](ops-hourly.md) (2026-11-29) |
| 변경 전 백업 | `/var/backups/macro/pre-allgreen.sqlite3`(2026-11-29 19:11, 새 묶음 반영 직전의 DB), `pre-allgreen-code/`(그때의 코드), `pre-allgreen-crontab.txt` |
| 감시 | n8n 워크플로 "Macro Intelligence - API heartbeat"(정의: `macro/ops/n8n_heartbeat.json`). 상태가 `ok`가 아니거나 최신 vintage가 2.5일보다 오래되면 실행이 실패로 기록된다 |
| 웹 연결 | Vercel 환경변수 `VITE_API_BASE`(Production). 서버에 실패하면 웹은 정적 스냅샷으로 넘어간다 |
| 접속 IP | uvicorn `--proxy-headers --forwarded-allow-ips 127.0.0.1`. Caddy 뒤에서도 요청 제한이 사용자 IP별로 걸린다 |

## 확인한 것 (Output)

- 외부에서 `/v1/health` 200, 인증서 발급 로그 확인.
- CORS: 운영 사이트 출처에만 `Access-Control-Allow-Origin`이 붙고, 다른 출처에는 붙지 않는다.
- `POST /v1/refresh`: 바로 응답하고(1초) 실행은 백그라운드로 돈다. `GET /v1/refresh/status`로 끝났는지 확인한다. LLM 경로 전체 실행은 에이전트 호출을 동시에 보내 258초에서 약 90~110초로 줄었다.
- `macro-daily.sh` 수동 실행: 예측 생성, 백업 파일 생성.
- n8n 워크플로 생성·활성화(API 응답 `active: true`). 첫 실행 결과는 다음 정시 이후에 n8n 실행 목록에서 확인한다.
- 운영 사이트 번들에 API 주소 포함, 운영 대상 E2E 7건 통과.

## 남은 일과 한계

0. **웹 터미널(3000 포트) 노출(미조치)**: VM에 이전부터 `ttyd`가 root 셸을 HTTP(암호화 없음) + 비밀번호로 인터넷에 열어 두고 있다(`herdr-entry.sh`, 2026-11-06 시작). 이 프로젝트가 만든 것이 아니고 다른 도구의 접속 통로일 수 있어 건드리지 않았다. 쓰지 않으면 종료하거나 ACG에서 3000 포트를 막는다. 80 포트의 로그인 페이지도 같은 계열로 보인다.

1. **비밀값(2026-11-29 02:26 전달 완료)**: 로컬 `.env`를 VM에 복사했다. LLM 경로(`signal_source: llm`)와 Google 검색 그라운딩(`grounding_status: ok`)이 동작한다. 그라운딩 값은 `.env`의 `VERTEX_GROUNDING_BRIDGE_URL`·`INTERNAL_GROUNDING_SECRET`을 `/etc/macro/macro.env`의 `MACRO_GROUNDING_URL`·`MACRO_GROUNDING_SECRET`으로 옮겨 연결했다. VM의 `.env`에는 서버가 쓰는 LLM 관련 3개 값만 남기고 다른 도구의 키 32개는 지웠다. 남은 점: ECOS·FRED 키가 없어 ECOS는 샘플 키로 수집한다.
2. **경보 채널**: n8n 감시는 실패를 기록만 한다. Discord·메일 등 알림 채널을 정하면 실패 분기에 노드를 추가한다.
3. **백업 위치**: 같은 VM 디스크에 보관한다. 디스크가 사라지면 백업도 사라진다. 객체 스토리지는 유료라 넣지 않았다.
4. **sslip.io 의존**: 무료 외부 DNS 서비스에 의존한다. 서비스가 멈추면 주소 해석이 안 된다. 그때는 도메인을 붙이거나 Cloudflare Tunnel로 옮긴다.
5. **Grafana·Superset**: 두 도구 모두 이 API(HTTP JSON)를 직접 읽을 데이터소스가 없다. 연결하려면 VM에 Prometheus 또는 Postgres를 추가해야 한다(미결정).

## 다시 설치할 때

1. Caddy 바이너리(GitHub 릴리스, 체크섬 확인)를 `/usr/local/bin/caddy`에 둔다.
2. 위 표의 설정 파일과 systemd 유닛을 만들고 `systemctl enable --now macro-api caddy`.
3. ACG 인바운드에 TCP 443이 열려 있어야 한다(이번에는 이미 열려 있었다).

## 그라운딩 계획 점검

"NCP에 올리고 Google 검색 그라운딩만 가져다 쓰기"는 그대로 진행할 수 있다.

- 수치는 ECOS·FRED에서, 뉴스는 RSS에서 받는다. 그라운딩은 질의응답 보강에만 쓰고 모형 확률에는 쓰지 않는다.
- 그라운딩은 Vercel 함수(`api/grounding.ts`)가 WIF로 Vertex AI를 부르고, NCP 서버는 공유 시크릿으로 그 함수를 부른다. NCP에 GCP 키를 둘 필요가 없다.
- 확인하지 못한 것: 그라운딩 결과의 저장 범위(Google 약관), 현재 단가. 일일 상한 `MACRO_GROUNDING_DAILY`(기본 100)가 걸려 있다.
- Google 뉴스 RSS는 상업적 이용 조건이 분명하지 않다. 정식 서비스로 가면 네이버 뉴스 검색 API로 바꾸는 것이 안전하다.

## 관련 문서

- 구조: [`../ncp-vertex-grounding-architecture.md`](../ncp-vertex-grounding-architecture.md)
- API·환경변수: [`serving.md`](serving.md)
- 웹 데이터 연결: [`../macro-intelligence-demo/live-data.md`](../macro-intelligence-demo/live-data.md)
