# 배포 (Vercel)

## 기능 (What)

`macro-intelligence-demo`를 Vercel 정적 사이트로 배포합니다. Vercel이 Vite 프로젝트를 자동 인식해 `npm run build`를 실행하고 `dist/`를 서비스합니다. 별도 `vercel.json`은 없습니다.

- 공개 URL: https://macro-intelligence-demo.vercel.app
- Vercel 프로젝트: `jaes-projects-c1a03e94/macro-intelligence-demo`
- GitHub 저장소(비공개): https://github.com/jjaehyun97/macro-intelligence-demo (기본 브랜치 `main`). Vercel 프로젝트에 연결되어 있어, 정상 연동이면 `main`에 push할 때 프로덕션 배포가 자동으로 만들어집니다. 연결 후 아직 push로 배포가 생기는지는 확인하지 않았습니다.
- 탭 바로가기 예: https://macro-intelligence-demo.vercel.app/#simulator

## 왜 필요한지 (Why)

멘토와 주변 사람이 설치 없이 링크로 데모를 보게 하려고 배포합니다.

## Output

- 프로덕션 별칭 URL(`macro-intelligence-demo.vercel.app`)은 로그인 없이 열립니다.
- 배포마다 생기는 고유 URL(`macro-intelligence-demo-<id>-jaes-projects-....vercel.app`)은 Vercel Authentication이 걸려 있어 다른 사람은 열 수 없습니다. 공유는 별칭 URL로 합니다.
- `vercel deploy`가 로컬에 `.vercel/`(프로젝트 연결 정보)을 만들고 `.gitignore`에 추가합니다. 이 폴더는 저장소에 올리지 않습니다.

## 다시 배포하는 방법

1. `cd macro-intelligence-demo`
2. `npm test`와 `npm run build`가 통과하는지 확인합니다.
3. `vercel deploy --prod --yes`
4. 로그인이 풀려 있으면 `vercel login`을 먼저 실행하고 브라우저에서 기기 코드를 승인합니다.

## 주의

- 데모에는 API 키·개인정보가 없습니다. 실제 API를 연결할 때는 키를 프론트엔드에 넣지 말고 백엔드(AWS)에 둡니다.
- `index.html`의 `noindex`로 검색엔진 노출을 막았지만, 링크를 아는 사람은 누구나 볼 수 있습니다.
- 내리려면 Vercel 대시보드에서 프로젝트를 삭제하거나 `vercel remove macro-intelligence-demo`를 실행합니다.
