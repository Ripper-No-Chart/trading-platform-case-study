# Meridian Desktop App

## Description

Meridian is an Electron-based desktop application built with React, TypeScript, Zustand and MUI.

It consumes the trading analysis backend through stable JSON contracts and turns analysis snapshots into an operational UI focused on pair review, decision visibility and workflow clarity.

---

## Problem It Solves

Without Meridian, analysis output would need to be read from raw JSON, terminal output or disconnected tools.

Meridian provides:

- A dedicated desktop workspace.
- Structured analysis visualization.
- Operable and non-operable state visibility.
- Pair scanning summaries.
- Multi-workspace/tab management.
- A cleaner review process for technical trading decisions.

---

## Stack

- Electron
- React
- TypeScript
- Zustand
- MUI
- Electron Main / Preload / Renderer separation
- Typed IPC-style boundaries

---

## Electron Architecture

### Main

Responsible for:

- Electron lifecycle.
- Local app-level persistence.
- Privileged operations.
- IPC handler registration.
- Keeping filesystem and system-level access outside the renderer.

### Preload

Responsible for:

- Exposing a limited API to the renderer.
- Acting as a safe bridge between renderer and main.
- Preventing direct access to Node/Electron internals from UI code.
- Keeping the API boundary explicit and typed.

### Renderer

Responsible for:

- React UI.
- Dashboard and trades views.
- Workspaces and tabs.
- Analysis panels.
- Signals, levels and reasons rendering.
- Scan pairs dialog.
- User-facing state and interaction flow.

---

## State Management

Meridian uses Zustand for global renderer state.

Conceptually, the store manages:

- Active workspace.
- List of open workspaces.
- Current analysis view model.
- Selected timeframe.
- Highlighted panels or reasons.
- Order/workflow status within a workspace.
- Scan pair results.
- Loading and error states.
- Persisted workspace context.

---

## Main Screens

### Dashboard

The main analysis screen.

It includes:

- Workspace tabs.
- Pair analysis header.
- Operability status.
- Score/probability summary.
- Signals panel.
- Levels panel.
- Reasons panel.
- Order/workflow section.
- Scan pairs access.

### Trades

A view focused on saved or historical trade records.

### Scan Pairs Dialog

A workflow to sequentially analyze enabled pairs and display a compact summary per instrument.

---

## Analysis Flow

1. User selects or creates an analysis workspace.
2. User chooses a trading pair.
3. Meridian requests analysis through the backend contract.
4. The response is parsed and mapped into a UI view model.
5. The dashboard renders state, signals, reasons, levels and workflow actions.
6. If the pair is not operable, the UI clearly communicates that state.
7. If it is operable, the UI gives more visibility to actionable data.

---

## Scan Pairs

The scanner is designed for stability instead of aggressive parallelism.

Conceptually:

- It processes one pair at a time.
- It waits a controlled delay between requests.
- It stores partial results as they arrive.
- It allows opening details for analyzed pairs.
- It prevents unnecessary stress on the backend.

This shows product-oriented engineering: the app respects backend limitations and prioritizes predictable behavior.

---

## Error, Loading and Empty States

Meridian handles real product states, including:

### Loading

- Request progress.
- Disabled or guarded actions when needed.
- Scan progress feedback.

### Error

- Backend errors.
- Parsing/contract errors.
- Individual pair errors during scanning.
- Controlled user-facing messages.

### Empty

- Empty dashboard.
- Empty trades.
- No scan results yet.
- Restored workspaces without active data.

---

## Technical Value

Meridian demonstrates:

- Desktop app architecture with Electron.
- Safer Main / Preload / Renderer separation.
- Strong TypeScript usage.
- State management for a non-trivial UI.
- Backend contract consumption.
- Workflow-oriented UX.
- Sequential request control.
- Maintainable UI organization.
