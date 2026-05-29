# Trading Workflow

## Individual Analysis Flow

The core workflow starts with a single symbol.

1. The user creates or opens a workspace.
2. The user selects a pair.
3. Meridian requests backend analysis.
4. The backend returns a normalized analysis contract.
5. Meridian renders the result.
6. The user reviews status, score, levels, signals and reasons.

---

## Operable vs Non-Operable States

### Operable

When the analysis is operable, the UI gives priority to:

- Direction.
- Mode.
- Score/probability.
- Entry level.
- Stop loss.
- Take profit.
- Risk/reward context.
- Supporting reasons.

### Non-Operable

When the analysis is not operable, the UI communicates that clearly and reduces accidental progression through the workflow.

This is important because the app is not just displaying data. It is guiding the user through a structured review process.

---

## Scan Pairs Workflow

Scan pairs is designed to evaluate multiple instruments without overwhelming the backend.

Conceptually:

1. The user starts the scanner.
2. Meridian loads enabled pairs.
3. The app requests analysis for one pair.
4. It stores the result.
5. It waits a controlled delay.
6. It moves to the next pair.
7. The user can inspect details for interesting results.

---

## Why Sequential Scanning

Sequential scanning was preferred over aggressive parallel requests because it improves:

- Backend stability.
- Rate limit safety.
- Error isolation.
- UI feedback.
- Predictability.

---

## Workspace Model

Meridian supports workspaces/tabs so multiple analyses can remain open.

This allows the user to compare or revisit pairs without losing context.

Workspace state may include:

- Pair.
- Analysis result.
- Selected timeframe.
- Operational status.
- UI highlights.
- Order/workflow state.
- Interaction logs.

---

## Product Thinking

The workflow is designed around real usage, not just technical output.

Important product decisions:

- Make the analysis readable quickly.
- Avoid forcing the user to inspect JSON manually.
- Make non-operable states obvious.
- Keep multiple pairs organized.
- Avoid unstable request behavior.
- Preserve useful context between interactions.
