# 작업 기록: 정산 보고서 및 증빙 스냅샷 대외 제출용 문구 정제·가드레일 반영

- **작업 일시**: 2026-11-25 06:36 (KST)
- **수정 파일**:
  - `정산신청/generate_snapshots.py` (민감/내부 명칭 제거 및 `validate_no_forbidden_terms` 추가)
  - `정산신청/generate_daily_reports.py` (문구 정제, `validate_report_sanitization` 가드레일 및 PDF 뷰어 잠금 시 `_수정본.pdf` 우회 저장 로직 추가)
  - `정산신청/정리/{1118,1122,1123,1124}/증빙사진/*.png` 및 각 일자별 DOCX·PDF

---

## 1. 목표 및 사용자 요청 프롬프트

- **목표**: 보고서 본문 및 증빙 스냅샷에서 외부 제출 시 노출을 피하고 싶은 내부/개인 프로젝트명(`court`, `my-project-crypto`, `AWS credit I want`, `Daglo`)을 모두 제거하고, 향후 일괄 생성기 실행 시에도 동일 기준이 자동 강제되도록 가드레일을 추가한다.
- **사용자 프롬프트 원문**:
  > 음 다 좋은데, 그1123 보고서에  GCP 괄호 안에(court)라고 써져 있는 부분이나, my-project-crypto 부분들은 빼줄 수 있어? 약간 보여주기 민망해서 그래. 마찬가지로, 증빙사진에 스냅샷 한 부분들도 my-project-crypto 이거 써져있는데 이것도 잘 골라서 뺴줬으면 좋겠어. 그리고 1118 보고서에는 보조지원도구 (Daglo 등)이라고 써져있는데 Daglo 등 이 말도 개인적으로 뺴줬으면 좋겠고, 그 증빙사진에 workspace: AWS credit I want 이렇게 써져있는데, 이것도 빼서 다시 첨부해줬으면 좋겠어. 한 번 다시 해서 만들어주고, 내 취향 파악해서 보고서 일괄 생성기에도 이런 디테일한 부분들 잘 반영할 수 있게끔 고쳐줘

---

## 2. STEP별 작업 내용

1. **스냅샷·보고서 본문 정제**:
   - `1118`: `Workspace: AWS credit I want` → `Macro Intelligence — aitestbed Integration`, 터미널 경로 `PS ~\macro-intelligence>`, 본문 `보조 지원도구(Daglo 등)` 제거.
   - `1123`: `(court)`, `(court1)` → `선행 GCP WIF 연동 이력` / `(기존 프로젝트)`, `my-project-crypto-496705` → `Google Cloud Project` / `<GCP_PROJECT_ID> (Vertex AI Enabled)` / `GCP Vertex AI`로 정제.
2. **생성기 가드레일 및 PDF 잠금 우회 추가**:
   - `FORBIDDEN_TERMS = ["court", "my-project-crypto", "aws credit i want", "daglo"]` 사전 차단 함수 탑재.
   - 기존 PDF가 뷰어로 열려 있을 때 `PermissionError`를 감지해 `_수정본.pdf`로 안전하게 내보내도록 보완.
3. **재생성 및 검증**:
   - 스냅샷 12장 및 DOCX 4종/PDF 4종 재생성 후 PyMuPDF로 전수 검사(`4 pages`, `clean=True` 통과).
