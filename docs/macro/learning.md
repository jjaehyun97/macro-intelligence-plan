# 예측의 자기개선 루프 (`macro/learning.py`)

## 기능(What)

하루 한 번 `cycle(db, today)`가 다음 순서로 돈다. LLM은 쓰지 않는다.

1. **실현 채점**: 기한이 지난 기준선 예측을 실제 값으로 채점한다(`score_due`). 한국은행 결정 예측은 봉인된 스냅샷(`forecast_snapshots`)을 읽기만 해서 `live_score`로 채점한다(`score_bok`).
2. **예측 기록**: 기준선 대상([`baselines.md`](baselines.md)의 `TARGETS`)의 1·3·6·12개월 확률을 `predictions`에 남긴다(`record_predictions`).
3. **후보 만들기**: 한국은행 순서형 로짓을 오늘까지의 회의로 다시 적합한다(`refit`: `backtest.build_rows` → `model.fit` → `model.loo` → `model.fit_temperature`). 기준선은 창 길이·조건 후보(`baselines.candidates`)를 만든다.
4. **챔피언/도전자**: 시간 순서 워크포워드의 표본 외 점수에서 도전자가 정해 둔 폭 이상 좋고 가드레일을 통과할 때만 승격한다(`decide_bok`, `decide_baseline`). 아니면 유지한다.
5. **기록**: 그날의 채점 수, 점수, 모형별 판정과 사유를 `learning_log`에 남긴다.

`build_learning(db, as_of)`가 화면용 요약을, `active_params(db)`·`active_configs(db)`가 운영 중인 버전을, `active_selections(db)`가 점수로 고른 기준선 설정의 선택일을 돌려준다. `rollback(db, model, today)`로 직전 버전으로 되돌린다. 되돌린 모형은 새 표본이 쌓일 때까지 다시 승격하지 않는다(아래 "롤백 뒤 재승격 보류").

## 왜 필요한지(Why)

- 예측 모형의 계수는 사람이 `python -m macro.backtest`를 돌릴 때만 바뀌었다. 새 회의 결과가 쌓여도 저절로 반영되지 않았다.
- 반대로 "새 자료로 다시 적합하면 무조건 교체"는 위험하다. 표본이 수십 회라 우연히 좋아 보이는 계수로 바뀌기 쉽다. 그래서 교체 조건(표본 외 점수, 표본 수, 변화폭)과 되돌리는 길을 코드로 정해 두었다.
- 기준선 예측은 지금까지 "과거 구간 채점"만 있었다. 앞으로 실제로 맞는지는 예측을 미리 적어 두고 기한이 지난 뒤 채점해야 알 수 있다.
- 운영 서버의 코드 폴더는 git이 아니다. 계수 파일을 덮어쓰면 이전 값이 사라지므로, 운영 버전을 DB 표에 덧붙여 쌓는다.

## 저장 구조

같은 SQLite 파일에 표 4개를 만든다. 모두 추가 전용이다(`UPDATE`·`DELETE`는 트리거가 막는다).

| 표 | 한 행 | 주요 컬럼 |
| --- | --- | --- |
| `predictions` | 기준선 예측 1건 | `pred_id`(`대상\|기간\|기준 관측일`), `made_on`, `due_on`, `base_period`, `base_value`, `probs`(JSON), `model_version`, `payload_hash` |
| `prediction_scores` | 채점 1건 | `pred_id`, `target`, `scored_on`, `outcome`, `actual_value`, `change`, `rps`, `brier`, `rps_nochange`, `rps_uniform` |
| `model_versions` | 운영 버전 1개 | `model`(`BOK_ORD_LOGIT`, `BASELINE:USDKRW` …), `version`, `status`(`seed`·`promoted`·`rollback`), `params`(JSON), `promoted_on`, `reason`, `metrics` |
| `learning_log` | 주기 1회 | `cycle_date`(하루 한 행), `recorded`, `scored`, `total_scored`, `detail`(JSON: 판정·사유·점수) |

- **기록 불변**: 예측은 한 번 적으면 고치지 않는다. 채점 결과는 예측 행을 건드리지 않고 `prediction_scores`에 따로 덧붙인다. 예측 내용의 SHA-256(`payload_hash`)을 함께 적고, 채점 전에 대조해 맞지 않으면 채점하지 않는다(`broken`).
- **운영 버전**: 모형마다 `id`가 가장 큰 행이 지금 쓰는 버전이다. 승격·롤백은 행을 덧붙일 뿐이라 이전 버전이 모두 남는다.
- 한국은행 예측의 원본은 기존 `forecast_snapshots`다. 이 모듈은 그 표를 읽기만 한다. 채점 행의 `target`은 스냅샷과 같은 `BOK_RATE`다(기준선 대상 `BOK`와 구분).

## 규칙

### 예측 기록과 채점

- 예측의 기준은 그 지표의 **마지막 관측값**이다. 기한은 `기준 관측일 + 30·91·182·365일`. 같은 관측값으로는 한 번만 남긴다(주말에 다시 돌아도 늘지 않는다).
- 마지막 관측이 10일(`STALE_DAYS`)보다 오래됐으면 그날은 예측을 남기지 않는다(`stale`).
- 채점은 기한 날 이후의 관측이 들어온 뒤에 한다. 기한 날 값은 "그날 이전 마지막 관측"이다. 아직 없으면 기다린다(`waiting`).
- 한국은행 예측은 회의마다 **회의 전 마지막 스냅샷 1건**만 채점한다. 결과가 확정(회의 다음 날 기준금리 값 수집)되기 전에는 채점하지 않는다(`bokPending`).
- 채점마다 무변화 기준(보합 100%)과 무작위 기준(1/3씩)의 RPS를 함께 적는다.

### 한국은행 순서형 로짓 (`decide_bok`)

- **표본 외 구간**: 현 모형이 적합에 쓰지 않은 회의(`trained_through` 뒤). 그 회의들에서 다음 둘을 견준다.
  - 현 모형: 고정된 계수.
  - 도전자: 각 회의를 **그 전 회의만으로 다시 적합한 계수**로 예측(`bok_walk_forward`). Temperature도 그때까지의 예측으로만 맞춘다.
- **승격 조건**(모두 충족):
  1. 적합에 쓸 회의 24회 이상(`BOK_MIN_TRAIN`), 표본 외 회의 4회 이상(`BOK_MIN_OOS`).
  2. 표본 외 평균 RPS가 5% 이상 개선(`BOK_MARGIN`).
  3. 회의별 RPS 차이의 t 값이 2 이상(`MIN_T`). 개선이 한두 회의에 몰려 있으면 통과하지 못한다.
  4. 같은 압력 지수에서 확률 변화가 25%p 이하(`MAX_PROB_SHIFT`). 넘으면 자동 승격하지 않고 사람이 확인한다.
- **자동 롤백**: 지금 버전이 승격본이고, 승격 뒤 회의 4회 이상에서 이전 버전이 같은 기준(5%, t ≥ 2)으로 더 나으면 이전 버전으로 되돌린다.
- **롤백 뒤 재승격 보류**: 지금 버전의 `status`가 `rollback`이면(수동·자동 모두) 표본 외 구간을 **롤백일(`promoted_on`) 뒤 회의**로 좁힌다. 그런 회의가 4회(`BOK_MIN_OOS`) 쌓이기 전에는 유지하고, 쌓인 뒤에는 그 회의들로만 승격을 판정한다. 이 조건이 없으면 되돌린 다음 날 같은 회의들로 같은 후보가 다시 승격된다.
- 승격되면 버전 이름은 `ord_logit@learn-n{회의 수}-{날짜}`다.

### 기준선 설정 (`decide_baseline`)

- 후보: 가격 대상은 창 길이 730일·1,825일·전체, 정책금리는 조건 `none`·`dir`·`dir_recent`.
- 후보마다 [`baselines.walk_forward`](baselines.md)로 기간별 RPS를 내고, **같은 예측 시점끼리** 견준다. 네 기간을 같은 무게로 평균한다.
- **승격 조건**(모두 충족):
  1. 기간마다 견줄 시점 52개 이상(`BASE_MIN_ORIGINS`).
  2. 표본 외 평균 RPS가 2% 이상 개선(`BASE_MARGIN`).
  3. **점수가 갈린** 연도 블록 4개 이상(`BASE_MIN_BLOCKS`)이고, 그 블록들의 RPS 차이의 t 값이 2 이상. 주 1회 시점은 기간이 겹쳐 독립이 아니라서 연도를 표본으로 본다. 두 설정의 점수가 같은 해(차이 `TIE_EPS` 이하. 창 길이가 아직 같은 자료를 보는 구간)는 어느 쪽이 나은지 알려 주지 않으므로 `blocks`·`wins`·`tStat`에서 빼고 `tiedBlocks`로 센다. `blockDiffs`에는 그대로 싣는다.
  4. 지금 확률의 변화가 25%p 이하.
- 이전 설정도 후보에 남아 있으므로, 같은 조건을 채우면 다시 돌아온다.
- **롤백 뒤 재승격 보류**: 운영 버전의 `status`가 `rollback`이면 롤백일부터 364일(`BASE_ROLLBACK_HOLD_DAYS` = 주 1회 채점 시점 52개) 동안은 승격 조건을 통과해도 유지한다. 사유에 되돌린 날과 지난 일수를 적고 `metrics.rollbackHoldLeftDays`에 남은 일수를 싣는다. 기간이 지나면 전체 이력으로 다시 판정하므로 같은 후보가 다시 승격될 수 있다(그때도 맞지 않으면 다시 되돌린다).

### 주기

- 같은 날 다시 부르면 아무것도 바꾸지 않고 적어 둔 결과를 돌려준다(`skipped: true`).
- 오늘 예측은 주기를 시작할 때의 운영 버전으로 남긴다. 승격은 다음 주기부터 쓰인다.
- 한 단계가 실패해도 나머지는 계속한다. 실패는 예외 종류만 `errors`에 적는다(내용은 적지 않는다).
- 처음 돌 때 지금 운영 중인 계수(`macro/params/bok_ord_logit.json`)와 기준선 기본 설정을 `seed` 버전으로 적는다.

## Output

`cycle` → `{"cycle_date", "recorded", "scored", "total_scored", "skipped", "detail": {"decisions": [...], "live": {...}, "errors": [...]}}`.

`build_learning(db, as_of)` → 주기 기록이 없으면 `None`. 아래는 운영 DB 사본에서 2026-11-29에 처음 돌린 결과다.

```json
{"asOf": "2026-11-29", "cycles": 1, "firstCycle": "2026-11-29",
 "models": [{"key": "BOK_ORD_LOGIT", "name": "한국은행 기준금리 순서형 로짓", "version": "ord_logit@loo-n47", "status": "seed",
             "since": "2026-11-29", "versions": 1, "promotions": 0, "rollbacks": 0,
             "lastDecision": {"date": "2026-11-29", "action": "hold",
                              "reason": "현 모형이 보지 못한 회의가 0회로 4회보다 적다(금통위는 연 8회)",
                              "candidate": "ord_logit@learn-n47-20261129", "metrics": {"nTrain": 47, "nOos": 0, "walkForwardRps": 0.0894}}},
            {"key": "BASELINE:FED", "version": "baseline:FED@all-dir", "status": "seed",
             "lastDecision": {"action": "hold", "reason": "baseline:FED@all-dir_recent: 전체로는 +9.9% 낫지만 해마다 고르지 않다(점수가 갈린 연도 블록 7개 중 2개에서 나음, t=0.9; …). 과적합 가드로 유지"}}],
 "lastCycle": {"date": "2026-11-29", "recorded": 20, "scored": 0, "waiting": 0, "bokPending": 1, "promoted": [], "rolledBack": [], "errors": []},
 "scored": {"n": 0, "byTarget": {}, "baseline": {"n": 0, "rps": null}, "bok": {"n": 0, "rps": null}},
 "trend": [{"date": "2026-11-29", "recorded": 20, "scored": 0, "totalScored": 0, "liveRps": null,
            "bokWalkForwardRps": 0.0894, "baselineWalkForwardRps": 0.2738}],
 "lastPromotion": null,
 "nextScoring": {"baselineDue": "2026-12-26", "open": 20, "bokMeeting": null},
 "rule": {"bokMinOos": 4, "bokMargin": 0.05, "baselineMargin": 0.02, "minT": 2.0, "maxProbShift": 0.25, "rollbackHoldDays": 364},
 "limits": ["금통위는 연 8회라 한국은행 모형은 1년에 8건만 새로 채점됩니다. …"]}
```

- `live…` 값은 미리 적어 둔 예측을 실제 결과로 채점한 것이고, `…WalkForwardRps`는 과거 구간에서 그때까지의 자료만으로 다시 계산한 것이다. 첫 기한(1개월)이 오기 전에는 `live` 값이 비어 있다.
- `nextScoring.bokMeeting`은 다음 회의 일정이 공개되지 않았으면 `null`이다.
- `active_params(db)` → `{theta_cut, theta_hold, beta, temperature, model_version}` 또는 `None`(표가 없거나 최신 버전의 값이 깨졌을 때). 읽기만 하며 DB 파일이나 표를 만들지 않는다.
- `active_configs(db)` → `{대상 id: {window, cond}}`. 없으면 빈 dict.
- `active_selections(db)` → `{대상 id: {"selectedOn": "YYYY-MM-DD", "status": "promoted"|"rollback"}}`. 지금 운영 설정이 한 번이라도 승격으로 고른 설정일 때만 들어 있고, `selectedOn`은 그 설정이 처음 승격된 날이다. 기본 설정으로 도는 대상은 없다. `baselines.build_targets(..., selections=)`로 넘겨, 그 설정의 전체 이력 점수에는 설정 선택이 들어가 있다고 화면에 밝히는 데 쓴다([`baselines.md`](baselines.md)).
- 기준선 판정의 `metrics`에는 `blocks`(점수가 갈린 연도 수), `tiedBlocks`(점수가 같은 연도 수), `wins`, `tStat`, `blockDiffs`가 들어 있다. 롤백 보류 중이면 `rollbackHoldLeftDays`가 더해진다.
- 예외: 날짜가 `YYYY-MM-DD`가 아니면 `ValueError`. 확률 합이 1이 아닌 예측을 `LearningStore.record`에 넘기면 `ValueError`.

## 사용 예시

```python
from macro import learning
out = learning.cycle(db, "2026-11-29")          # 하루 한 번
for d in out["detail"]["decisions"]:
    print(d["model"], d["action"], d["reason"])
summary = learning.build_learning(db, "2026-11-29")
learning.rollback(db, "BOK_ORD_LOGIT", "2026-11-30", "점검 중 되돌림")   # 직전 버전으로
```

```bash
python -m macro.learning                          # 오늘 주기(같은 날 다시 돌리면 건너뜀)
python -m macro.learning --rollback BASELINE:USDKRW
```

## 연결 방법

이 모듈은 다른 파일을 고치지 않는다. 연결은 세 곳에서 한다.

1. **일일 실행**: `api._default_runner`의 `write_diagnosis(...)` 다음 줄에서 `learning.cycle(db, today.isoformat())`를 `try/except Exception`으로 감싸 부른다(주기가 실패해도 예측 결과는 그대로 돌려준다). 예측을 만든 뒤에 돌리므로 승격은 다음 날 예측부터 쓰인다. 주기는 4~10초 걸린다(대부분 `backtest.build_rows`).
2. **운영 계수**: `forecast.current_params(path=None, db_path=None)`로 바꾸고, `db_path`를 받았을 때만 함수 안에서 `from . import learning`으로 불러 `learning.active_params(db_path)`가 값을 주면 그것을 돌려준다. 없으면 지금처럼 파일 → 사전값. `pipeline.run`이 `build_record(..., params=forecast.current_params(db_path=db_path))`로 넘긴다. `path`를 준 호출은 파일만 읽어야 한다(`learning.seed`가 이 동작에 기대고 있다).
3. **화면 묶음**: `api.build_real`에서 `realviews.build(...)` 결과에 `baselines.build(obs, today, dates, configs=learning.active_configs(db))`의 세 키와 `"learning": learning.build_learning(db, today)`를 더한다.

## 한계

- **한국은행 모형의 학습 신호는 느리다.** 금통위는 연 8회라 표본 외 회의 4회가 쌓이는 데 약 6개월이 걸린다. 지금(2026-11-29)은 현 계수가 2026-10-22 회의까지로 적합돼 있고 2026-11-26 회의 결과는 아직 확정 전이라 표본 외 회의가 0회다. 2027년 회의 일정이 올해와 비슷하다면 승격 판단은 2027년 4월 회의 뒤에야 처음 가능하다.
- **회의 4~8회로는 "더 나은 계수"를 가려낼 힘이 약하다.** 가상 자료로 실제 `decide_bok`을 돌려 본 결과다(회의 40회로 적합한 현 모형 + 새 회의, 새 자료 1,500건으로 참값 확인).
  - 계수가 변하지 않는 세계(150번 반복): 새 회의 4회일 때 26번 승격했고 그중 10번은 새 자료에서 오히려 조금 나빴다. 8회일 때는 18번 승격, 9번이 나빴다. 승격된 경우의 평균 RPS 변화는 −0.0003 안팎(현 모형 0.078)으로 사실상 0이다(별도 80번 반복).
  - 계수가 실제로 바뀐 세계(동결 구간이 좁아짐, 80번 반복): 새 회의 4회·8회 모두 5번만 승격했다. 승격되면 RPS가 0.011~0.020 좋아졌다(현 모형 0.156). 전체 기간으로 다시 적합하는 후보는 옛 회의가 대부분이라 변화를 천천히 따라간다.
  - 정리하면 가드레일은 승격의 **횟수와 폭**을 줄일 뿐이고(확률 변화 25%p 이하), 옳은 승격만 고르지도, 구조 변화를 빨리 잡지도 못한다. 그래서 자동 롤백과 수동 롤백을 함께 둔다.
- **롤백은 영구 차단이 아니다.** 되돌린 뒤 보류 기간(한국은행 모형은 새 회의 4회, 기준선은 364일)이 지나면 다시 판정한다. 한국은행 모형은 롤백 뒤 회의만으로 판정하지만, 기준선은 전체 이력으로 판정하므로 사정이 달라지지 않았다면 같은 후보가 다시 승격된다. 특정 후보를 계속 막는 기능은 없다.
- **연도 블록에서 점수가 같은 해를 빼면** 창 길이 후보는 자료가 창보다 길어진 뒤의 해만 표본이 된다. 운영 자료(2026-11-29)에서 환율·국고채·코스피는 2020~2024년이 이 경우다.
- **기준선 가드의 효과**: 진짜 우위가 없는 무작위 보행 200개에서 실제 `decide_baseline`은 3번 승격했다(개선 폭 2% 조건만 쓰면 32번). 변동성이 구간마다 바뀌는 보행 200개에서는 0번(폭 조건만 쓰면 35번). 우연한 승격을 없애지는 못한다.
- 기준선의 승격은 창 길이·조건을 바꾸는 것이다. 새 변수를 찾아내는 학습이 아니다.
- 기준선 예측은 날마다 기록하지만 기간이 겹쳐 독립이 아니다. `scored.n`이 크다고 표본이 많은 것이 아니다.
- 한국은행 도전자의 입력(압력 지수)은 `backtest.build_rows`의 규칙 기반 신호다. 운영 예측이 LLM 신호를 쓴 날에는 채점 대상(스냅샷)과 재적합 자료의 신호 출처가 다르다.
- `python -m macro.backtest`로 계수 파일을 새로 써도, DB에 운영 버전이 있으면 그쪽이 우선한다(연결 방법 2를 적용한 뒤). 손으로 맞춘 계수를 쓰려면 `LearningStore.add_version("BOK_ORD_LOGIT", …, "promoted", …)`로 등록한다.
- 같은 날 주기가 동시에 두 번 돌면 판정이 두 번 계산될 수 있다. 예측·채점·기록은 기본키로 한 번만 남고, 같은 승격은 한 번만 적는다.

## 관련 문서

- [`baselines.md`](baselines.md): 기준선 확률과 워크포워드 채점
- [`live-score.md`](live-score.md): 한국은행 예측의 실현 채점
- [`model-backtest.md`](model-backtest.md): 순서형 로짓 적합과 RPS
