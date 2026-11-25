# 작업 기록: Macro Intelligence 데모 웹 기준일자 수정(11/5 -> 11/25) 및 Vercel 재배포

- **작업 일시**: 2026-11-25 06:46 (KST)
- **수정 파일**: `macro-intelligence-demo/src/data/mock.ts`
- **대상 URL**: `https://macro-intelligence-demo.vercel.app/`

---

## 1. 목표 및 사용자 요청 프롬프트

- **목표**: `macro-intelligence-demo` 웹페이지의 기준일자(`AS_OF`)를 기존 `2026-11-05`에서 오늘 날짜인 `2026-11-25`로 최신화하고, 테스트·빌드 검증 후 Vercel 프로덕션에 재배포한다.
- **사용자 프롬프트 원문**:
  > 그리고 그 macro intelligence demo 일자 오늘 날짜로 해서 최신으로 바꿔주고 버셀에 다시 배포해봐

---

## 2. STEP별 작업 내용

1. **기준일자 상수(`AS_OF`) 수정**:
   - `macro-intelligence-demo/src/data/mock.ts` L34~38:
     - `generatedAt`: `'2026-11-05 16:00 KST'` → `'2026-11-25 06:00 KST'`
     - `vintage`: `'2026-11-04'` → `'2026-11-24'`
     - `runId`: `'run_20261105_1500'` → `'run_20261125_0600'`
2. **테스트 및 프로덕션 빌드 검증**:
   - `npx vitest run`: 15개 테스트 파일, 394개 테스트 100% 통과.
   - `npm run build` (`tsc --noEmit && vite build`): 56개 모듈 정상 빌드.
3. **Vercel 프로덕션 재배포 및 실서버 검증**:
   - `npx vercel deploy --prod --yes` 실행 → `https://macro-intelligence-demo.vercel.app` 별칭 동기화 완료.
   - 실서버 JS 번들(`index-Cph0gqWL.js`) HTTP 검증으로 `2026-11-25` 및 `run_20261125_0600` 반영 확인.
