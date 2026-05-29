# Product Overview

## Summary

The Trading Platform is a private software system designed to support trading analysis workflows through a backend service and a dedicated desktop application.

It is composed of:

- A backend that connects to market data, normalizes it, builds snapshots and returns structured analysis.
- Meridian, an Electron desktop app that consumes the backend and presents the analysis in a clear operational interface.

The public goal of this case study is to show the architecture, engineering decisions and product workflow without exposing private source code or proprietary trading logic.

---

## Problem

The project addresses a common workflow issue: market data, indicators, manual analysis, JSON files and visual decision-making can become fragmented across multiple tools.

Without a unified platform, the process is harder to audit, harder to scale and more likely to break when data formats or decision outputs change.

This system solves that by creating a controlled software pipeline:

1. Data is acquired from an external market source.
2. Raw data is normalized into an internal format.
3. Snapshots are generated from the normalized data.
4. Analysis produces a structured output.
5. The desktop app renders that output through a dedicated UI.

---

## Target User

The system is intended for a technical trading workflow where the user needs to:

- Review trading pairs quickly.
- Compare multiple instruments.
- Understand why an analysis is operable or non-operable.
- Read signals, levels, reasons and score in a single interface.
- Avoid manually inspecting raw JSON.
- Keep analysis workspaces organized in a desktop environment.

---

## Product Scope

### Included

- Market data integration at backend level.
- Data normalization and snapshot generation.
- Analysis output through stable JSON contracts.
- Desktop UI for review and decision visibility.
- Pair scanning workflow.
- Workspace and tab-based analysis experience.
- Error, loading and empty states.
- Secure Electron architecture boundaries.

### Not Included in This Public Case Study

- Proprietary trading rules.
- Exact entry/exit logic.
- Scoring formulas or thresholds.
- Complete payload examples from production.
- Account, broker, credential or private URL details.
- Full source code.

---

## Why This Project Matters Technically

This project is valuable as a software engineering case study because it combines:

- Backend architecture.
- External data integration.
- Domain-specific normalization.
- Contract-driven frontend/backend integration.
- Desktop app architecture with Electron.
- Complex UI state management.
- Workflow-oriented product design.

It demonstrates the ability to build a complete system rather than an isolated demo.
