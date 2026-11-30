# Test and Validation Plan Draft

Calorie and Macro Meal Finder · November 30, 2026 · v0.1

Eric Braverman · Brayden Molinyawe · Christopher Farah

## 1. Scope

This plan traces [Requirements v0.1](Requirements_Document.md) and the [technical specification](Technical_Specification.md). D1/D2 and the Week 9 nearby-search change define expected behavior. No implementation results have been recorded.

| Component | Coverage this cycle |
| --- | --- |
| C1 Web Frontend | REQ-01–05, REQ-09; NFR-01/03. Compare rendered results with catalog truth, inspect accessible states and saved defaults. |
| C2 Food Search API | REQ-01/02/04/06/09; NFR-01/02. Check bounds, ordering, partitions and local outlet eligibility. |
| C3 User Profile API and E1 identity | REQ-05/08; NFR-02, CON-02. Exercise account isolation, authentication, deletion and recovery. |
| C4 Nutrition Data Importer and C5 Database | REQ-03/06/07; NFR-04, CON-01/03/04. Test conversion, composition, preview and atomic writes. |

The Won’t list covers US-06–08 macro ranking, macro targets and saved food preferences; guest search is deferred. Week 9 assigns no Could items. Area tests use deterministic outlet mappings until provider, radius and location permissions are agreed. Live stock, nutritional health outcomes, third-party identity internals and the accuracy of an entire map or USDA dataset are outside scope. Verify our integrations at their boundaries.

## 2. Verification and validation strategy

Eric verifies the API and importer against fixed records. Christopher verifies database and identity outcomes after successful and interrupted operations. Brayden compares the visible page, keyboard focus and spoken results with the requirements. Capture the result and the input that produced it. Reset the fixture before each case so one import or deletion cannot affect a later test.

For validation, ask a prospective customer to find lunch under 700 kcal, a screen-reader participant to compare portions, and the advisor or local user to explain the nearby result. Record what they selected and why, with consent. Compare their interpretation to the three acceptance cases. An unexpected interpretation can justify a design change even when the API output matches its specification. These sessions are planned.

| Layer | Draft cases | Focus |
| --- | --- | --- |
| Unit | 12 | Ranking, bounds, serving calculations and rejection rules. |
| Integration | 17 | API contracts, permissions, DB consistency and recovery. |
| System | 11 | Browser, timing, accessible controls and environment checks. |
| Acceptance | 3 | User interpretation of portions, types and local eligibility. |

The plan emphasizes integration because failures at the catalog and identity boundaries can change user data. Unit cases can be parameterized during implementation.

<!-- page -->

## 3. Measurable success criteria

| Week 9 ID | Metric | Pass threshold | Measurement |
| --- | --- | --- | --- |
| REQ-01/02 | Count, order and domain | At most 20 active matches; whole-number target 100–5000 inclusive. Invalid input triggers zero catalog reads. | Compare ordered IDs and query spy. |
| REQ-03/04 | Nutrition and fallback accuracy | Displayed sum plus rounding adjustment equals meal kcal exactly. Zero above-target entries in matched results. | Compare fixture quantities, labels and returned IDs. |
| REQ-05/08 | Persistence and deletion | Saved 700 reappears for U only; successful deletion leaves zero identity/profile records and blocks old credentials. | Check two sessions, DB, identity provider and replay. |
| REQ-06/07 | Unit conversion and update integrity | 200 kcal/100 g × 150 g = 300 kcal; two meals using one updated serving each gain 50 kcal. | Compare source values and before/after totals. |
| REQ-09 | Local accuracy | Exactly one eligible restaurant in the three-outlet fixture; zero outside/unmapped results. | Compare IDs with seeded outlet set. |
| NFR-01 | Submit-to-render latency | ≤2,000 ms on each defined 700-kcal seeded trial. | Measure monotonic browser time from submit event to painted result list; save trace. |
| NFR-02 | Access control | 100% of defined unauthorized calls return 401; all non-maintainer imports return 403. | Inspect status, payload and batch count. |
| NFR-03 | Accessible search | 4/4 fields announced; 100% of search controls keyboard operable. | Screen-reader transcript and keyboard checklist. |
| NFR-04 | Partial writes | Zero changed live records after invalid batch or injected rollback. | Diff sorted catalog rows, meal totals and version. |

The two-second target applies to the three-meal demo fixture. D1 capacity figures (10,000 meals, 50,000 food items, 50 concurrent users) are sizing assumptions; record exploratory load measurements separately. No sensor, hardware-accuracy or ML trials apply.

<!-- page -->

## 4. Test cases

Use the environment and reset instructions in §5. Each case begins with fresh fixtures and valid credentials unless a step removes them.

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-001 | REQ-01 · Upper cutoff | 1. Load F. 2. Search 700. | Exactly A680, B450 in that order. | Not Run |
| TC-002 | REQ-01 · Equal totals and limit | 1. Seed 21 active meals at 500 with ascending IDs 1–21. 2. Search 500, default limit. | Exactly IDs 1–20 in ascending order. | Not Run |
| TC-003 | REQ-01 · Inactive row | 1. Mark A inactive in F. 2. Search 700. | Only B450 is eligible. | Not Run |
| TC-004 | REQ-02 · Lower boundary | 1. Submit targets 99 then 100 to the validator. 2. Inspect result and catalog calls. | 99 rejected before catalog access; 100 accepted. | Not Run |
| TC-005 | REQ-02 · Upper boundary | 1. Submit 5000 then 5001. 2. Inspect validator result and catalog calls. | 5000 accepted; 5001 rejected with zero catalog reads. | Not Run |
| TC-006 | REQ-02 · Malformed target | 1. Authenticate as U. 2. GET search with targetCalories=abc and type=MEAL; count catalog queries. | HTTP 400 VALIDATION_ERROR; zero food queries. | Not Run |
| TC-007 | REQ-03 · Meal breakdown | 1. Search 700 in F. 2. Open A. | Three lines: 390, 290, 0 kcal; each quantity 1, its seed serving label, total 680. | Not Run |
| TC-008 | REQ-03 · Multiple servings | 1. Pass one 100-kcal serving at quantity 2 to the total function. 2. Inspect total and line quantity. | 200 kcal; quantity 2. | Not Run |
| TC-009 | REQ-03 · Rounding boundary | 1. Give two distinct 1-kcal items quantity 0.5 each. 2. Calculate meal and displayed contributions using D1 rounding. | Meal 1 kcal; rounded lines 1+1; explicit adjustment −1 reconciles total. | Not Run |
| TC-010 | REQ-04 · No match | 1. Load F. 2. Search 300. | Zero matches; B450 identified separately as above budget. | Not Run |
| TC-011 | REQ-04 · Empty scope | 1. Select an existing restaurant with no items. 2. Search 700. | Empty results; closestOption null. | Not Run |
| TC-012 | REQ-04 · Exact match | 1. Load F. 2. Search 450. | B450 is a match; closestOption null. | Not Run |

<!-- page -->

### Test cases continued

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-013 | REQ-05 · Saved target | 1. As U save 700. 2. Sign out and sign back in. | Input prefills 700. | Not Run |
| TC-014 | REQ-05 · Unsaved edit | 1. Save 700. 2. Search 600 without saving; open a fresh session. | Saved target remains 700. | Not Run |
| TC-015 | REQ-05 · Profile isolation | 1. Save 700 as U. 2. Read target as new account V. | V receives its own profile and a null target. | Not Run |
| TC-016 | REQ-06 · Normalize serving | 1. Stage USDA fixture with 200 kcal/100 g and a 150 g serving. 2. Confirm; search groceries at 300. | One matching fixture item at 300 kcal per 150 g. | Not Run |
| TC-017 | REQ-06 · Missing mass | 1. Remove serving mass from the same per-100-g fixture. 2. Validate it. | Row rejected; no inferred kcal per serving. | Not Run |
| TC-018 | REQ-06 · Wrong filter | 1. Submit type=GROCERY and one restaurant ID. 2. Inspect response. | HTTP 400; no mixed meal/grocery result. | Not Run |
| TC-019 | REQ-07 · Preview before save | 1. Stage a full restaurant snapshot adding one, removing one and updating two items. 2. Read live catalog before confirm. | Preview reports 1/1/2; live records unchanged. | Not Run |
| TC-020 | REQ-07 · Recalculate totals | 1. Seed one 500-kcal item at quantity 1 in each of two meals. 2. Confirm update to 550. | Both totals rise by exactly 50. | Not Run |
| TC-021 | REQ-07 · Stale preview | 1. Stage two edits at one catalog version. 2. Confirm first, then second. | Second returns 409; only first edit visible. | Not Run |
| TC-022 | REQ-08 · Complete delete | 1. Create U with saved target. 2. Confirm DELETE profile with valid session. 3. Query test DB and identity admin. | 204; zero profile and identity records for U. | Not Run |
| TC-023 | REQ-08 · Identity unavailable | 1. Make identity deletion return a test error. 2. Delete U; inspect profile/job. 3. Restore dependency and run recovery. | No early 204; target retained while pending; both records absent after recovery. | Not Run |
| TC-024 | REQ-08 · Old session | 1. Save a valid U token in memory. 2. Delete U successfully. 3. Immediately replay search with that token. | 401; deleted profile is not recreated. | Not Run |

<!-- page -->

### Test cases continued

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-025 | REQ-09 · Area eligibility | 1. Stub outlet resolver to put A inside, B outside and C unmatched. 2. Search area with target 1000. | Only A qualifies. | Not Run |
| TC-026 | REQ-09 · No local outlet | 1. Return an empty set of outlet IDs. 2. Run the same local search. | Zero local matches; no outside alternative. | Not Run |
| TC-027 | REQ-09 · Stakeholder walkthrough | 1. Show pilot user the area fixture and map. 2. Ask them to search locally and identify which result is eligible and why. | User identifies A and its matching local outlet; record explanation and mismatches. | Not Run |
| TC-028 | NFR-01 · First search | 1. Log in with fresh browser profile and F loaded. 2. Time first search at 700 from submit to visible results. | Correct pair rendered within 2000 ms. | Not Run |
| TC-029 | NFR-01 · Repeat search | 1. Search 700 once. 2. Repeat ten times, timing each submit to results. | Correct pair and ≤2000 ms for each recorded trial. | Not Run |
| TC-030 | NFR-01 · After empty state | 1. Search 300. 2. Change to 700 and time submission to replacement list. | Empty state clears; correct pair visible within 2000 ms. | Not Run |
| TC-031 | NFR-02 · No credentials | 1. Remove session and credentials. 2. Call protected backend search at 700. | 401; no result records returned. | Not Run |
| TC-032 | NFR-02 · Wrong role | 1. Authenticate as U. 2. POST valid restaurant import directly to backend. | 403; zero staged or applied batches. | Not Run |
| TC-033 | NFR-02 · Expired token | 1. Supply an expired test token. 2. Call protected search. 3. Repeat with current maintainer token and valid import preview. | Search returns 401; authorized changed-data preview returns 201. | Not Run |
| TC-034 | NFR-03 · Spoken details | 1. Pilot participant enables screen reader. 2. Search 700 and read A aloud. | All four fields identifiable: name, meal type, kcal, serving. | Not Run |
| TC-035 | NFR-03 · Keyboard flow | 1. Disconnect mouse. 2. Tab through target, type, restaurant filter, submit and result details. | Every search control reachable and operable; zero keyboard traps. | Not Run |
| TC-036 | NFR-03 · Empty announcement | 1. Run search 300 with screen reader. 2. Listen to status and inspect accessible labels. | Empty state announced; fallback identified separately, no unlabeled search controls. | Not Run |

<!-- page -->

### Test cases continued

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-037 | NFR-04 · Two invalid rows | 1. Copy live catalog snapshot. 2. Preview CSV with missing serving on line 7 and negative kcal on line 12. 3. Compare snapshot. | 422 names both lines; zero live changes. | Not Run |
| TC-038 | NFR-04 · Duplicate source key | 1. Duplicate an itemId in one restaurant CSV. 2. Validate and inspect write calls. | Batch rejected; zero live writes. | Not Run |
| TC-039 | NFR-04 · Commit rollback | 1. Snapshot foods, meals and catalog version. 2. Inject a test DB error after first write during confirm. 3. Read snapshot again. | No partially applied rows, changed meal totals or version increment. | Not Run |
| TC-040 | CON-01 · Demo cost | 1. Review service configuration. 2. Run seed-based search with paid credentials absent. | Demo search succeeds; zero mandatory paid API calls. | Not Run |
| TC-041 | CON-02 · Profile minimization | 1. Save U target and inspect app profile schema. 2. Inspect browser storage and ordinary request logs after login/search. | Profile contains subject and optional target; no credentials in profile or bearer tokens in browser storage/logs. | Not Run |
| TC-042 | CON-03 · Result meaning | 1. Show customer a meal and grocery result. 2. Ask them to identify each type and serving. | Both correctly identified; zero automatic health claims on either card. | Not Run |
| TC-043 | CON-04 · Unknown nutrition | 1. Normalize record with no energy value. 2. Normalize valid measured 0 kcal record. | Missing value rejected; measured zero accepted with serving/source. Macro-specific cases deferred. | Not Run |

<!-- page -->

## 5. Test environment

Reference configuration for planning: Debian 12 x86-64 VM, 2 vCPU, 4 GiB RAM; Java 21, Spring Boot 3.5.8, PostgreSQL 18 and Keycloak 26.5.6. Pin exact patches, image digests, schema revision and Git SHA in the run manifest. External staging PostgreSQL follows the October advisor decision. Proposed browser reference: Chromium 142 on a Windows 11 laptop with NVDA 2025.1 and a physical keyboard. Confirm installed builds and record any substitutions before execution.

| Environment | Use and conditions |
| --- | --- |
| Development | Isolated test DB, mock USDA/places/identity failure adapters, fixed clock for expiry; spy counts only food queries. Use synthetic accounts. |
| Staging | Release build on recorded VM and separate private DB. Real test realm and frontend session flow. One browser user for latency, warm services, cold browser for TC-028. Fixed network profile: 50 ms RTT, 10 Mbps each way, zero injected loss; save tracing configuration. |
| Pilot | Same staged build with synthetic catalog, accessible laptop, consenting participants and advisor. Use synthetic locations; record observations without collecting real location history. |

Fixture F: active meals A=680, B=450, C=900. Give A three servings at quantity one: sandwich 390 kcal (one sandwich), salad 290 (one bowl), soda 0 (one cup). Use distinct restaurants for area tests. Use valid stable UUIDs ending 0001/0002/0003; tie fixtures use sequential UUID suffixes. U and V are distinct ordinary users; M is the maintainer. Start each case with U, V, M active and unsaved targets; authenticate the actor specified, default U for search, M for imports. “Search n” means GET /api/v1/search?type=MEAL&targetCalories=n or submit the equivalent browser form. Import preview/confirm and profile routes follow Technical Specification §3. Use temporary, isolated data only.

For CSV tests, start from the full restaurant snapshot with valid itemId, name, calories, servingSize and sourceUrl. Header is line 1. For line-error tests generate at least 11 unique data rows before editing lines 7 and 12. Snapshot live FoodItem, Meal, MealItem and CatalogState records before writes. Provide the runner with fixture loader, credentials and failure controls before execution; unavailable prerequisites are Blocked.

## 6. Pass and fail criteria

Pass a case only if every observed value matches its Expected Result and linked §3 threshold. A wrong output, unexpected write, missed time bound or unauthorized access is Fail. Record environment/fixture unavailability as Blocked; an unattempted case is Not Run. Neither counts as Pass. Attach request IDs, traces or user observations without tokens or personal data.

<!-- page -->

## 7. Milestones and test schedule

Dates are the proposed dates in the [Week 8 plan](Planning/Assignment_8_Plan.md). No checkpoint below certifies execution. Component ownership follows D0; confirm the coordinating QA lead at the next team check-in.

| Milestone | Test activity | Proposed owner | Evidence |
| --- | --- | --- | --- |
| M1 Nov 23 / M2 Dec 9, 2026 | Prepare repeatable fixtures and validator checks; review testability with component owners. | Eric + Christopher | Fixture manifest and reviewed cases |
| M3 Jan 22, 2027 | Run core ranking, role and data-integrity unit/integration checks before UI integration. | Eric + Christopher | Ordered IDs, HTTP status log, catalog diffs |
| M4 Feb 5 | Run first full calorie search, timing and empty-state checks before demo. | Brayden + Eric | Browser trace and fixture result |
| M5 Feb 19 / M6 Mar 5 | Exercise import conflicts, interrupted deletion, isolated profiles and user-facing errors. | Eric + Christopher + Brayden | Batch/job state, retry outcome and UI record |
| M7 Mar 19 / M8 Apr 2 | Check grocery units, source terms and backup recovery. Re-run deletion and profile checks after isolated restore and deletion replay. | Eric / Christopher | Source fixture, restore log and account replay |
| M9 Apr 16 | Run full regression and participant acceptance before release review. Include advisor area walkthrough after matching contract is defined. | Whole team | Per-case results, participant notes, defect list |
| M10 Apr 30 | Repeat prior failures on release candidate; review remaining deferrals with advisor. | QA lead + team | Signed run summary and release decision |

## 8. Definition of done

Proposed gates for owner review. Feature checklist:

- [ ] Owner confirms requirement, metric, fixture, success case and failure case.
- [ ] Assigned checks pass in the named environment; evidence records build and data version.
- [ ] Another member reviews the implementation and reproduces a case from the written steps.
- [ ] Documentation and traceability reflect changed behavior; reopened defects have owners.

Project checklist:

- [ ] Every in-scope case passes on the candidate build, including pilot checks. Any failed or blocked case leaves the full plan incomplete.
- [ ] No unresolved defect permits unauthorized access, corrupts catalog data or invalidates a required result.
- [ ] QA lead reconciles results to Week 9 IDs and archives evidence, scope changes and known limitations.
- [ ] Each component owner records approval; advisor/stakeholder reviews acceptance findings. Sign-off remains pending.

Draft provenance: AI assisted consolidation and formatting from D1/D2, the Week 8 plan and Week 9 requirements. Owners must independently check the proposed metrics, procedures and completion gates against their own design before submitting.
