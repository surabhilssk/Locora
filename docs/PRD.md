# Property Commute Intelligence — Product Requirements Document

| Document field | Value |
|---|---|
| Product | Property Commute Intelligence (working title; branding TBD) |
| Version | 1.0 — proposed MVP baseline |
| Date | 2026-12-19 |
| Status | Draft for founder approval and implementation |
| Owner | Surabhil S Kumar |
| Initial market | Kochi, India — particularly professionals commuting to Kakkanad / Infopark |
| Product type | Software-first, web-based property decision intelligence |
| Intended readers | Founder, product designer, software engineers and Codex |

> This is the primary product specification for the initial development cycle. Requirements marked MUST are MVP release requirements unless explicitly assigned to an earlier technical milestone. SHOULD items are desirable but may be deferred. Future items are not authorized implementation work. Pricing, target metrics and timing are hypotheses, not validated forecasts.

## 1. Executive summary

People evaluating rental properties often compare rent, amenities and physical distances without understanding how a location will affect daily journeys, time spent traveling and monthly expenses. A property described as close to work might involve an inconvenient road network or a congested journey. Comparing multiple possible homes by manually checking maps, reconciling travel times and doing calculations is tedious.

The product turns shortlisted properties into a comparable, personalized decision report. Users specify their workplace and commute schedule, enter candidate homes, and receive route-based travel estimates, total recurring housing-and-commuting cost and time trade-offs.

**Positioning:** A property decision engine, not a listing marketplace.

**Initial promise:** Compare homes by the time and money it may take to live there, not just the advertised rent.

**Core differentiator:** A consistent comparison across multiple properties, personalized schedules, transparent formulas and clearly labeled assumptions; not proprietary traffic prediction, property recommendations or a guarantee of commute times.

### 1.1 Problem hypothesis

- Rent and proximity alone are incomplete measures of suitability.
- Commuting costs and lost time are difficult to compare consistently.
- Different directions and departure times can produce different journey estimates.
- Straight-line distances and marketing descriptions may differ materially from routed estimates.
- House hunters lack a convenient place to evaluate trade-offs without becoming mapping experts.

These are hypotheses to validate with target users; not claims that all real estate advertisements are misleading.

### 1.2 Product thesis

If users can enter a shortlist and understand the trade-off between rent, recurring travel cost and commute time within minutes, they will make more informed property decisions and may return to compare alternatives. A paid detailed report or B2B access could eventually monetize that value.

### 1.3 Product principles

1. Decisions before discovery: no need to own a property inventory.
2. Transparency over opaque scoring: show inputs, assumptions and formulas.
3. Estimates, not guarantees: distinguish predictions, user-entered costs and future observed data.
4. Software-first: no dependence on agents, vehicles, sensors or manual field verification in MVP.
5. Privacy by default: exact home and workplace locations are sensitive.
6. Lightweight architecture: implement the smallest usable end-to-end solution.
7. Trust over monetization: no sponsored ranking or hidden commissions.

## 2. Goals, non-goals and assumptions

### 2.1 Product goals

- Enable a first-time visitor to compare two or more homes without account creation.
- Provide personalized outbound and return commute estimates using supported routing data.
- Quantify the recurring residential cost and cumulative travel-time trade-offs.
- Explain results in language a nontechnical renter can understand.
- Validate if the comparison changes decision-making and whether users would pay for additional value.
- Establish reusable backend contracts for later browser-extension, API and mobile clients.

### 2.2 MVP non-goals

- A search engine or portal containing property inventory.
- Scraping listings, bypassing access controls, bulk geocoding or storing portal data.
- Automatic extraction, verification or grading of listing claims.
- Guaranteed predictions, real-time pedestrian congestion models or autonomous traffic prediction.
- Authentication, subscriptions, payments, affiliate integrations and server-side saved shortlists.
- Multiple workplaces, multiple commute modes in one comparison, multi-stop trip optimization.
- Public transit, walking, cycling and two-wheeler support at initial launch.
- Isochrones, neighborhood ranking, crime/safety scores, schools, lifestyle matching or property valuation.
- Mobile app, Chrome extension, broker dashboard, PDF export and public share links.
- An LLM explanation service, AI chatbot or complex recommendation model.

### 2.3 Explicit baseline decisions

| Decision | Proposed default | Rationale |
|---|---|---|
| First audience | Rental-seeking professionals with regular office journeys | Narrow validation population |
| Geography | Kochi / Infopark pilot, INR, Asia/Kolkata | Accessible local user research; not an architectural restriction |
| Platform | Responsive web app | Fast feedback; no installation |
| Session | Anonymous, in-memory browser state | Lower onboarding friction and privacy risk |
| Travel mode | Driving only at MVP launch | Verifiable traffic-aware integration and bounded scope |
| Schedule | One outbound departure and one return departure, explicit workdays per month | Avoid unsupported arrival-time promises |
| Property count | 2–5 for comparison; allow 1 draft | Meaningful compare action and bounded API usage |
| Route provider | Google Routes and Google Maps for initial integration | Established routing API; review coverage and contract before release |
| Cost inputs | Monthly rent and maintenance; user-entered daily round-trip travel expense | Avoid inventing fuel, fares, tolls or vehicle rates |
| Currency | INR, whole rupees in UI; fractional amounts accepted where needed | Consistency |
| Persistence | No server-side user or report persistence in MVP | Lower risk and implementation burden |
| Monetization | Free initial pilot | Validate demand before adding billing |

These decisions are proposed, not externally validated. Driving-only may exclude important Indian users; interviews and the route feasibility spike must assess whether it is adequate. Add supported modes only through an approved scope change, including provider limitations and billing impact.

## 3. Users and jobs to be done

### Persona A — relocating professional (primary)
Has shortlisted rentals around an IT park and needs to choose before moving. Wants realistic morning and evening travel estimates, predictable costs and less manual map checking.

**Job:** When I shortlist apartments for my new job, help me compare meaningful day-to-day trade-offs so I can choose with confidence.

### Persona B — hybrid worker (primary)
Commutes only a few times per week. May accept a longer commute for lower rent. Needs the model to use actual office frequency instead of assuming a five-day office week.

### Persona C — rent-sensitive commuter (primary)
Wants to determine whether lower rent is offset by transport expenses and time. Needs the ability to correct travel-cost assumptions rather than accept a generic score.

### Future persona — household with separate workplaces
Needs multiple destinations and weighted household preferences. Valuable, but excluded from the first implementation.

### Future buyer — relocation agency or real estate consultant
Needs repeatable, explainable client reports and potentially an API. Validate as a separate customer segment after consumer learning.

## 4. End-to-end journey

1. Visitor opens the landing page and understands the single value proposition.
2. Starts a comparison without signing in.
3. Defines one workplace using authorized address search or map selection.
4. Sets preferred morning departure, return departure, representative commute date and expected monthly office days.
5. Adds two to five properties with locations, rent, applicable maintenance and daily round-trip cost (if known).
6. Reviews assumptions, corrects uncertain map pins and requests comparison.
7. Backend validates input, resolves the two directional route batches and computes deterministic analytics.
8. Results show table, maps, per-property metrics, missing-data status and explanatory trade-offs.
9. Visitor changes property costs or commute frequency; local calculations are updated without new route calls when location/time inputs have not changed.
10. Visitor changes a location or departure time; old route results are marked stale until explicitly refreshed.
11. Visitor can clear the comparison and begin again. Refreshing or closing the tab may discard the current draft; tell users before they rely on it.

### 4.1 Interaction state model

```mermaid
flowchart LR
    A[Landing] --> B[Commute setup]
    B --> C[Property shortlist]
    C --> D[Review and compare]
    D --> E[Calculating]
    E --> F[Complete results]
    E --> G[Partial results]
    E --> H[Recoverable error]
    F --> C
    G --> D
    H --> D
    F --> I[Reset]
    I --> A
```

Draft -> validated -> calculating -> complete / partial / failed. A location, mode, representative date or departure edit invalidates the affected estimates. A cost or attendance edit alone does not. Late responses from superseded requests must not replace newer results.

## 5. Functional requirements (MVP)

Each ID is stable and must appear in implementation tickets, PR descriptions and acceptance tests. Requirement priority is MUST unless otherwise stated.

### FR-01 — Entry and onboarding
- Present the product purpose, representative output, estimate limitations and primary comparison CTA.
- An anonymous user can start immediately without registration, payment or personal contact details.
- Explain that the MVP requires rental inputs and initially calculates driving commutes.
- Example data must be labeled illustrative, distinct from a live analysis.

**Acceptance:** Given a new visitor, they can reach the commute setup without submitting personal identity details; sample values cannot appear as live estimates.

### FR-02 — Workplace location
- Collect one destination using approved autocomplete or manual map-pin selection.
- Store the selected coordinates / permitted location reference, user label, selection confirmation and input provenance for the active session.
- Allow editing and correction before comparison.
- Do not treat ambiguous text alone as a valid routable location.
- For a manual pin, communicate that the user should choose the actual usable entrance where possible.
- Prevent invalid latitude/longitude and empty destination.

**Acceptance:** A confirmed workplace pin enables the next step; ambiguous, invalid or unselected search input is rejected clearly; changing the location invalidates previous routes.

### FR-03 — Commute preferences
- Mode: driving is the only enabled MVP mode.
- Morning departure from home and evening departure from workplace; both required, local 24-hour time display or locale-appropriate equivalent.
- Representative date: choose a future supported calendar date, default to the next weekday with both departure times still in the future (based on Asia/Kolkata).
- Default departure suggestions: 09:00 and 18:00, editable. They represent departure, not desired arrival.
- Validate evening departure later than morning departure on the same representative date; return trips crossing midnight and overnight shifts are out of scope.
- Office attendance: integer days per month, range 0–31; suggest 22 with visible edit control and explanation. Zero is allowed for remote or exceptional months.
- Optional maximum acceptable one-way commute in minutes; positive integer, 1–240. If entered, evaluate each direction separately.
- Create timezone-aware timestamps using the selected local date; send appropriate RFC 3339 values to provider, not ambiguous locale strings.
- No automatic substitution of a past or unsupported date; show a clear validation message and allow correction.

**Acceptance:** A user can represent their hybrid-work schedule; dates/times convert correctly to UTC; invalid time order or past departures are blocked; a stated commute threshold is evaluated per direction.

### FR-04 — Property shortlist
- Add, edit, reorder and remove up to five candidates.
- Required inputs: property label, selected location, monthly rent.
- Optional inputs: maintenance, daily round-trip transport cost, listing URL and private note.
- Maintenance and travel cost are explicitly either known values (including zero) or unknown; blank MUST NOT silently equal zero.
- Optional listing URLs accept only safe HTTP(S) URLs. The application may display a link but MUST NOT automatically fetch it in MVP.
- Strongly discourage sensitive address details beyond a necessary location pin; no owner or landlord identity required.
- Distinct candidates may share the same location and differ in price; warn about possible duplicates, do not block genuinely different units.
- Entered rent and amounts must be finite, non-negative and within documented sanity limits (initial: ₹0–₹10,000,000 per monetary input).
- Comparison action requires 2–5 valid candidates; one is allowed as a draft.

**Acceptance:** Exactly two valid candidates enable compare; a sixth is rejected; removing a candidate does not misattribute any remaining result; ₹0 is distinct from missing data.

### FR-05 — Route analysis
- For each property, compute an outbound driving route at the morning departure and a return route at the evening departure; do not double one-way estimates.
- Use the user-selected date, time and timezone. Request traffic-aware duration where supported, along with distance and provider status.
- Prefer two bounded route-matrix calls: N properties -> one workplace in morning; one workplace -> N properties in evening.
- Route matrices are billed by origin-destination elements. Cap comparisons at 10 route elements (5 × 2), before any optional detailed-route request.
- Map responses to stable property IDs using matrix indices; do not assume result order.
- Record route mode, requested departure timestamp, estimate generation timestamp, distance and duration when returned, and route state; retain only within provider-permitted scope and active session.
- A no-route, unsupported date, provider refusal, quota limit, network failure or missing field must return an explicit status, not fabricated values.
- If traffic-aware estimation is unavailable, do not silently label a static duration traffic-aware. Show an unavailability state or explicitly labeled static fallback only if supported and validated for the MVP.
- Bound provider requests, enforce backend quota, timeouts and concurrency limits; prevent unrestricted public proxy behavior.
- Use provider test doubles in CI; no real credentials or external API calls in automated tests.

**Acceptance:** Three properties create six route elements across the two directions; reversed matrix order still maps correctly; missing return route prevents cumulative commute metrics for that property; other candidates remain usable.

### FR-06 — Commute analytics
For each candidate, derive where data is present:
- Morning duration and distance; evening duration and distance.
- Total daily two-way duration.
- Monthly/annual commute hours.
- Monthly transportation cost and total known recurring housing-and-commuting cost.
- Monthly/yearly time saved relative to an explicitly selected reference candidate.
- Monthly cost difference relative to the reference.
- Threshold match state, if configured: within, exceeds, or unknown.

Use the formulas and missing-data policy in Section 6. No discretionary ranking score, hidden weights or estimated property valuation.

**Acceptance:** Known inputs produce exact expected test results; missing fields preserve unknown state; calculations do not depend on candidate order; changing monthly attendance updates derived quantities without calling routing API again.

### FR-07 — Comparison results
- Show prominent per-property monthly cost and monthly commute time, followed by morning and evening detail.
- Present a side-by-side responsive comparison table and/or cards with consistent row labels.
- Sort by monthly commute, known modeled monthly cost or entered rent; unknown values sort last and do not receive an artificial rank.
- Default display follows entry order. Select a baseline candidate explicitly (default first entered, visibly labeled). Change baseline without new route analysis.
- Show one or more neutral insights: lowest known modeled monthly cost, shortest estimated commute among complete routes, and baseline trade-offs.
- No absolute 'best property' claim. Ties at displayed precision must be shown as ties rather than declaring a unique winner.
- Show each incomplete route's status and allow retry; if none are complete, display a failure state with actionable guidance.
- State the comparison's date, mode, departure times, monthly office-day assumption and estimate timestamp.
- State that only modeled, entered costs are included: no utilities, deposits, brokerage, loan payments or other living expenses unless explicitly in a later release.

**Acceptance:** Users can explain why one apartment costs more but saves time; unavailable details are shown as 'Not available', not zero; responsive layout permits two or more candidates to be compared at mobile widths.

### FR-08 — Map
- Show confirmed workplace and candidate markers using a provider-compliant map; marker selection synchronizes with the comparison table.
- Fit visible markers to the viewport; provide accessible text location details.
- Display one selected directional route on explicit request if permitted and within the detailed-route quota. Do not fetch paths for all candidates automatically. Route matrix results alone are not route polylines.
- A detailed route request, when enabled, must use the same date, mode and destination direction as the comparison; if the provider returns different duration, label the detail as separately computed.
- If map or detail fails, preserve the numerical comparison. No misleading straight-line path drawn as a driving route.
- Follow provider map display, attribution and content-handling rules.

**Acceptance:** Markers correspond to the correct candidate; selecting property updates focus; blocked map scripts do not prevent the table from functioning; details do not spawn uncontrolled API calls.

### FR-09 — Edit, reset and anonymous session
- Retain draft in browser memory across in-app steps; no server persistence or location-bearing URL query strings.
- Allow back/edit, reset with appropriate confirmation if data exists, and explicit recalculation for changed route inputs.
- Costs and attendance are locally recalculable with unchanged routes.
- Cancel or ignore superseded results; disable repeated submissions while a comparison is pending.
- Route estimates refreshed by explicit user action, not background polling.
- Provide a clear notice that reload/closing may lose the draft.

**Acceptance:** Editing rent updates totals immediately; changing a destination triggers a visible stale state; clear comparison removes local in-memory data and results.

### FR-10 — Feedback and pilot measurement
- Optional feedback immediately after results: usefulness, whether it changed a decision, and short free text; avoid collecting precise addresses or contact details in free text.
- Measure funnel events without precise locations, property names, URLs, full responses or free-text data in analytics.
- Use a privacy-conscious analytics implementation and disclose its purpose; nonessential tracking default off until consent/legal review where applicable.
- Pilot feedback can initially be collected manually through interviews if analytics is not ready; never block comparison completion on feedback.

**Acceptance:** Comparison is usable without consent to optional analytics; feedback errors do not destroy results; logs and analytics payload tests contain no location or credential fields.

## 6. Business logic and numeric rules

### 6.1 Canonical units

- Distance: integer meters from provider.
- Duration: non-negative seconds (integer precision after parsing provider values).
- Cost: integer INR paise internally to avoid floating-point currency errors.
- Attendance: integer days/month.
- Timezone: IANA identifier `Asia/Kolkata`.
- Timestamps: ISO 8601 / RFC 3339, with UTC transport representation and human-readable local display.
- Comparisons use unrounded inputs; round only presentation. UI displays minutes to nearest minute, hours to one decimal, currency to INR precision appropriate to the input. Show 'about' or '~' for derived route predictions.

### 6.2 Calculation model

Define per property:

| Symbol | Definition |
|---|---|
| O | Morning outbound duration in seconds |
| R | Evening return duration in seconds |
| D | Office days per month |
| RENT | Monthly rent in paise |
| M | Monthly maintenance in paise (known or unknown) |
| T | Estimated daily round-trip commute expense in paise (known or unknown) |
| B | Reference property |

```text
daily_commute_seconds = O + R
monthly_commute_seconds = (O + R) * D
annual_commute_seconds = monthly_commute_seconds * 12

monthly_commute_cost = T * D
modeled_monthly_cost = RENT + M + monthly_commute_cost

time_saved_vs_B_seconds = B.monthly_commute_seconds - monthly_commute_seconds
cost_delta_vs_B = modeled_monthly_cost - B.modeled_monthly_cost
annual_time_saved_vs_B_seconds = time_saved_vs_B_seconds * 12
```

Positive time saved indicates fewer commute seconds than the baseline. Positive cost delta means more expensive. Negative values must be phrased appropriately (e.g., 'adds 8 hours/month', 'costs ₹1,000 less'), not 'saves -8 hours'.

- If D > 0, daily and aggregate times require both O and R. If either route is missing, mark aggregate times unknown; display available one-way data separately.
- If D = 0, monthly/annual commute time and travel cost are zero by definition even if route data or T is unknown; daily estimates may still be unknown. Label '0 office days/month'; don't use it to imply a zero-minute physical route.
- If D > 0 and T is unknown, monthly travel cost is unknown. No default fare or fuel figure.
- If M or monthly travel cost is unknown, full modeled total is unknown. Optionally show entered known subtotal with an explicit 'partial cost' label; never rank that as full cost.
- Baseline deltas are unknown when either side lacks required data.
- A commute threshold is satisfied only when both known directions are at or below it. If either known direction exceeds it, show exceeds; otherwise if a direction is missing, show unknown.
- Annual estimates assume 12 identical modeled months. No seasonality, holidays, work absences, traffic evolution or real annual forecasts.
- Time is not monetized automatically; no implicit salary or value-of-time estimate.

### 6.3 Worked test fixture (illustrative; no live geographical claims)

D = 22 office days, A is reference.

| Input / result | A | B | C |
|---|---:|---:|---:|
| Rent | ₹12,000 | ₹16,000 | ₹14,000 |
| Maintenance | ₹1,000 | ₹1,500 | ₹1,000 |
| Daily round-trip cost | ₹150 | ₹40 | ₹90 |
| Outbound | 55 min | 15 min | 30 min |
| Return | 65 min | 20 min | 40 min |
| Monthly commute | 44.0 h | 12.8 h | 25.7 h |
| Monthly travel cost | ₹3,300 | ₹880 | ₹1,980 |
| Modeled monthly cost | ₹16,300 | ₹18,380 | ₹16,980 |
| Monthly time saved vs A | — | 31.2 h | 18.3 h |
| Annual time saved vs A | — | 374.0 h | 220.0 h |
| Monthly cost difference vs A | — | +₹2,080 | +₹680 |

B's exact monthly time is 770 minutes, not 12.8 × 60; annual time is based on unrounded values. Test fixtures MUST preserve exact units.

### 6.4 Estimate integrity

Do not infer statistical confidence or percentile travel time from a single requested forecast. The report represents estimates for one selected representative date per comparison. Traffic conditions, road closures, entrances, weather and departure deviations may change actual journeys. A future historical distribution requires separately permitted, sufficiently sampled observations and methodology.

## 7. Screens and information architecture

| Screen / route (illustrative) | Essential content | Key state |
|---|---|---|
| `/` | Value proposition, product example, start CTA, short disclaimer | Example vs live |
| `/compare` setup | Workplace search/pin, commute schedule and office-day inputs | Empty, invalid, valid |
| `/compare` shortlist | Editable property cards, costs, map selection, add/remove | 1–5 draft properties |
| `/compare` review | Summary, known/unknown cost inputs, submit | Ready, invalid |
| `/compare` results | Map, comparison table, insights, baseline selector, status | Loading, complete, partial, stale, error |
| `/privacy` | Data handling, third-party routing and analytics disclosure | Accessible from comparison |
| `/about-estimates` | Calculation method, limitations and provider attribution as required | Accessible from results |

Implementation may use state transitions rather than separate URLs for each step. Do not expose precise locations in path or query parameters.

### 7.1 Design direction
- An original premium, practical property-analysis interface rather than a clone of an existing marketplace.
- Typography and spacing support scanning; lead with time and cost, not decorative metrics.
- Desktop: map and comparison with visible labels and non-overlapping controls.
- Mobile: form-friendly steps, stacked comparable cards or horizontal table with sticky row labels; no page-level overflow.
- Keep results understandable without the map, color, icons or chart interaction.
- Use color semantically and pair it with text. Avoid implying safety or favorable investment.
- Prioritize reusable input controls, property card, metric row, error panel and map marker components.
- Use visible focus, properly associated labels, keyboard navigation, accessible errors and contrast consistent with WCAG 2.2 AA as a target.

## 8. Data model (logical, not database commitments)

MVP uses typed in-memory session state and shared validated API DTOs. No database migrations required until persistence is approved.

| Entity / object | Fields and purpose |
|---|---|
| LocationInput | user label, selection type, lat/lng or approved provider location reference, confirmation |
| CommutePreferences | representative local date, timezone, outbound/return times, driving mode, officeDaysPerMonth, optional threshold |
| PropertyCandidate | stable opaque clientPropertyId, label, location, rentPaise, maintenancePaise nullable, dailyTravelCostPaise nullable, safe optional URL, optional note |
| ComparisonRequest | schema version, workplace location, commute route preferences, 2–5 candidate IDs and locations only |
| RouteLeg | property ID, direction, status, departureTimestamp, durationSeconds nullable, distanceMeters nullable, estimate timestamp, provider and traffic basis |
| ComparisonResult | request ID, route status summary, per-candidate legs; analytics derived locally and/or in shared pure functions |
| ComparisonViewState | local candidates/preferences/costs, active baseline, route response, request state, stale flag |
| FeedbackEvent | optional answer fields, no location payload |

Privacy boundary: route request need not contain rent, note, listing URL, property label or personal identity. Build separate DTOs for private local state and provider/server request payload. Unique candidate IDs within a request are required. Provider content is not a reusable property dataset.

### 8.1 V1 persistence proposal (deferred)

User, Workspace/Shortlist, UserLocation, Candidate, CommutePreference, Comparison metadata and Feedback. Use PostgreSQL / Drizzle when saved shortlists become a validated requirement; PostGIS when approved location queries require it. Store user-created data only as permitted and keep raw third-party content outside persistence unless an explicit permitted storage policy exists. Define consent, access, retention/export/deletion and actual licensing requirements before introducing tables.

## 9. Proposed API contract and architecture

### 9.1 Stack baseline
- Next.js + React + TypeScript strict mode; Tailwind CSS and shadcn/ui where useful.
- Express.js API on Bun; Turborepo workspace.
- Shared Zod schemas, types and pure calculations; generate OpenAPI operation schemas from contract definitions and expose Scalar documentation for development.
- Google Routes API server integration; Google Maps JavaScript API and authorized Places autocomplete for browser UX.
- PostgreSQL/Neon, Drizzle, PostGIS and Better Auth deferred until product scope requires storage or identity.
- Vitest for shared/domain and API tests; Playwright for browser flows; CI lint/typecheck/test/build.
- No Redis, background queues, microservices, AI model, custom routing engine or database dependency for MVP.

### 9.2 Suggested structure

```text
property-intelligence/
  apps/
    web/
    api/
  packages/
    contracts/   # shared schemas/types
    domain/      # pure commute analytics
  docs/
    PRD.md
    ARCHITECTURE.md
    ROADMAP.md
    decisions/
  AGENTS.md
  README.md
  package.json
  turbo.json
```

Use an adapter interface (`RoutingProvider`) with typed route-matrix and optional route-detail methods. Business calculations must not import Express, React or a third-party SDK. HTTP controllers validate input, delegate to services and serialize results. Provider adapter maps provider-specific fields/status to internal contracts.

```mermaid
flowchart TD
  W[Next.js web] -->|validated comparison request| A[Express API]
  W --> D[Shared domain analytics]
  A --> C[Comparison orchestrator]
  C --> R[Routing provider interface]
  R --> G[Google Routes API]
  W --> M[Provider-compliant map and location selection]
  C --> A
```

### 9.3 Initial endpoints

| Endpoint | Purpose | MVP authorization |
|---|---|---|
| GET /health | Liveness only; no provider check on each hit | Public |
| POST /v1/comparisons | Validate and execute bounded outbound/return route matrices | Public with anonymous abuse protection |
| POST /v1/routes/detail | One selected leg, validated and quota-limited | Public with same controls; only if map path feature enabled |
| GET /openapi.json | Generated API schema | Development or intentionally exposed |
| GET /docs | Scalar interactive API docs | Development or intentionally exposed |

No GET-by-comparison-ID or user CRUD until actual persistence exists. A request ID is a correlation ID, not a retrieval token or authentication credential.

### 9.4 Example request (illustrative locations, not real travel claims)

```json
{
  "schemaVersion": 1,
  "workplace": {"lat": 10.015, "lng": 76.362},
  "routePreferences": {
    "mode": "DRIVE",
    "representativeDate": "2027-01-04",
    "timeZone": "Asia/Kolkata",
    "outboundDeparture": "09:00",
    "returnDeparture": "18:00"
  },
  "properties": [
    {"id": "property-a", "location": {"lat": 10.021, "lng": 76.345}},
    {"id": "property-b", "location": {"lat": 10.035, "lng": 76.376}}
  ]
}
```

Example date is for illustration; tests use a controlled clock and relative future dates, not a permanently hardcoded date.

```json
{
  "requestId": "example-request-01",
  "status": "partial",
  "estimatedAt": "2026-12-19T14:00:00Z",
  "properties": [
    {
      "id": "property-a",
      "outbound": {
        "status": "ok",
        "departureAt": "2027-01-04T03:30:00Z",
        "durationSeconds": 1500,
        "distanceMeters": 5500,
        "trafficBasis": "traffic_aware"
      },
      "return": {
        "status": "ok",
        "departureAt": "2027-01-04T12:30:00Z",
        "durationSeconds": 2100,
        "distanceMeters": 5700,
        "trafficBasis": "traffic_aware"
      }
    },
    {
      "id": "property-b",
      "outbound": {
        "status": "no_route",
        "departureAt": "2027-01-04T03:30:00Z",
        "durationSeconds": null,
        "distanceMeters": null,
        "trafficBasis": null
      },
      "return": {
        "status": "ok",
        "departureAt": "2027-01-04T12:30:00Z",
        "durationSeconds": 1200,
        "distanceMeters": 3000,
        "trafficBasis": "traffic_aware"
      }
    }
  ]
}
```

Route statuses: `ok`, `no_route`, `unavailable`, `unsupported`, `timeout`, `quota_exceeded`, `provider_error`. Comparison: complete if all legs usable, partial if at least one leg usable but not all, failed if none usable. A valid provider response reporting no route is not inherently an HTTP transport failure. Traffic basis: `traffic_aware`, `static` (only if explicitly implemented), or null. Invalid success payloads are provider errors.

Error envelope: `{ "error": { "code": "...", "message": "...", "requestId": "...", "fieldErrors": [...] } }`. HTTP 400 invalid input; 429 local quota; 502 upstream invalid/unavailable according to mapping; 503 configured service unavailable; 504 upstream timeout when no usable partial response. Use 200 for complete/partial valid domain results and valid all-no-route results with appropriate result status. Document the final mapping in OpenAPI; no raw upstream error body or key leakage.

## 10. Mapping integration, cost and terms

### 10.1 Feasibility spike before feature build
- Use three founder-selected, non-sensitive public example property/office areas, not personal addresses.
- Confirm geocoding and routing coverage around the pilot market.
- Confirm driving traffic-aware outbound/return predictions for future departure times.
- Test rush vs non-rush representative departure patterns and inspect variation; do not assert route accuracy without observed data.
- Test no-route and unsupported configurations.
- Confirm matrix entry ordering, units, status parsing and provider billing category.
- Establish whether map route details and permitted session display match the provider terms.
- Record trade-offs in an ADR and decide proceed/revise before building UI.

### 10.2 API usage model
For N properties, one workplace and two directions, expected matrix elements per analysis = 2N. At the five-property cap, 10 elements. A route detail is a separate request; autocomplete, map loads and geocoding may have their own billing.

- Budget in charged units per SKU, not simply HTTP calls.
- Set Google Cloud billing alerts, API quotas and application-level rate limits.
- An initial operational proposal: up to 5 successful comparison attempts per anonymous client/hour and 2 detail requests per comparison; adjust after pilot. Enforce attempts and global concurrency independently, not solely per-IP.
- Reject oversize input before upstream calls. Apply shared deployment-aware rate limiting (gateway or hosting platform for scaled instances; document limitations of any local development limiter).
- Use single-flight / front-end submit guards to avoid duplicate billable requests from accidental repeats. Do not implement persistent routing-result caching without documented authorization.
- Separate browser map/autocomplete keys from server credentials; restrict browser keys by authorized origin/API and server keys by feasible application/IP/API restrictions.
- Set test keys/projects and production keys separately. Never commit keys or include server keys in frontend builds.
- Do not assume free quotas or pricing eligibility; confirm current pricing, free allowances and applicable contract for the actual billing account before launch.
- Usage records should contain request ID, operation, units, duration and outcome only; not coordinates or full URLs.

### 10.3 Provider content policy
Review actual Google Maps Platform applicable terms before external release. Store, cache, prefetch, index, redistribute and display provider content only as authorized, including derived dataset considerations. Use appropriate provider map and attribution for displayed route content. Do not use generated Google route estimates to manufacture a redistributable location dataset or historical commute benchmark without permission. Use a provider adapter to support later alternatives, but verify each provider's license independently. This PRD does not establish permission to store or redistribute third-party content.

Official implementation references:
- Routes API: https://developers.google.com/maps/documentation/routes
- Route matrix: https://developers.google.com/maps/documentation/routes/compute_route_matrix
- Traffic preferences: https://developers.google.com/maps/documentation/routes/config_trade_offs
- Usage and billing: https://developers.google.com/maps/documentation/routes/usage-and-billing
- India pricing: https://developers.google.com/maps/billing-and-pricing/pricing-india
- Routes policies: https://developers.google.com/maps/documentation/routes/policies

These links are starting points. Verify current availability, fields, pricing, restrictions and applicable terms when implementing.

## 11. Nonfunctional requirements

Targets below are proposed acceptance budgets for pilot testing, not achieved service guarantees.

| ID | Category | Requirement / verification |
|---|---|---|
| NFR-01 | Responsiveness | Form edits and analytics complete under 200 ms p95 on typical pilot devices, without network requests for local cost edits. |
| NFR-02 | Route latency | Target p95 analysis < 10 seconds for 2–5 properties when provider responsive; show progress immediately; hard application request budget initially 20 seconds; handle timeout/partial. |
| NFR-03 | Reliability | No unhandled errors for valid/invalid or partial upstream responses; bounded concurrency and deadlines; retry only transient safe failures where budget permits, never retry invalid input or quota exhaust blindly. |
| NFR-04 | Compatibility | Test current Chrome, Safari, and representative Android/iOS viewport sizes; responsive at 320 px minimum. |
| NFR-05 | Accessibility | Keyboard operation, labels, focus management, contrast, non-color indicators, readable error/live status, map-independent comparison. |
| NFR-06 | Security | HTTPS in deployed environment, server-only secrets, strict body schema/size, restricted CORS, safe URL handling, origin-aware protections, rate and budget limiting; no arbitrary server URL fetching. |
| NFR-07 | Privacy | Anonymous in-memory state, no persistent precise location history in app or analytics, explicit third-party disclosure, minimal operational logs, no secrets/location in traces. |
| NFR-08 | Maintainability | TypeScript strict, shared pure domain logic, typed adapter, documented configuration, no unnecessary infrastructure. |
| NFR-09 | Observability | Request correlation, error categories and aggregate p50/p95 latency, comparison success/partial/failure ratios and upstream unit consumption without raw request data. |
| NFR-10 | Testing | Passing unit/API/end-to-end tests for happy path, invalid/partial data, date conversion, cost recalculation, quota and failure cases. |
| NFR-11 | Deployment | Reproducible Bun workspace setup, pinned compatible dependencies/lockfile, isolated environment variables, CI on every change, smoke test post-deploy. |
| NFR-12 | Internationalization readiness | INR and Asia/Kolkata configured as defaults, not scattered constants; location/timezone capability represented explicitly. No global launch in MVP. |

### 11.1 Privacy and abuse model
- Precise home/work coordinates can reveal a user's routine. Minimize collection, transfer only routing-relevant inputs, never send raw coordinates to product analytics.
- Explain what is sent to mapping providers, why, and applicable data handling; review hosting/provider logs and analytics defaults.
- No public reports, user profile, contact request or publicly accessible stored journeys in MVP.
- Avoid logging raw request/response bodies, URL query data, header credentials or autocomplete text. Redact errors from dependencies.
- Keep security/rate-limiting data minimal with a short documented expiry; aggregate metrics where possible. No unnecessary device fingerprinting.
- Set `Cache-Control: no-store` for personalized comparison responses where applicable; prevent service-worker storage of sensitive payloads.
- Add privacy policy, support contact and error reporting before public pilot; perform appropriate privacy, contractual and security review for the chosen operating market. No unsupported claim of legal compliance.

## 12. Edge cases (required test coverage)

| Scenario | Expected behavior |
|---|---|
| Empty workplace, invalid coordinates, unconfirmed places | Block submit; show field-level error |
| One property or more than five | Draft allowed for one; comparison rejected; sixth prevented |
| Duplicate candidate ID | Reject request |
| Same location, different rents | Allow distinct candidates; optional duplication hint |
| Past date / departure, overnight schedule | Validate with clear correction |
| Zero rent or paid-by-employer travel | Accept genuine 0; distinguish unknown |
| Zero office days | Aggregate time/travel cost 0; daily route remains separately displayed |
| Unknown maintenance/travel expense | Unknown modeled total when applicable; no fabricated zero |
| One route missing | Display leg available; aggregate unknown if D > 0 |
| All routes unavailable | Explicit failed/no-route state; no false winner |
| Matrix entries arrive out of order | Correct candidate-direction mapping |
| Provider returns malformed or negative duration | Mark provider error; no invalid arithmetic |
| Rate limit or exhausted quota | Explain temporary limitation; no blind auto-retry |
| Network interruption / timeout | Preserve draft; manual retry |
| Double click / rapid edits | Guard duplicate request; ignore stale response |
| Cost or office days edited after results | Local recomputation; no new route call |
| Location/time edited after results | Mark previous routes stale; require refresh |
| Tie at display precision | Show tied insight; no false unique winner |
| Map SDK/ad blocker failure | Text comparison remains available |
| Listing URL javascript: or malformed | Reject/sanitize; never fetch |
| Mobile narrow viewport | No inaccessible content; usable edit and comparison |
| Reset while request pending | Clear state; old response ignored |
| Provider changes billing or terms | Pause integration expansion; review configuration/ADR |

## 13. Quality and release test strategy

- **Unit:** all formulas using exact integer units, missing data, zero attendance, baseline sign, threshold equality, annualization, local-date conversion, validation boundaries.
- **Provider adapter:** mocked route matrix elements, out-of-order results, partial stream, missing indices, status errors, malformed field, timeout and cancellation.
- **API integration:** request schema, 2–5 cap, body size, unique IDs, HTTP mapping, response schema, rate limit, correlation ID, no secret/coordinate logs, provider-call count.
- **End-to-end:** anonymous flow from landing to two-property results, edit costs without rerouting, change time with stale status, partial results, retry/reset, responsive/keyboard core path.
- **Manual feasibility:** run approved live API cases only under explicit budget; inspect actual route data, verify map attribution and error handling.
- **Accessibility:** automated scan plus keyboard and screen-reader spot checks; do not rely on automated scans alone.
- **CI gate:** lint, type-check, unit/integration tests, build, critical end-to-end tests on mock provider. No production key required in CI.

Critical acceptance fixtures: Section 6.3 must pass exactly in canonical units; 2-property request produces 4 matrix elements; max 5 produces 10; zero office-days behavior remains deterministic; partial status cannot masquerade as success for missing legs.

## 14. Success metrics and discovery plan

All numerical targets are founder hypotheses, not established benchmarks or current results.

### 14.1 Discovery (before investing in all screens)
Interview 10–15 target renters and at least 3 potential relocation consultants/brokers. Use people actively searching or recently relocated. Ask about their last real search, manual tools, decision criteria, time/cost surprises and whether the comparison would change their choice. Avoid leading questions; show a manually prepared example with clear assumptions and request behavioral evidence.

### 14.2 Pilot (first 30–50 targeted users)
| Signal | Proposed target | Definition |
|---|---|---|
| Activation | >= 60% of started comparisons | Valid 2–5 candidate comparison submitted within session |
| Completion | >= 80% of submitted comparisons | At least two candidates with both usable route legs |
| Decision usefulness | >= 60% of responding activated users | Reports that comparison meaningfully changed/clarified choice |
| Repeat comparison | >= 20% of responding users | Returns for another shortlist or reports a second comparison during pilot; do not force identity tracking |
| Willingness to pay | At least 5 credible paid-intent signals | User agrees to a specified pilot price or accepts a future detailed report offer, not generic interest |
| Cost viability | Within founder-approved test budget | Measured API + hosting cost and units per complete comparison |
| Quality | Zero known critical defects or sensitive-location leaks at release | Verified QA and redaction tests |

Proposed events: comparison_started, setup_completed, candidates_ready, analysis_requested, analysis_completed, analysis_partial, analysis_failed, cost_edited, comparison_reset, feedback_submitted. Properties: count bucket, duration bucket, route outcome, app version; never exact user inputs, location or listing URLs. Aggregate where possible and make optional analytics consent-aware.

### 14.3 Decision gates
- Proceed from technical spike only if coverage and billing are workable for the initial pilot.
- Proceed from pilot to V1 only if decision usefulness and credible demand justify expansion.
- If driving-only excludes primary users, prioritize supported travel-mode feasibility before monetization.
- If users prefer a browser extension over manual entry, test that workflow separately before extracting listings.
- If users already solve the problem adequately using maps, investigate differentiated report/personalization or pause; more features are not automatically the answer.

## 15. Monetization strategy (post-validation)

No payment integration in MVP. Explore in order based on evidence:
1. Free comparison tool to validate distribution and decision value.
2. One-time detailed report / extended comparison, proposed ₹99–299 pricing experiment.
3. Professional subscription for relocation consultants, proposed ₹999–2,999/month testing range.
4. Licensed location intelligence API or white-label workflows for organizations, usage or contract pricing subject to provider content licenses.

Track contribution economics: net collected revenue minus provider units, infrastructure, payment charges, support and acquisition expenses. Pricing is an experiment, not financial forecast. Avoid paid rankings or overriding objective results for commercial relationships.

## 16. Delivery plan and implementation backlog

Estimates assume focused solo development supported by Codex, subject to feasibility and integration complexity. Do not implement later milestones prematurely.

| Milestone | Scope and acceptance output | Estimate |
|---|---|---|
| M0 — Discovery & product definition | Validate workflow; approve PRD, initial constraints, budget and pilot audience | 2–4 days plus interviews |
| M1 — Technical spike | Bun CLI, adapter, two directional matrix queries on approved sample locations, pure analytics fixture, ADR; live tests only with approved key/budget | 2–4 days |
| M2 — Foundation | Turborepo, web/API/contracts/domain packages, CI, env examples, mock provider, OpenAPI/Scalar, health endpoint | 3–5 days |
| M3 — Core API/engine | FR-03/05/06 schemas, routing orchestration, cost logic, errors, quota, tests and integration docs | 4–6 days |
| M4 — Web experience | FR-01–04/06/07/09 onboarding, shortlist and comparison, mock and actual adapter integration | 5–8 days |
| M5 — Map and quality | FR-08, optional feedback/analytics, accessibility, privacy, edge cases, deployment readiness | 4–6 days |
| M6 — Limited pilot | Deploy with restricted API usage, smoke tests, feedback sessions, metrics and release decision | 1–2 weeks including learning |

M1 is a separate proof of concept or isolated workspace. Do not promote temporary CLI decisions into production architecture without an ADR.

### 16.1 Initial actionable tickets
| ID | Task | Depends on | Done when |
|---|---|---|---|
| T01 | Document routing coverage, mode and billing policy | M0 | ADR + test sample + budget decision |
| T02 | Implement pure canonical-unit analytics | T01 contract decision | Fixture and missing-data tests |
| T03 | Implement route provider and mock provider | T01 | Correct two-direction mapping + failures |
| T04 | Add CLI feasibility demo | T02/03 | Readable real/mock comparison with documented limits |
| T05 | Bootstrap monorepo and CI | T04 go decision | Build/lint/typecheck/tests from root; README |
| T06 | Shared schemas and comparison endpoint | T05 | Contract/OpenAPI and invalid/partial tests |
| T07 | Quota, safe diagnostics, credentials | T06 | Cost/abuse tests and configuration |
| T08 | Compare setup and candidate form | T06 | Valid anonymous draft and map selection |
| T09 | Result view and local recomputation | T02/08 | Baseline, trade-offs, known/unknown units |
| T10 | Map markers / detail | T07/09 | Selection/error/attribution verified |
| T11 | Privacy, accessibility and pilot feedback | T08–10 | Required screens, redaction and keyboard path |
| T12 | Deployment and pilot readiness | T07–11 | CI green, smoke test, checklist signed off |

## 17. Direction after MVP (not implementation scope)

**V1 (validated consumer utility):** authentication, user-owned saved shortlists, opt-in secure sharing, additional supported travel modes, multiple destinations, departure/arrival improvements, and permitted report export. Define separate requirements and revisit storage/provider licensing.

**V2 (location intelligence):** commute isochrones with valid mode/coverage, nearby amenities, cost and lifestyle filters, independent listing claim comparison. Avoid calling estimates 'verification' unless there is a defined observed methodology.

**V3 (distribution):** original Chrome extension with explicit user-triggered analysis, minimal host permissions, permitted listing inputs, and portal-specific terms review. Do not automate bulk collection.

**V4 (observed travel and B2B):** opt-in field observations with consent, aggregation thresholds, quality controls and privacy review; independently licensed APIs and professional accounts. No public release of precise traces or prohibited provider-derived datasets.

## 18. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Free map tools already adequate | Adoption | Test decisions changed, not generic interest |
| Incomplete traffic or entrance coverage | Trust | Confirm pins; label provider estimates; show unavailable state |
| Driving-only misses actual Indian commute modes | Adoption | Interview first; add mode only following feasibility approval |
| Route API costs / abuse | Margin | Cap properties/units, explicit actions, quotas, budget alerts and measurement |
| Third-party licensing limits | Expansion | Provider adapter; no forbidden persistence/redistribution; review terms before V1 |
| Infrequent rental search | Revenue retention | Test one-time report and professional licensing separately |
| Unknown travel expenses | Misleading ranking | Explicit unknown, user inputs, partial totals and no false winner |
| Precise address disclosure | Privacy | Minimal transfer, in-memory session, redaction, no public sharing |
| Overengineering via coding agent | Timeline | Scope locks, stable IDs, small tickets, evidence-based completion |
| Limited market sample | Strategy | Treat local pilot results as hypotheses, not global proof |

## 19. Definition of Done and release checklist

A feature is done when:
- Relevant FR/NFR IDs and acceptance criteria are satisfied.
- Types, schemas, tests, documentation and error paths are updated.
- Lint, type-check, tests and build succeed, or actual blockers are documented (never claim unrun tests passed).
- New dependencies are justified; secrets absent; provider use is bounded.
- UI states tested for loading/empty/error/partial and accessibility where applicable.
- No out-of-scope feature introduced.

MVP release requires:
- M1 feasibility decision recorded.
- All mandatory FRs and NFRs either pass or are explicitly descoped by founder with rationale.
- End-to-end anonymous comparison works with two or more independently verified inputs.
- Route costs and personal-information flows reviewed.
- Restricted keys, usage quotas, budget alerts and deployment config verified.
- Privacy notice, method explanations, estimate timestamps and provider attribution available.
- Core formulas and partial-result behavior verified against fixtures.
- User testing protocol and feedback route ready.
- Rollback path and support contact established; no critical known defects.
- Founder reviews the first real comparison before inviting external pilot users.

## 20. Codex implementation workflow

### 20.1 Repository operating instructions
Copy this document to `docs/PRD.md`. Add `AGENTS.md` to repository root with the following guidance, adapting commands after the scaffold exists:

```markdown
# AGENTS.md

Read docs/PRD.md and any architecture decisions before implementation.
Treat MUST requirements and approved decisions as the source of truth.
Implement only the assigned ticket and its acceptance criteria.
Do not silently expand scope or choose major dependencies; document
trade-offs and ask for clarification on consequential conflicts.

Use strict TypeScript, Bun and the chosen monorepo setup.
Keep domain analytics pure; validate boundaries using shared schemas.
Separate providers from business logic and test with mocks.
Preserve canonical numeric units, explicit missing data and timestamps.
Do not introduce persistence, auth, payments, scraping, AI or additional
travel modes unless approved by a later milestone.

Never commit credentials, log precise locations, expose server keys or
store third-party content beyond documented permissions.
Do not run billable live API tests without founder approval and a budget.

Run relevant lint, typecheck, unit, integration and build commands.
Report commands actually run, results, changed files, unresolved risks
and PRD IDs satisfied. Update documentation for behavior changes.
Do not invent completed work, test results or provider capabilities.
```

### 20.2 First prompt to Codex

```text
Read docs/PRD.md. We are starting M1 (technical feasibility) only.

First inspect the repository. Summarize the requirements FR-03, FR-05,
FR-06, Section 6 and Section 10. Create a short plan for tickets T01–T04,
with files, interfaces, tests and unresolved decisions.

Implement a minimal Bun/TypeScript proof of concept after the plan is
approved. Use a typed routing provider abstraction, a mock provider and
a Google Routes adapter. Compute outbound and return traffic-aware
driving estimates for an explicit future representative date and
Asia/Kolkata departures. Use the exact analytics fixture in Section 6.3
and add tests for partial routes, unknown cost and zero attendance.

Show a terminal comparison for 2–3 example properties. Default to the
mock provider. Add opt-in configuration for live Google calls without
running them automatically. Document setup, API billing unit counts,
credentials, coverage and licensing constraints. Never generate fake
live results.

Do not create the frontend, database, authentication, subscriptions,
browser extension or unrelated features. Ask before running real API
requests. Run tests with mocks and report results and remaining risks.
```

### 20.3 Template for subsequent tasks
```text
Implement ticket [ID] from docs/PRD.md.

Scope:
- Relevant requirement IDs:
- Expected deliverable:
- Acceptance criteria:
- Explicit exclusions:

Read existing code and decisions. Propose a short plan; if any conflict
affects cost, privacy, public APIs or scope, request clarification.
Implement the smallest complete solution, add tests, run checks, and
report changed files, verified acceptance criteria and limitations.
```

### 20.4 Development sequence
Use one branch/PR per coherent milestone or ticket. Prefer mocked integrations until live credentials and budget are explicitly available. Review each PR's actual behavior, especially route parsing, timezone conversion, data disclosure, costs and security. Let documented decisions evolve with founder approval, not silent agent changes.

## 21. Open questions for founder approval

| Question | Default for first build | When to revisit |
|---|---|---|
| Is Kochi the right first pilot? | Yes; validate in interviews | Before external pilot |
| Is driving the first mode acceptable? | Yes for technical spike; conditional MVP launch | After user interviews and M1 |
| Which property fields are essential? | Location, label, rent; optional cost/notes/link | After manual prototype tests |
| Should shared reports require accounts? | No public sharing in MVP | V1 |
| What monthly infrastructure/API budget is acceptable? | Founder must approve actual amount before live tests | Before keys or external pilot |
| Product name and branding? | Working title only | Before public launch |
| What evidence justifies paid development? | Discovery and pilot metrics in Section 14 | After M6 |
| How will actual walking conditions be measured? | Not claimed or measured in MVP | Future independent validation project |

## 22. Glossary

- **Route matrix:** multiple origin/destination combinations with returned route metrics, not detailed route geometry.
- **Representative date:** explicit future date selected to model both departures; not an observed historical average.
- **Traffic-aware estimate:** provider-computed duration using applicable traffic inputs; not guaranteed actual travel time.
- **Modeled monthly cost:** rent + known maintenance + modeled office-travel expense, excluding other living costs.
- **Baseline:** selected comparison reference, not a recommended property.
- **Isochrone:** area theoretically reachable in a specified modeled travel time; future feature.
- **Observed data:** separately collected actual journey measurements under an approved methodology and permissions, not provider predictions.

---

**End of MVP baseline.** Update document version, change rationale and affected requirements whenever the founder approves a scope change.
