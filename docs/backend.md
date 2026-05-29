# Backend

## Description

The backend is a market analysis service built with Node.js, strict TypeScript, Fastify and Zod.

Its responsibility is to connect to market data, normalize the response, build technical snapshots and return a stable JSON structure consumed by Meridian.

---

## Core Responsibilities

### 1. Market Data Integration

The backend integrates with an external market data source and retrieves the necessary market context for a given instrument.

The integration is encapsulated behind internal client/repository layers so the desktop app never depends directly on the external provider.

### 2. Data Normalization

External data is converted into a consistent internal format.

Normalization includes:

- Homogeneous timeframe representation.
- Controlled field names.
- Consistent scales and formats.
- Input structures prepared for indicators and analysis.
- Avoiding raw provider-specific structures leaking into the UI.

### 3. Snapshot Building

A snapshot is an intermediate technical representation of the instrument at a given moment.

Conceptually, a snapshot includes:

- Instrument identification.
- Time context.
- Multi-timeframe data.
- Derived metrics or indicators.
- Metadata needed for traceability.
- Structures ready for analysis.

### 4. Analysis Output

The backend runs an analysis layer over the snapshot and returns a structured output.

At a public level, this includes:

- General status.
- Technical signals.
- Summary evaluation.
- Reasons or reason groups.
- Relevant levels.
- Operability/context flags.

The exact trading logic, thresholds and proprietary rules are intentionally not public.

### 5. Output Contract

The final response is shaped as a stable JSON contract consumed by Meridian.

This contract prioritizes:

- Fixed response shape.
- Controlled field names.
- Compatibility with the desktop app.
- Minimal ambiguity between backend and UI.
- Safe evolution over time.

---

## Stack

- Node.js
- TypeScript strict mode
- Fastify
- Zod
- REST API
- Layered architecture
- Stable JSON contracts
- Environment-based configuration

---

## Validation and Type Safety

The backend uses validation and strict typing to reduce integration errors.

Publicly relevant practices:

- Input validation through schemas.
- Output shape validation.
- Controlled enums and domain values.
- Typed services and contracts.
- Clear error boundaries.

---

## Error Handling

The backend separates different failure types conceptually:

- Invalid request input.
- External integration failure.
- Data normalization failure.
- Application-level errors.
- Unexpected runtime errors.

Responses are designed to be predictable so the desktop app can render appropriate loading, error and empty states.

---

## Deployment

The backend is designed as an HTTP service that can be deployed independently from the desktop app.

Public-safe deployment notes:

- Deployed as an external backend service.
- Uses environment variables for configuration.
- Includes a health/version-style endpoint for basic monitoring.
- Keeps secrets outside the source code.
- Can be consumed by Meridian through stable API contracts.

---

## What Is Not Public

The following information should remain private:

- Exact scoring formulas.
- Trading strategy logic.
- Entry/exit thresholds.
- Full production payloads.
- Credentials, tokens or headers.
- Private URLs.
- Proprietary reason-code mapping.
- Internal implementation details that expose the trading edge.
