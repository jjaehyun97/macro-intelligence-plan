# 작업 기록: 리포트 생성기·출력 검증·질의응답 API와 웹 연결 마무리

- **작업 일시**: 2026-11-25 저녁 (KST)
- **대상**
  - 백엔드: `macro/report.py`(신규), `macro/api.py`, `macro/tests/test_macro_report.py`(신규)
  - 웹 `macro-intelligence-demo/src/`: `lib/askApi.ts`(신규), `lib/apiKey.ts`, `lib/liveData.ts`, `components/Ask.tsx`, `components/ApiKeyModal.tsx`, `App.tsx`, `styles.css`, 테스트 3개(`askApi.test.ts`·`apiKey.test.ts` 신규, `liveData.test.ts` 보강)
  - 문서: `docs/macro/report.md`(신규), `docs/macro/serving.md`, `docs/macro-intelligence-demo/live-data.md`, `.kiro/specs/macro-intelligence/tasks.md`

## 1. 요청(Prompt)

> 응 그래 일단 다 해봐

직전에 권한 순서: 리포트 생성기(8.1)와 웹 연결 마무리(9.x)를 먼저 진행.

## 2. 결과(Result)

- **8.1 완료**: 결정론적 리포트, 출력 검증기(근거 없는 수치·투자 권유 차단), 면책 고지. `GET /v1/reports/latest`.
- **`POST /v1/ask` 추가**: 질문을 분류해 예측 기록과 의결문 검색만으로 답한다. LLM 미사용. IP당 분당 10회 별도 한도.
- **9.2, 9.3 완료**: 실데이터 로딩·실패 안내 줄, 시뮬레이터는 이미 실데이터 시나리오를 쓰고 있음을 확인.
- **9.4 부분**: 질의응답 탭을 `/v1/ask`에 연결(한국·한국어·API 주소가 있을 때). Grounding 검색 제안 위젯은 미구현.
- **9.7 부분**: API 키 저장을 `sessionStorage`로 전환, 예전 `localStorage` 평문 키 삭제.
- **9.6 미착수**: Playwright가 설치돼 있지 않다. 패키지와 브라우저 내려받기가 필요해 진행하지 않았다.
- 테스트: 백엔드 356건, 웹 506건 통과. 타입 검사 통과.
- 커밋·배포는 하지 않았다.

## 3. STEP별 진행

1. 실제 스냅샷 2호로 리포트를 만들어 보며 `report.py` 작성.
2. API에 두 경로 추가, 테스트 50건 작성.
3. 웹: `askApi.ts`(응답 검증 포함) → `Ask.tsx` 연결 → `liveData.ts` 상태 → `apiKey.ts` 저장소 전환.
4. 문서와 `tasks.md` 갱신.

## 4. 시행착오

- 리포트의 "유의할 점"에 Crisis 조건의 내부 키(`vix_ge_30_last_5d`)를 그대로 넣었더니, 방금 만든 출력 검증기가 "근거 없는 수치: 30"으로 잡았다. 검증기가 제 역할을 한 것이다. 내부 키를 한국어 설명("VIX 급등")으로 바꿨다.
- 문서 검색 결과의 필드 이름을 `date`·`url`로 잘못 썼다(실제는 `doc_date`·`source_url`). 테스트를 쓰기 전에 고쳤다.
- `jsdom`이 설치돼 있지 않아 `// @vitest-environment jsdom` 테스트가 실행되지 않았다. 의존성을 추가하지 않고 `vi.stubGlobal('window', …)`로 최소 Storage 대역을 만들어 해결했다.
- 영어 안내 문구에 `tab's`를 넣어 작은따옴표 문자열이 깨졌다. 타입 검사에서 바로 드러나 표현을 바꿨다.

## 5. 배운 점 / 설명

- **검증기는 자기 출력에도 적용한다.** LLM 출력만 검사하면 템플릿으로 만든 문장의 실수는 그대로 나간다. 같은 검증을 통과시키면 내부 식별자 노출 같은 실수도 걸린다.
- **질문을 LLM에 넣지 않으면 프롬프트 주입이 성립하지 않는다.** 답변 범위는 좁아지지만, 금융 정보에서는 "지어낼 수 없음"이 더 중요하다. 나중에 LLM 답변을 붙이더라도 지금의 결정론적 답을 대체 경로로 남길 수 있다.
- **외부 응답은 화면에 그리기 전에 모양을 검사한다.** 자기 백엔드라도 링크는 `https`만, 길이는 상한으로 자른다. React가 텍스트를 이스케이프해 주지만 `href`의 `javascript:`는 막아 주지 않는다.
