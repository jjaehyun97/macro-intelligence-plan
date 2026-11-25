# 확률 모형 적합과 백테스트

`macro/model.py`(적합·지표)와 `macro/backtest.py`(회차별 채점·리포트)를 다룬다. (tasks 6.2, 6.4, 7.1~7.4)

## 왜 필요한가

`forecast.py`의 v0 계수는 사전에 정한 값이라, 그 확률이 실제 결과와 맞는지 검증된 적이 없다. 과거 금통위 결과로 계수를 적합하고, 적합에 쓰지 않은 회차로 채점해야 "기준선보다 나은가"를 말할 수 있다. 표본이 40여 회뿐이라 자유 계수를 3개로 묶고 신뢰구간을 함께 낸다.

## `macro/model.py`

### 기능

| 함수 | 하는 일 |
| --- | --- |
| `fit(data, l2)` | `(압력 지수, 결과)` 표본으로 `theta_cut`, `theta_hold`, `beta`를 정규화 최대우도 적합. 사전값 쪽으로 L2 벌점을 준다 |
| `loo(data)` | 회차 i를 빼고 적합한 계수로 i를 예측(out-of-fold). 회차별 `{probs, params, temperature}` |
| `fit_temperature(points)` | 로그손실을 최소화하는 Temperature `T` |
| `rps`, `brier`, `log_loss` | 회차별 점수(낮을수록 좋음). RPS가 주지표다 |
| `skill(model, base)` | `1 − 모형 평균 / 기준선 평균`. 양수면 기준선보다 낫다 |
| `bootstrap_ci(model, base)` | 회차 복원추출로 Skill Score의 95% 신뢰구간(시드 고정) |
| `calibration(preds, ys)` | ECE와 보정 곡선 표 |
| `climatology(ys)` | 경험 빈도 기준선(B1), 스무딩 적용 |

- 결과 부호화: `0=인하, 1=동결, 2=인상`. 확률 벡터는 `[cut, hold, hike]` 순서다.
- RPS를 주지표로 쓰는 이유: 인하·동결·인상은 순서가 있다. "인상인데 인하라고 예측"이 "인상인데 동결이라고 예측"보다 더 크게 틀린 것으로 채점된다.
- 최적화는 외부 라이브러리 없이 Nelder-Mead를 직접 구현했다(`scipy` 의존성을 더하지 않기 위해).
- 계수는 `theta_cut < theta_hold`, `beta > 0`이 항상 성립하도록 변환해서 탐색한다.

### 출력

`fit()` → `{"theta_cut": -2.1, "theta_hold": 2.3, "beta": 4.8}` 형태의 계수. 표본이 없으면 사전값을 그대로 돌려준다.

## `macro/backtest.py`

```bash
python -m macro.backtest                 # 2021-01-01부터
python -m macro.backtest --no-write      # 파일을 쓰지 않고 요약만
```

### 처리 흐름

1. `meetings` 테이블의 회의마다 `meetings.outcome()`으로 결과를 판정한다(미확정 회의는 제외).
2. 회의 전날(T-1)을 `as_of`로 `features.build()` → `rules.signals()` → `forecast.pressure_index()`.
3. 유효 에이전트 가중치가 절반 미만(`quality < 0.5`)인 회차는 채점에서 뺀다.
4. `model.loo()`로 out-of-fold 확률을 만들고 기준선과 비교한다.

### 기준선

| 기준선 | 정의 |
| --- | --- |
| B1 경험 빈도 | 해당 회차를 뺀 나머지 회차의 결과 빈도(스무딩) |
| B2 시장 내재 | 단기 시장금리 스프레드(중앙은행 규칙 점수)만으로 같은 모형을 LOO 적합 |
| v0 사전 계수 | 스냅샷 1호에 쓴 미보정 계수(참고용) |

### 출력

| 위치 | 내용 |
| --- | --- |
| `data/backtest/backtest_BOK.json` | 전체 결과: `period, evaluations, class_counts, rpss_vs_b1, rpss_vs_b2, bss_vs_b1, bss_vs_b2, ece, calibration, models, params, history, caveats` |
| `docs/macro/backtest-report.md` | 사람이 읽는 리포트(자동 생성) |
| `macro/params/bok_ord_logit.json` | 전체 표본으로 적합한 운영용 계수와 `T` |

Skill 항목은 `{value, ci95, significant}`다. `significant`는 신뢰구간 하한이 0보다 클 때만 `true`다. 미달이어도 숨기지 않고 그대로 싣는다(M3 기준).

### 기억 누수 통제

주 성적에는 LLM을 쓰지 않는다. LLM은 학습 시점 이전의 금리 결정을 이미 알고 있을 수 있어, 과거 회차를 LLM 신호로 채점하면 실제 예측력이 아니라 기억이 점수에 섞인다. 그래서 과거 회차는 규칙 기반 신호로 채점하고, LLM 경로의 성적은 결정 전에 동결한 스냅샷(Live Track Record)으로만 쌓는다.

### 한계

- 한국 지표는 최초 발표치가 아니라 현재 수정치다. 발표 시점만 추정 발표일로 맞췄다.
- 규칙의 중심·폭은 사전에 정한 값이라 사후 편향이 섞였을 수 있다.
- `T`는 out-of-fold 예측으로 구하지만 다른 회차의 계수 적합에는 해당 회차가 들어가 있다(완전한 중첩 교차검증이 아니다).
- 표본이 수십 회라 신뢰구간이 넓다.

## 테스트

```bash
python -m pytest tests/test_macro_model.py tests/test_macro_backtest.py -q
```
