## 세션 - ncloud CLI를 Claude Code에서 쓰도록 설정

### 요청(Prompt)
`C:\ncloud-cli\bin\ncloud.cmd`에 설치된 ncloud CLI를 Claude에서 자유롭게 쓸 수 있게 세팅.

### 결과(Result)
- `~/.claude/settings.json`: `permissions.allow`에 ncloud(Bash/PowerShell) 추가, 파괴적 액션(`delete*`/`terminate*`/`remove*`/`stop*`)은 `permissions.ask`로 분리.
- `~/bin/ncloud`: Git Bash용 래퍼 스크립트 생성.
- `docs/ncloud-cli-setup.md`: 설정 문서 작성.

### STEP별 진행
1. 전역 설정, PATH, 인증 정보 존재 여부 확인 — PATH에 `/c/ncloud-cli/bin` 있음, `configure`·환경변수 존재.
2. PowerShell에서 `ncloud server getRegionList` 실행 → `Forbidden.`. `ncloud vserver getRegionList`는 정상(KR/SGN/JPN).
3. Git Bash에서는 `ncloud.cmd`만 인식되어 `~/bin/ncloud` 래퍼 추가 후 `ncloud` 호출 확인.
4. 권한 규칙 추가 후 `node`로 JSON 유효성 확인.

### 시행착오
- Classic API 호출이 `Forbidden.` — 인증 문제가 아니라 VPC 전용 계정이라 Classic API를 쓸 수 없는 것으로 판단, VPC API로 확인.

### 배운 점 / 설명
- Claude Code 권한 규칙은 `allow`보다 `ask`가 우선 적용되어, "전체 허용 + 일부 확인" 구성을 만들 수 있다.
- Git Bash는 Windows `PATHEXT`를 따르지 않아 `.cmd` 파일을 확장자 없이 찾지 못한다. 셸 래퍼로 해결한다.

## 세션 2 - ncloud 권한 전면 허용 / 크레딧 확인 / colab CLI 연동

### 요청(Prompt)
1. ncloud 확인 규칙 제거(완전 허용). 2. ncloud 크레딧 30만 원 확인. 3. colab CLI 연동 확인 및 제미나이 지침대로 세팅.

### 결과(Result)
- `~/.claude/settings.json`의 ncloud `ask` 규칙 제거, `docs/ncloud-cli-setup.md` 갱신.
- 크레딧: Billing API `getDemandCostList`(2026-09~11) 사용·차감액 모두 0원. 잔액 조회 API는 없어 콘솔 확인 필요.
- `~/.gemini/config/skills/colab-operator/SKILL.md`를 `~/.claude/skills/colab-operator/`로 복사.
- `colab --auth=adc whoami`/`sessions`/`usage` 정상(잔액 0.00 compute units).

### 시행착오
- `colab`(기본 oauth2)은 인증 코드 입력을 요구해 에이전트·`!` 실행 모두 `Aborted.` → 지침대로 `--auth=adc`(gcloud ADC)로 전환해 해결.
- ADC 토큰에 `colaboratory` 스코프가 없음. 조회 명령은 되지만 `colab new` 등은 실패할 수 있음.

### 배운 점 / 설명
- 터미널 입력(코드 붙여넣기)이 필요한 OAuth 흐름은 에이전트 셸에서 쓸 수 없다. 이미 로그인된 gcloud ADC를 재사용하면 비대화식으로 인증할 수 있다.
