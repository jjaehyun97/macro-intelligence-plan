# Macro Intelligence

Macro Intelligence is a macro-economics early-warning system for South Korea. It monitors macro-economic signals and provides a Bank of Korea policy-rate outlook, helping users spot emerging risks and turning points earlier.

## Repositories

Macro Intelligence is developed across three repositories:

- **macro-intelligence-plan** (this repository) — the planning and specification hub. It contains the Kiro specs in `/.kiro/specs/macro-intelligence` (`requirements.md`, `design.md`, and `tasks.md`), plus `docs/`, `history/`, and mentor notes, and the spec-review agent in `.kiro/agents/spec-reviewer.json`.
- **macro-intelligence-core** (private) — the backend. A Python package that computes the Bank of Korea's next-meeting hike/hold/cut probabilities and a crisis probability with a deterministic model; LLMs judge only direction and intensity.
- **macro-intelligence-demo** (private) — the frontend. A React + TypeScript + Vite application, deployed at https://macro-intelligence-demo.vercel.app/.

## Live demo

Open the live demo: https://macro-intelligence-demo.vercel.app/

## How it was built with Kiro

Macro Intelligence was built with spec-driven development using Kiro: requirements first, then design, then tasks. The spec-reviewer agent reviewed the specs for consistency and completeness before implementation.

## Setup

- Demo: open the live URL above — no installation is needed.
- Core (backend):

  ```bash
  git clone <macro-intelligence-core repository URL>
  pip install -r macro/requirements.txt
  cp .env.example .env
  ```

  Then edit `.env` with your own configuration.

## License

MIT
