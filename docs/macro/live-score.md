# Live Track Record 채점 (`macro/live_score.py`)

## 기능(What)

회의 전에 동결해 둔 예측 스냅샷(`docs/live-track-record/snap_*.json`)을 실제 금통위 결과와 대조해 채점한다. (tasks 7.3)

- `resolve_outcome(rates, meeting_date)`: 기준금리 일별 값으로 회의 결과를 정한다.
  - **확정(`confirmed`)**: `meetings.outcome`과 같다. 회의 전날 값과 다음 날 값을 비교한다.
  - **잠정(`provisional`)**: 다음 날 값이 아직 없고, 회의 당일 값이 전날과 다를 때.
  - **대기(`None`)**: 당일 값이 전날과 같거나 없을 때. 동결인지 익일 적용인지 구분할 수 없어서 채점하지 않는다.
- `score_record(record, outcome, base_probs)`: 스냅샷 1건의 RPS·Brier·Log Loss, 적중 여부, 실제 결과에 준 확률을 낸다. `base_probs`를 주면 B1(경험 빈도) 점수도 같이 낸다.
- `build(record_dir, rates, meeting_dates)`: 폴더의 모든 스냅샷을 채점한다. B1은 **그 회의 이전** 회의 결과만으로 만든다.
- `render_markdown`, `main`: 표로 정리해 파일로 쓴다.

## 왜 필요한지(Why)

- 백테스트는 과거 결과를 아는 상태에서 만든 성적이다. 결과가 나오기 전에 고정한 예측을 사후에 채점해야 전향적 성적이 된다(요구사항 13.3, 13.4).
- 스냅샷을 동결만 하고 채점하는 절차가 없었다. 손으로 계산하면 기준(정답 정의, 지표)이 회차마다 달라질 수 있다.
- 봉인(`payload_hash`)이 깨진 스냅샷은 채점하지 않는다. 결과를 본 뒤 확률을 고친 기록이 성적에 섞이지 않게 한다.

## Output

| 대상 | 내용 |
| --- | --- |
| `docs/live-track-record/scores.json` | 스냅샷별 `status`, `outcome`, `hit`, `rps`, `brier`, `log_loss`, `b1`, `seal_ok`와 전체 `scored`·`pending`·`mean_rps` |
| `docs/live-track-record/SCORES.md` | 같은 내용을 표로 정리한 문서 |
| 표준 출력 | `SCORES.md`와 같은 표 |

- 두 파일은 파생물이라 실행할 때마다 덮어쓴다. `snap_*.json` 원본은 읽기만 한다.
- 확률 합이 1이 아니거나 음수가 있으면 `ValueError`, `probs`에 구간이 빠져 있으면 `KeyError`가 난다.
- 기준일은 한국 날짜다(`pipeline.py`와 같다).

```bash
python -m macro.live_score              # 채점하고 파일을 쓴다
python -m macro.live_score --no-write   # 출력만
```

### 2026-11-26 회의 채점 결과 (2026-11-27 실행, 잠정)

실제 결과는 3.00% → 3.25% 인상이다.

| 스냅샷 | 인하/동결/인상 | 적중 | RPS | B1 RPS |
| --- | --- | --- | --- | --- |
| 1호 `prior_ord_logit@v0-uncalibrated` | 1.8% / 48.2% / 50.0% | O | 0.1254 | 0.2788 |
| 2호 `ord_logit@loo-n47` | 0.2% / 58.0% / 41.7% | X | 0.1697 | 0.2788 |

- 두 스냅샷은 같은 회의에 대한 것이라 독립된 표본 2개가 아니다.
- 표본이 회의 1건이라 이 수치로 모형의 우열을 말할 수 없다.
- ECOS에 2026-11-27 값이 들어오면 다시 실행해 상태를 "확정"으로 바꾼다.

## 관련 문서

- 스냅샷 동결: [`README.md`](README.md)
- 지표 정의(RPS·Brier·B1): [`model-backtest.md`](model-backtest.md)
- 결과 판정 기준: [`pipeline.md`](pipeline.md)의 `macro/meetings.py`
