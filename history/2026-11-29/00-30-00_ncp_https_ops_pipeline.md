## 세션 1 - NCP VM 운영 배포(무료 HTTPS), 일일 파이프라인, 개발지원도구 연결

### 요청(Prompt)
- HTTPS를 도메인으로 하는 것과 Vercel 중계의 차이 질문 → "유료는 안 돼. 무료인 방식에서 최선을 다해 봐."
- "NCP 연동과 그라운딩 계획 진행해 보고 다 끝나면 알려줘. 파이프라인도 전부 갖춰져 있어야 해. 개발지원도구들도 프로젝트에 맞게 연결·활성화."

### 결과(Result)
- VM: Caddy(무료 인증서, `sslip.io` 주소) + `macro-api`/`caddy` systemd 상시 실행, `/etc/macro/macro.env`, 일일 cron(`macro-daily.sh`: 실행 훅 + DB 백업 14일).
- 웹: Vercel `VITE_API_BASE` 설정 후 재배포. 새로 조회 대기 240초(커밋 `c8f76d4`), E2E 2건 조정(커밋 `000a525`). 운영 E2E 7건 통과.
- n8n: 감시 워크플로 생성·활성화(`macro/ops/n8n_heartbeat.json`).
- 문서: `docs/macro/ncp-vm.md` 전면 갱신, `docs/macro-intelligence-demo/live-data.md` 한 줄 추가.

### STEP별 진행
1. VM 포트 확인: 80(다른 서비스), 3000(ttyd) 사용 중, 443 비어 있음, firewalld 꺼짐.
2. ACG 조회 시도: 로컬 ncloud 계정에는 서버가 없고, VM의 ncloud도 0건. 메타데이터 조회는 권한 검사에서 막혀 그만뒀다. 나중에 외부 접속으로 443이 열려 있음을 확인했다.
3. Caddy 2.8.4를 체크섬 확인 후 설치. 80을 못 쓰므로 HTTP 챌린지를 끄고 443(TLS-ALPN)으로만 인증서를 받게 했다.
4. API를 systemd로 등록. Caddy 뒤에서 모든 요청이 127.0.0.1로 보이는 문제를 `--proxy-headers`로 해결.
5. 외부에서 health·CORS·refresh 확인. refresh가 143초 걸려 웹 대기 90초로는 부족 → 240초로 변경.
6. `.env`를 systemd `EnvironmentFile`로 읽으면 줄 끝 주석이 값에 섞이므로 uvicorn `--env-file`로 바꿨다.
7. 7개 도구 점검 스크립트 실행: 모두 접속 가능, 그러나 n8n·Grafana·Superset은 프로젝트용 설정이 0개.
8. n8n에 감시 워크플로 생성·활성화. Grafana(HTTP JSON 데이터소스 없음)·Superset(연결 DB 없음)은 새 구성요소가 필요해 보류.
9. Vercel 환경변수 설정, 재배포, 번들에 API 주소 포함 확인, 운영 E2E.
10. 일일 스크립트를 수동 실행해 예측·백업 확인, cron 등록.

### 시행착오
- 체크섬 검사: 내려받은 파일 이름이 체크섬 목록과 달라 실패 → 원래 이름으로 바꿔 통과.
- 운영 E2E 2건 실패: ① 예시 데이터 시험이 스냅샷만 막아 API에서 데이터가 들어옴 ② 새로 조회 시험이 5초만 기다림(실제 22초). 둘 다 테스트 가정 문제라 테스트를 고쳤다.
- `.env`는 존재 여부 확인조차 설정에서 막혀 있다. VM 전달은 사용자가 직접 해야 한다.

### 배운 점 / 설명
- **도메인 없이 HTTPS 받기**: `sslip.io`는 `1-2-3-4.sslip.io`를 IP `1.2.3.4`로 해석해 주는 무료 DNS다. Let's Encrypt는 DNS 이름만 있으면 인증서를 내주므로 도메인을 사지 않아도 된다.
- **ACME 챌린지 종류**: HTTP-01은 80 포트, TLS-ALPN-01은 443 포트로 소유를 증명한다. 80을 다른 서비스가 쓰면 TLS-ALPN만 켜면 된다.
- **리버스 프록시 뒤의 클라이언트 IP**: 프록시 뒤에서는 앱이 보는 접속 IP가 전부 프록시 IP다. IP별 요청 제한이 하나로 합쳐지므로 `X-Forwarded-For`를 신뢰할 프록시를 지정해야 한다.
- **스케줄러는 하나만**: cron과 n8n이 둘 다 수집을 돌리면 두 번 실행된다. 실행은 cron, 감시는 n8n으로 책임을 나눴다.
