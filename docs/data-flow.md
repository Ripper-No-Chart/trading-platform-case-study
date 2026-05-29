# Data Flow

## End-to-End Flow

The platform is built around a controlled data pipeline.

```mermaid
flowchart TD
    A[User selects symbol] --> B[Meridian Renderer]
    B --> C[Preload API]
    C --> D[Backend HTTP API]
    D --> E[Input Validation]
    E --> F[Market Data Client]
    F --> G[External Market Data Source]
    G --> H[Raw Market Data]
    H --> I[Normalization]
    I --> J[Snapshot Builder]
    J --> K[Analysis Engine]
    K --> L[Stable JSON Contract]
    L --> M[Meridian View Model]
    M --> N[Dashboard UI]
```

---

## Step-by-Step

### 1. User Action

The user selects a trading pair or starts a scan.

### 2. Desktop Request

Meridian sends a request through its safe application boundary.

The renderer does not access privileged APIs directly.

### 3. Backend Validation

The backend validates the request and ensures the requested symbol/time context matches expected formats.

### 4. Market Data Retrieval

The backend retrieves market context from the external source.

### 5. Normalization

Raw provider-specific data is normalized into internal structures.

### 6. Snapshot Building

The backend builds a stable technical snapshot.

### 7. Analysis

The analysis layer evaluates the snapshot and generates a structured result.

### 8. Contract Response

The backend returns a stable JSON response designed for Meridian.

### 9. UI Mapping

Meridian maps the response into a UI-specific view model.

### 10. Rendering

The dashboard displays the final analysis using panels, state indicators, levels and reason groups.

---

## Why This Matters

This flow separates:

- Data source integration.
- Internal normalization.
- Domain analysis.
- API contract.
- UI rendering.

That separation makes the system easier to maintain, debug and evolve.
