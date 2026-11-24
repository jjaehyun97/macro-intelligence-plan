# macro 패키지 — Live 예측 스냅샷 (tasks 0.1)

`macro/`는 Macro Intelligence 백엔드 패키지다. 지금은 tasks.md 0.1 "금통위 T-1 전향적 예측 스냅샷 동결"에 필요한 최소 경로만 들어 있고, 이후 작업(수집기·백테스트·API)에서 확장한다.

## 왜 필요한가

LLM은 과거 금리 결정을 이미 학습했기 때문에 백테스트 성적만으로는 신뢰를 주기 어렵다. 결정 **전에** 만든 예측을 시각·입력 해시와 함께 고쳐 쓸 수 없게 남겨야 전향적 성적(Live Track Record)이 된다(요구사항 8.3, 13.3, 13.4). 금통위는 12월에 열리지 않으므로 2026-11-26 회의가 마감(12/12) 전 마지막 기회다.

## 실행

```bash
python -m macro.live_snapshot --meeting-date 2026-11-26 --dry-run   # 저장하지 않고 결과만 확인
python -m macro.live_snapshot --meeting-date 2026-11-26             # 동결 저장
python -m macro.live_snapshot --meeting-date 2026-11-26 --no-llm    # LLM 없이 결정론 경로만
```

- `ECOS_API_KEY`가 환경변수에 없으면 ECOS 공개 샘플 키(요청당 10행)로 조회한다. 그래서 조회 구간을 10행 이하로 잘라 여러 번 부른다.
- FRED는 키가 필요 없는 공개 CSV(`fredgraph.csv`)를 쓴다.
- LLM은 `aitestbed_client.AITestbedClient`(`.env`의 `AITESTBED_API_KEY`)를 쓴다. 키가 없거나 호출이 실패하면 해당 에이전트를 결측 처리하고 끝까지 진행한다.

## 처리 흐름

```text
ingest.py (ECOS·FRED 원자료) → live_snapshot.py (지표 가공)
  → agents.py (6대 에이전트: 방향·강도) → forecast.py (압력 지수 → 3구간 확률, Crisis)
  → freeze.py (해시·append-only 저장)
```

## 모듈

### `macro/ingest.py` — 원자료 수집

- 하는 일: ECOS `StatisticSearch`와 FRED 공개 CSV를 조회해 `{time, value, ...}` 행 목록으로 돌려준다. 실패하면 지수 백오프로 3회까지 재시도한다.
- 출력: 행 목록. 저장용 `source_url`에는 API 키 자리를 `{KEY}`로 바꿔 키가 기록에 남지 않게 한다.

### `macro/agents.py` — 6대 에이전트와 출력 검증

- 하는 일: 에이전트별 지표를 프롬프트로 넘기고, 돌아온 JSON을 검증한다.
- 검증 규칙: `direction`·`trend` 허용값, `strength` 0~1, `key_drivers`의 `feature_id`가 입력에 있는지, `rationale` 속 모든 숫자가 입력 지표 값(반올림 포함)과 일치하는지.
- 실패 처리: 검증 실패는 2회까지 재요청, 그래도 실패하거나 공급자 장애면 `abstain: true`(결측).
- 출력: `AgentSignal` (`agent, direction, strength, trend, key_drivers, rationale, abstain, warnings, prompt_version`). LLM은 확률을 내지 않는다.

### `macro/forecast.py` — 결정론 확률 산출

- `pressure_index(signals)`: `direction × strength`를 가중 평균한 정책 압력 지수 P(−1 완화 ~ +1 긴축)와 신호 품질(유효 가중치 비율)을 낸다. 결측 에이전트는 가중치에서 뺀다.
- `ordinal_probs(P)`: 순서형 로짓 `P(Y≤k) = σ((θ_k − β·P)/T)`로 인하·동결·인상 확률(합 1)을 낸다.
- `crisis_prob(conditions)`: Crisis 조건 충족 개수로 별도 축 확률을 낸다.
- `project_scenarios(probs, crisis)`: 4시나리오 호환 뷰 `P3(k)·(1−P_crisis)`를 만든다.
- **한계**: 계수(`θ_cut=-2, θ_hold=2, β=4, T=1`)는 적합값이 아니라 사전값이다. P=0이면 [12%, 76%, 12%]가 나온다. 그래서 `model_version`을 `prior_ord_logit@v0-uncalibrated`로 기록한다. 백테스트(tasks 7) 뒤 LOO 적합값으로 바꾼다.

### `macro/freeze.py` — 동결 저장

- `seal(record)`: 정규화 JSON(키 정렬)의 SHA-256을 `payload_hash`로 붙인다. `verify()`로 변조 여부를 확인한다.
- `SnapshotStore`: SQLite `forecast_snapshots` 테이블. UPDATE·DELETE는 트리거가 막고, 같은 `forecast_id`는 다시 넣을 수 없다.
- `write_once(path, sealed)`: 사람이 읽는 JSON 파일을 한 번만 쓴다(이미 있으면 실패).
- **한계**: 트리거는 DB 파일 권한이 있으면 지울 수 있다. 사후 수정 불가의 증빙은 스냅샷 JSON을 원격 Git에 push해 서버 시각을 남기는 것으로 보완한다.

### `macro/live_snapshot.py` — 실행 스크립트

- 하는 일: 수집 → 지표 가공(YoY·MoM·1개월 변화·스프레드·VIX Z-score) → 에이전트 → 확률 → 동결.
- 안전장치: 회의일 당일 이후에는 실행을 거부한다(사후 기록 방지). `--dry-run`은 저장하지 않는다.

## 산출물

| 위치 | 내용 |
| --- | --- |
| `docs/live-track-record/snap_BOK_<회의일>.json` | 동결 스냅샷(Git 추적 대상). 확률, 에이전트 신호, 입력 지표·원자료, `inputs_hash`, `payload_hash`, 코드 해시 |
| `data/macro.sqlite3` | append-only 예측 이력(로컬) |

스냅샷 주요 필드: `probs`(cut/hold/hike), `crisis_prob`, `scenarios`, `pressure_index`, `signal_quality`, `model_version`, `model_params`, `agent_signals`, `warnings`, `inputs`.

## 알려진 한계 (v0)

- 중앙은행 에이전트는 의결문 텍스트 없이 금리 이력·스프레드만 본다(의결문 수집은 tasks 5.1~5.2).
- Crisis 조건 3개 중 단기 스프레드 Z-score는 이력 부족으로 판정 불가(`null`)다.
- 샘플 키로는 ECOS 일별 지표의 1년 Z-score를 계산하지 않는다.

## 테스트

```bash
python -m pytest tests/test_macro_forecast.py tests/test_macro_freeze.py tests/test_macro_agents.py tests/test_macro_live_snapshot.py -q
```
