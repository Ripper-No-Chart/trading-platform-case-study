# Architecture

## High-Level Architecture

The platform is designed as a two-application system:

1. **Market Analysis Backend**
   - Receives symbol/time context requests.
   - Integrates with an external market data source.
   - Normalizes raw data.
   - Builds technical snapshots.
   - Runs analysis.
   - Returns stable JSON output.

2. **Meridian Desktop App**
   - Provides the user-facing interface.
   - Requests analysis from the backend.
   - Maps JSON responses into UI state.
   - Displays the analysis through structured panels.
   - Manages workspaces, tabs and pair scanning.

---

## System Diagram

```mermaid
flowchart TD
    A[User] --> B[Meridian Desktop App]
    B --> C[Preload API]
    C --> D[Backend HTTP API]
    D --> E[Routes / Controllers]
    E --> F[Services]
    F --> G[Market Data Client]
    G --> H[External Market Data Source]
    F --> I[Normalizers]
    I --> J[Snapshot Builder]
    J --> K[Analysis Engine]
    K --> L[Output Contract]
    L --> D
    D --> C
    C --> B
```

---

## Backend Layers

| Layer | Responsibility |
|---|---|
| Routes / Controllers | Expose API endpoints and orchestrate use cases. |
| Services | Coordinate snapshot building and analysis execution. |
| Clients / Repositories | Encapsulate external market data access. |
| Schemas / DTOs / Contracts | Validate inputs and outputs. |
| Domain / Config | Centralize enums, symbols, reason structures and domain constants. |
| Helpers / Normalizers | Prepare data for indicators and analysis. |

---

## Desktop Layers

| Layer | Responsibility |
|---|---|
| Main | Controls Electron lifecycle, local persistence and privileged operations. |
| Preload | Exposes a limited typed API to the renderer. |
| Renderer | React UI, workspaces, state, panels and user workflow. |
| Store | Zustand-based state management. |
| View Models | Transform backend JSON into UI-friendly structures. |

---

## Architectural Decisions

### Backend as the Single Analysis Boundary

The desktop app does not consume raw broker data directly. The backend acts as the controlled boundary between external market data and the user interface.

This improves:

- Consistency.
- Testability.
- Contract stability.
- Separation of responsibilities.
- Long-term compatibility.

### Snapshot Before Analysis

The backend builds a snapshot before producing the final analysis. This intermediate structure separates data acquisition from decision logic.

Benefits:

- Easier auditing.
- Better traceability.
- Reusable analysis context.
- Cleaner separation between raw data and domain interpretation.

### Contract-Driven Integration

Meridian depends on stable JSON contracts, not internal backend implementation details.

Benefits:

- Safer backend iteration.
- Reduced UI breakage.
- Clear frontend/backend boundary.
- Predictable renderer behavior.

### Electron Security Boundary

Meridian keeps privileged operations outside the renderer.

Main and Preload expose only controlled capabilities, reducing the risk of giving the UI direct access to Node.js or filesystem APIs.
