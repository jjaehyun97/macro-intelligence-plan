# NCP VM 연동 상태 (2026-11-28)

## 기능(What)

네이버 클라우드 VM(`naver-vm`)에서 백엔드가 실제로 도는지 확인한 결과와, 운영 배포까지 남은 일을 정리한다.

## 왜 필요한지(Why)

웹의 "지금 새로 조회" 버튼, 질의응답, 일일 자동 갱신은 모두 수집기가 도는 서버가 있어야 동작한다. 지금 운영 사이트는 정적 스냅샷만 읽는다.

## 확인한 것 (Output)

| 항목 | 결과 |
| --- | --- |
| 접속 | `ssh naver-vm` 정상. Git Bash의 ssh는 별칭을 찾지 못해 `C:\Windows\System32\OpenSSH\ssh.exe`를 쓴다 |
| 환경 | Rocky Linux 8.8, Python 3.11.2, Docker, Git. 디스크 93GB 여유, 메모리 13GB 여유 |
| 코드 위치 | `/root/workspace/macro-intelligence/` (`macro/`, `data/macro.sqlite3`, `data/backtest/`, `.venv/`) |
| 테스트 | VM에서 `pytest` 458건 통과 |
| API 기동 | `uvicorn macro.api:app`을 `127.0.0.1:8000`에 띄워 `/v1/health`(`status: ok`), `/v1/dashboard/KR` 응답 확인 후 종료 |
| 이미 쓰는 포트 | 80(다른 서비스), 3000(웹 터미널 `ttyd`), 22 |

- `.env`와 API 키는 VM에 올리지 않았다. 그래서 VM에서는 아직 수집(ECOS 키 필요)과 LLM 경로가 돌지 않는다.
- API는 외부에 열지 않았고, 상시 실행으로 등록하지도 않았다.

## 남은 일

1. **비밀값 전달**: ECOS·FRED·LLM 키를 VM의 환경 파일(권한 600)에 둔다. 저장소에는 넣지 않는다.
2. **상시 실행**: `systemd` 서비스로 등록한다(재부팅 후 자동 시작, 로그 보관).
3. **HTTPS**: 웹(Vercel)은 `https`라서 `http` API를 직접 부를 수 없다. 둘 중 하나가 필요하다.
   - 도메인 + 인증서(예: Caddy 또는 Nginx + Let's Encrypt). 80 포트를 다른 서비스가 쓰고 있어 조정이 필요하다.
   - Vercel 함수가 VM으로 중계(지금의 `api/grounding.ts`와 같은 방식). 도메인 없이 가능하지만 VM 포트 하나를 ACG에서 Vercel 쪽으로 열어야 한다.
4. **ACG(방화벽)**: 필요한 포트만 연다.
5. **웹 연결**: Vercel 환경변수 `VITE_API_BASE`, 서버의 `MACRO_CORS_ORIGINS`.
6. **일일 실행**: `cron` 또는 n8n으로 `POST /v1/hooks/run`(시크릿 필요)을 하루 한 번 부른다.
7. **백업**: SQLite 파일을 주기적으로 객체 스토리지에 올린다.
8. **관제**: Grafana·n8n 알림(tasks 11.4n).

## "NCP에 올리고 Google 검색 그라운딩만 가져다 쓰기" 계획 점검

진행해도 된다. 지금 구조가 이미 그 형태다.

- 수치(금리·물가 등)는 ECOS·FRED 등에서 직접 받는다. Google에 의존하지 않는다.
- 뉴스 목록과 전문가 설문은 뉴스 RSS에서 받는다. 그라운딩을 쓰지 않는다.
- 그라운딩은 질의응답의 "웹 검색으로 보강"에만 쓰고, 모형 확률의 근거로 쓰지 않는다. 꺼져 있어도 나머지는 동작한다.

확인이 필요한 점:

- **인증**: 지금은 Vercel 함수(`api/grounding.ts`)가 Vertex AI를 부르고, 서버는 공유 시크릿으로 그 함수를 부른다. NCP에서 Vertex를 직접 부르려면 서비스 계정 키 또는 WIF 설정이 추가로 필요하다. 지금 방식을 유지하면 추가 작업이 없다.
- **이용 조건**: 검색 제안 위젯을 고치지 않고 보여 줘야 한다(구현됨). 그라운딩 결과를 저장·재사용할 수 있는 범위는 Google 약관을 직접 확인해야 한다. 이 문서에서는 확인하지 못했다.
- **비용**: 그라운딩은 호출당 과금이다. 일일 상한(`MACRO_GROUNDING_DAILY`, 기본 100)이 걸려 있다. 현재 단가는 확인하지 못했다.
- **뉴스 RSS**: Google 뉴스 RSS는 키가 필요 없지만 상업적 이용 조건이 분명하지 않다. 정식 서비스로 가면 네이버 뉴스 검색 API(키 발급 필요)로 바꾸는 것이 안전하다. `newsfeed.fetch`만 바꾸면 된다.

## 관련 문서

- 구조: [`../ncp-vertex-grounding-architecture.md`](../ncp-vertex-grounding-architecture.md)
- API·환경변수: [`serving.md`](serving.md)
- ncloud CLI 설정: [`../ncloud-cli-setup.md`](../ncloud-cli-setup.md)
