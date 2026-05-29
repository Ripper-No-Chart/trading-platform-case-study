# Interview Talking Points

## Short Pitch

I built a trading analysis platform composed of a Node.js/TypeScript backend and an Electron desktop app. The backend transforms external market data into normalized technical snapshots and stable JSON contracts. The desktop app consumes those contracts and renders an operational UI for pair analysis, scan workflows, operable/non-operable states and workspace management.

---

## Backend Talking Points

- Designed a backend pipeline that transforms raw market data into structured analysis snapshots.
- Used strict TypeScript and Zod to reduce contract and validation errors.
- Kept market integration encapsulated so the desktop app does not depend on raw provider data.
- Separated data acquisition, normalization, snapshot building and analysis output.
- Prioritized stable JSON contracts to avoid breaking the desktop client.
- Built the backend as an independent HTTP service deployable separately from the UI.

---

## Desktop App Talking Points

- Built Meridian as an Electron + React + TypeScript desktop app.
- Applied Main / Preload / Renderer separation to avoid exposing privileged APIs to the UI.
- Used Zustand for workspace, scanner and analysis state.
- Designed a UI that maps backend analysis into readable panels and workflow states.
- Added scan pairs as a sequential process to avoid aggressive backend requests.
- Handled loading, error and empty states as real product scenarios.

---

## Full Stack / System Design Talking Points

- The main challenge was keeping backend analysis and desktop UI aligned through stable contracts.
- I treated JSON output as an integration boundary, not an implementation detail.
- I prioritized maintainability by separating provider integration, normalization, domain logic and presentation.
- The system was designed around real workflow usage, not only technical calculation.
- Private repositories contain the implementation; this public case study documents the architecture and engineering decisions safely.

---

## Recruiter-Friendly Summary

Trading Platform is a technical case study showing experience with backend services, REST APIs, strict TypeScript, external data integration, JSON contracts, Electron desktop apps, React UI, state management and production-oriented architecture.

---

## Technical Strengths Demonstrated

- Backend architecture.
- TypeScript strict mode.
- API contracts.
- Data normalization.
- External integration encapsulation.
- Electron desktop architecture.
- React state management.
- UI workflow design.
- Error/loading/empty state handling.
- Security-aware public documentation.
