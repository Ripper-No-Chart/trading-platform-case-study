# JSON Contracts

## Purpose

The backend and Meridian communicate through stable JSON contracts.

The goal is to prevent contract drift between analysis output and UI rendering.

---

## Contract Philosophy

The contract is designed around:

- Predictable response shape.
- Controlled field names.
- Typed interpretation on the frontend.
- Backward-compatible evolution when possible.
- Clear separation between backend domain logic and UI presentation.

---

## Conceptual Response Structure

A public-safe conceptual response may include:

```json
{
  "symbol": "EURUSD",
  "timestamp": "2026-01-01T12:00:00.000Z",
  "status": "operable | not_operable",
  "mode": "scalping | intraday",
  "direction": "buy | sell | neutral",
  "score": 0,
  "probability": 0,
  "levels": {
    "entry": 0,
    "stopLoss": 0,
    "takeProfit": 0,
    "riskReward": 0
  },
  "signals": [],
  "reasons": [],
  "metadata": {}
}
```

This example is intentionally generic and simplified. It does not represent a production schema.

---

## Why Contracts Matter

Stable contracts made it possible to:

- Keep the backend and desktop app decoupled.
- Evolve internal analysis logic without rewriting the UI.
- Parse and render consistent state in Meridian.
- Handle operable and non-operable cases predictably.
- Support scanner results and detail views from the same conceptual output.

---

## Public Safety

The public case study should not include:

- Full production schemas.
- Complete reason-code dictionaries.
- Real payloads.
- Thresholds.
- Internal decision gates.
- Proprietary scoring details.

The technical point is not the trading rule itself. The technical point is the contract-driven system design.
