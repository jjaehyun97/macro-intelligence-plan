# ncloud CLI — Claude Code 사용 설정

## 기능(What)

Claude Code가 네이버 클라우드 CLI(`C:\ncloud-cli\bin\ncloud.cmd`)를 권한 프롬프트 없이 호출하도록 설정한 내용이다.

- `~/.claude/settings.json`의 `permissions.allow`에 `Bash(ncloud *)`, `Bash(ncloud.cmd *)`, `PowerShell(ncloud *)`, `PowerShell(ncloud.cmd *)`를 추가했다.
- 사용자 요청으로 삭제·중지 액션도 포함해 모든 ncloud 명령을 확인 없이 실행한다. (처음에는 `delete*`/`terminate*`/`remove*`/`stop*`을 `permissions.ask`에 두었다가 제거)
- Git Bash에서는 `.cmd` 확장자 없이 `ncloud`를 찾지 못하므로 `~/bin/ncloud` 래퍼 스크립트를 두어 `ncloud.cmd`로 넘긴다.

## 왜 필요한지(Why)

허용 규칙이 없으면 ncloud 호출마다 권한 프롬프트가 떠서 조회 작업이 끊긴다. 전부 허용했으므로 서버 삭제 같은 되돌릴 수 없는 작업도 확인 없이 실행된다는 점에 유의한다.

## Output

- 인증은 `~/.ncloud/configure`와 환경변수 `NCLOUD_ACCESS_KEY_ID`, `NCLOUD_SECRET_ACCESS_KEY`를 쓴다. Claude는 `~/.ncloud/**`를 읽을 수 없다(`permissions.deny`).
- 이 계정은 VPC 전용이다. Classic API(`ncloud server ...`)는 `Forbidden.`을 반환하므로 `ncloud vserver ...` 등 VPC API를 쓴다.

```bash
ncloud vserver getRegionList
# → {"getRegionListResponse": {"totalRows": 3, "regionList": [KR, SGN, JPN]}}
```
