# CineMeow Feature Index & Roadmap
This page serves as the single source of truth for tracking the implementation status, architectural scope, and service dependencies for all CineMeow platform features.
> [!TIP]
> Before implementing any new feature, register it here with an allocated `FEAT-XXX` code, specify its target microservices, and link its design document.
---
## Status Legend
| Status | Badge | Definition |
| :--- | :---: | :--- |
| **Live** | `🟢 Live` | Fully implemented, tested, and running in production/staging. |
| **In Progress** | `🟡 In Progress` | Currently being implemented or under code review. |
| **Planned** | `🔵 Planned` | Requirements and acceptance criteria approved; ready for sprint backlog. |
| **In Design** | `🟣 In Design` | Architecture, data modeling, or API contract discussion underway. |
---
## Comprehensive Feature Catalog
| Code | Feature Title | Target Microservices | Status | Specification Doc |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **CM-000001** | Refactor Backend Services into a Parent Module | core service | `🔵 Planned` | [[Feature‐Refactor‐Backend‐Services‐CM‐000001]] |
| **CM-000002** | Refactor UI | `frontend-client`, `frontend-admin` | `🟢 Live` | [[Feature-Payment]] |
| **FEAT-003** | Cinema & Screen Topology Management | `cinema-service`, `admin-frontend` | `🟢 Live` | [[Feature-Cinema-Management]] |
| **FEAT-004** | Dynamic Showtime Scheduling Engine | `showtime-service`, `movie-service` | `🟢 Live` | [[Feature-Showtimes]] |
---
## How to Register a New Feature
When proposing a new capability:
1. **Assign an Identifier:** Allocate the next available sequential ID (`FEAT-011`, `FEAT-012`, etc.).
2. **Define Ownership:** Identify all affected microservices (e.g., `booking-service`, `frontend/admin-frontend`).
3. **Assign Initial Status:** Set to `🟣 In Design`.
4. **Create Specification:** Create a dedicated Wiki page named `Feature-<Name>` using the template below.
5. **Update Status:** As development progresses through PRs, update the badge to `🟡 In Progress` and finally `🟢 Live`.
---
## Feature Specification Template
Use this structure when creating individual `Feature-<Name>` Wiki pages:
```markdown
# Feature Specification: [Feature Name]
- **Feature ID:** FEAT-XXX
- **Status:** [🟣 In Design | 🔵 Planned | 🟡 In Progress | 🟢 Live]
- **Target Services:** [e.g., booking-service, payment-service]
- **Primary Owner / Author:** [Team / Tech Lead]
## 1. Overview & Business Value
[Brief description of what this feature does and why it is needed.]
## 2. Business Rules & Acceptance Criteria
- Rule 1: ...
- Rule 2: ...
## 3. Architecture & Affected Components
- **APIs Exposed:** `POST /api/v1/...`
- **Events Published / Consumed:** `ticket.booked.v1`
- **Database Schema Changes:** [New tables or migration scripts]
## 4. Sequence Diagram (Optional)
\`\`\`mermaid
sequenceDiagram
    participant User
    participant Gateway
    participant Service
    User->>Gateway: Request
    Gateway->>Service: Forward
\`\`\`
## 5. Security & Edge Cases
- Rate limiting considerations
- Failure fallbacks and idempotency guarantees