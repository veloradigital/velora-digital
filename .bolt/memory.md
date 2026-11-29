# Project memory

## Product intent & audience

- Professional service business operating online with on-site client visits; no physical storefront.
- Serves clients in Pune, PCMC, Chakan, and Maharashtra, India.
- Audience: local Indian clients seeking professional services; cares about Google Rich Results / SEO visibility.

## Brand personality & voice

- Tone inferred as professional, clear, and helpful.
- Contact phone: +91 89834 99404 (raw: 8983499404) — Indian formatting expected in user-facing displays.

## Visual design & UX direction

- Stack: Vite + React.
- JSON-LD schema injected into `<head>` on every page from one shared settings source.
- Service area text ("Chakan, Pune, PCMC and Maharashtra") appears in both the Contact page and footer, sourced from shared settings for consistency.
- Prefer centralized schema/settings so edits propagate automatically across pages.

## Decisions, constraints & rationale

- Must NOT include any physical street address in schema (no storefront); Google should not see a physical location.
- Schema `@type`: "ProfessionalService" or "Organization".
- Added `areaServed`: "Pune, Maharashtra, India" across Organization, ProfessionalService, and each Service page schema.
- Added `telephone` using site-wide number formatted as "+91 89834 99404" to satisfy Google Rich Results optional warnings.
- Rationale: single shared schema file keeps Organization, ProfessionalService, and per-Service schemas consistent and avoids drift.
- Goal: resolve Google Rich Results Test optional warnings for address/telephone/areaServed.

## Open questions & assumptions

- Assumption: shared settings drive schema, Contact page, and footer consistently (verify on future edits).
- Assumption: removing address and adding telephone/areaServed will clear optional warnings after deployment.
- Unknown: exact business name, full service offerings list, logo/brand identity details — confirm if needed for richer schema or UI work.