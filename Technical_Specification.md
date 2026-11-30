# Technical Specification

Calorie and Macro Meal Finder · Eric Braverman, Brayden Molinyawe, Christopher Farah

## 1. Version and change log

| Version | Date | Change | Author |
| --- | --- | --- | --- |
| 0.1 | 2026-11-30 | Traces Requirements Document v0.1. Records Oct 27 review and later location clarification. | Christopher Farah (draft coordination; team review pending) |
| 0.2 | 2026-11-30 | Assigned TC-001 through TC-043 in the Week 10 test plan; updated all matrix test references. | Christopher Farah (draft coordination) |

Requirements baseline: [Requirements Document v0.1, 2026-11-30](Requirements_Document.md). Status describes design maturity; deployment and test results require separate evidence.

## 2. Architecture summary

The Web Frontend (C1) owns the search form, observable result states and server session. It forwards a validated request to the Food Search API (C2). C2 reads predefined meals or grocery items from PostgreSQL (C5), filters at or below the calorie limit, and orders by calories descending then ID ascending. The frontend renders components from the same result snapshot. A change to the calorie target does not persist a new default until the user asks the User Profile API (C3) to save it. Keycloak (E1) owns identity.

A maintainer invokes the Nutrition Data Importer (C4) to validate restaurant menu data or selected USDA records (E2). C4 previews changes and commits the confirmed batch and affected meal totals together. Searches normally use the stored nutrition catalog. The proposed nearby lookup adds a separate eligibility check against physical food outlets.

D0 specifies a Debian VM, Docker Compose and Cloudflare Tunnel (E3); the Cadence starter contains Kubernetes deployment material. For the Kubernetes implementation Chris intends to place C5 outside the cluster following advisor feedback. This changes the database deployment boundary. Confirm the host, credentials, transport protection and recovery process before rollout. No migration or provider selection is claimed here.

[Original D0 block diagram](Design_Diagrams/D0_Block_Diagram.png) · [D0 data flow](Design_Diagrams/D0_Data_Flow.png) · [D1 catalog and contracts](Design_Diagrams/D1_Detailed_Design.pdf) · [D2 integration and recovery](Design_Diagrams/D2_Detailed_Design.pdf).

<!-- page -->

## 3. Interfaces and data formats

### Application endpoints

Browser calls same-origin C1; C1 attaches its server-held bearer token when forwarding to the backend. Responses use JSON except the bodyless 204. State-changing browser requests require session, origin check and CSRF token.

| Boundary and method | Input | Success | Failure |
| --- | --- | --- | --- |
| I5 GET /api/v1/search | type MEAL/GROCERY; targetCalories integer 100–5000; optional restaurantIds, limit 1–20. | 200 {results: SearchResult[], closestOption: SearchResult or null} | 400 invalid; 401 auth; 503 dependency |
| I6 GET /api/v1/profile/target | Current subject; no body. | 200 {userId: UUID, defaultTargetCalories: integer or null} | 401, 409 pending, 503 |
| I6 PUT /api/v1/profile/target | JSON defaultTargetCalories 100–5000. | 200 updated profile as above. | 400, 401, 409, 503 |
| I6 DELETE /api/v1/profile | Current subject; CSRF and deletion confirmation. | 204 after local and identity cleanup. | 401, 502 identity, 503 local |
| I7 POST /api/v1/imports | CSV multipart: restaurantId, source, file ≤5 MiB; or JSON USDA query and optional fdcIds. Maintainer only. | 200 candidates/no changes; 201 staged preview with batch ID, counts and expiry. | 400/403/404/413/415/422; 429/502/503 upstream |
| I7 GET /api/v1/imports/{id} | Creator subject, maintainer role, batch UUID. | 200 stored preview/status. | 401/403; 404 absent or invisible |
| I7 POST /api/v1/imports/{id}/confirm | Creator subject and batch UUID; no body. | 200 applied summary; repeat returns stored result. | 401/403/404; 409 stale; 410 expired |

SearchResult includes UUID id, name, type, nullable restaurant, integer totalCalories, servingSize, component items (name, calories, servingSize, positive decimal quantity), and integer roundingAdjustmentCalories. Error bodies carry code, message, fieldErrors, invalidRows and requestId. Preview results include added, removed, changed, mealsRecalculated, status, expiresAt and baseCatalogVersion. See D1 §5 for exact fields, examples, and error codes.

D2 adds C1 login/callback/logout routes for redirects and session lifecycle. Private liveness and readiness HTTP endpoints report process and database/schema availability. Keep them off the public application routes.

<!-- page -->

### Infrastructure and service boundaries

| Boundary | Protocol, input and output | Failure behavior |
| --- | --- | --- |
| I1–I3 • public ingress | Browser sends HTTPS page or login request; tunnel routes application and Keycloak hosts/path to private HTTP services. Returns HTML, redirects, JSON and assets. | Tunnel unavailable: edge error; unreachable service: 502; invalid login: provider prompts again. |
| I4 • login/session | OIDC authorization code + PKCE, state and nonce. C1 exchanges form data for ID/access/refresh tokens; browser receives secure opaque session cookie. | Clear session and require sign-in on failed refresh. Restart expires in-memory sessions. |
| I8 • verification | Spring modules retrieve Keycloak public signing keys as JSON over HTTP; validate signature, issuer, audience, expiry and role. Access tokens last five minutes. | 401 invalid token; 403 insufficient role; fail closed when required identity state cannot be verified. |
| I9 • identity administration | C3 supplies service-account bearer token and subject UUID to Keycloak Admin REST user lookup/deletion. Successful deletion returns 204; absent identity completes remote step. | 502 if identity deletion fails or outcome is unknown; retain pending job for recovery. |
| I10 • search read | C2 sends parameterized SQL through JDBC to PostgreSQL. Return active meal/item IDs, servings, totals and components in a read-only repeatable-read snapshot. | Query timeout or DB failure: 503, no partial results. |
| I11 • profile write | C3 reads/writes profile by verified subject UUID; stores optional integer target and durable pending-deletion state. Separate DB role; row lock coordinates changes. | 409 pending deletion; 503 database unavailable. |
| I12 • catalog write | C4 stages normalized rows, locks batch and catalog version, writes item changes, recomputed totals and batch status in one SQL transaction. | 409 stale batch; on uncertain commit reload status before retry. |
| I13 • grocery import | C4 calls USDA HTTPS search/details with API key, query/selected FDC IDs. JSON food nutrient values require source units and serving basis. | Bound retries on 429/5xx; reject ambiguous portions; report invalid rows before confirmation. |
| New • nearby outlets | Proposed C2 adapter receives a search area, returns candidate outlet IDs/positions and mapped restaurant IDs. Intersect matching outlets with catalog results before ranking and limiting. API/schema/provider TBD. | Empty set: no local meals. Outage or unknown mapping cannot establish proximity. Exact outage response and fallback UI pending. |

D1 models Restaurant, FoodItem, Meal, MealItem, ImportBatch, ImportRow and CatalogState. MealItem joins meals to food servings with positive quantity; item source keys are unique within source scope. Round total calories once after summing quantity × item kcal. See D1 §2 for cardinalities, keys and indexes. D2 §2 defines the profile and deletion-job lifecycle.

<!-- page -->

## 4. Technology stack

| Layer | Design choice | Rationale / IDs |
| --- | --- | --- |
| Client | Next.js, TypeScript, semantic HTML | Accessible details and server-held session for REQ-03, NFR-02/03. Reconcile Vite starter before implementation. |
| Application | Java / Spring Boot, C2–C4 modules | Shared validation, authorization and transactional writes for REQ-01/07, NFR-04. |
| Persistence | PostgreSQL, JDBC, indexed relational tables | Serving composition, stable ranking and atomic updates for REQ-01/03/07. External to cluster under revised deployment direction. |
| Identity | Keycloak OIDC with PKCE; Spring Security | Centralized identity, subject-scoped profile and deletion for REQ-05/08, CON-02. |
| Data | Published restaurant CSV and USDA FoodData Central | Source-backed servings and free data for REQ-06/07, CON-01/04. |
| Location | Provider undecided; OpenStreetMap candidate | REQ-09 needs nearby food outlets plus a reliable restaurant mapping. Check hosting/API terms, coverage and cost against CON-01. |
| Hosting | D0 Compose/VM and Cloudflare Tunnel; Kubernetes starter under review | Cost boundary CON-01 and private backend for NFR-02. Verify current deployment choice and private DB reachability. |

## 5. Known constraints

| ID | Constraint | What it forces or rules out |
| --- | --- | --- |
| CON-01 | Economic | TC-040 |
| CON-02 | Security and privacy | TC-041 |
| CON-03 | Social interpretation | TC-042 |
| CON-04 | Data completeness | TC-043 |

<!-- page -->

## 6. Traceability matrix

Mappings transcribe D2 §4 and D1 interfaces. REQ-09 adds the reported location change. Case identifiers refer to the [Week 10 test plan](Test_Plan.md). Owners must verify the mappings before submission.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
| --- | --- | --- | --- | --- |
| REQ-01 | return at most 20 active meals at or below a whole-number limit of 100–5,000 kcal, ordered by descending kcal then ascending ID. | C2 A1; C5 I10 snapshot | Designed | TC-001, TC-002, TC-003 |
| REQ-02 | reject an invalid calorie limit before querying food records. | C1 form; C2 I5 validator | Designed | TC-004, TC-005, TC-006 |
| REQ-03 | show each matched meal’s items, quantities, calories and serving sizes, including any rounding adjustment. | D1 MealItem; C1 details | Designed | TC-007, TC-008, TC-009 |
| REQ-04 | return zero matches | C2 closestOption; C1 EMPTY | Designed | TC-010, TC-011, TC-012 |
| REQ-05 | prefill a returning account’s explicitly saved calorie target after the next login. | C3 I6/I11 UserProfile | Designed | TC-013, TC-014, TC-015 |
| REQ-06 | return a grocery item with calories per stated serving | C4 USDA adapter; C2 GROCERY | Designed | TC-016, TC-017, TC-018 |
| REQ-07 | preview additions, removals and changes before confirmation and recalculate every affected meal total on commit. | C4 A2; C5 ImportBatch/I12 | Designed | TC-019, TC-020, TC-021 |
| REQ-08 | complete account deletion only after identity and saved profile removal, and deny subsequent use of that account. | C3 deletion job; E1 I9 | Designed | TC-022, TC-023, TC-024 |
| REQ-09 | include a meal in an area-scoped search only if its restaurant has a matched food location inside the selected search area. | C1 area input; C2 I5 location filter; location boundary proposed | Planned | TC-025, TC-026, TC-027 |
| NFR-01 | render the seeded 700-kcal search results within 2 seconds of submission. | D0 timing budget; D1 A1 | Designed | TC-028, TC-029, TC-030 |
| NFR-02 | deny every unauthenticated search with 401 and every authenticated non-maintainer import with 403. | D2 JWT/role gate; I5/I7 | Designed | TC-031, TC-032, TC-033 |
| NFR-03 | expose all four result fields (name, type, kcal, serving size) to a screen reader and allow keyboard access to every search control. | D2 C1 accessible result list | Designed | TC-034, TC-035, TC-036 |
| NFR-04 | commit zero live catalog changes | D1 A2 validation and transaction | Designed | TC-037, TC-038, TC-039 |
| CON-01 | Economic | D0 hosting; C4 source adapters | Designed | TC-040 |
| CON-02 | Security and privacy | D2 UserProfile; E1 identity | Designed | TC-041 |
| CON-03 | Social interpretation | D1 SearchResult; D2 C1 details | Designed | TC-042 |
| CON-04 | Data completeness | D1 USDA normalization; deferred US-06/07 | Designed | TC-043 |

<!-- page -->

## 7. Advisor review record

Tuesday, October 27, 2026. Source: Christopher Farah’s account of the meeting, clarified November 30. This record attributes the design suggestions to the meeting; it does not establish that the advisor reviewed the November 30 drafts or approved their full matrix.

| Topic | Advisor feedback reported by Chris | Recorded change / remaining decision |
| --- | --- | --- |
| Database placement | Move the database outside the Kubernetes cluster. | Chris agreed. Sections 2–4 place the application database outside the cluster for the Kubernetes implementation. Confirm network boundary, host and restore ownership. |
| Product scope | Make location part of the meal recommendation use case. | REQ-09 and the location boundary now require nearby eligibility for area-scoped meal searches. Chris later clarified that only nearby matches should appear. Choose provider, area definition and outlet matching with the team. |

### Items to bring back

Show the advisor the 700-kcal fixture with one nearby restaurant and one out-of-area restaurant. Confirm whether the geographic boundary and the no-local-match result meet the intended goal. Walk through the external database boundary and who restores it after failure. Record any resulting revisions against the document versions and stable IDs.
