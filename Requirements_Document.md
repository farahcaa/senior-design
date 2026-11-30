# Requirements Document

Calorie and Macro Meal Finder · Eric Braverman, Brayden Molinyawe, Christopher Farah

## 1. Version and change log

| Version | Date | Change | Author |
| --- | --- | --- | --- |
| 0.1 | 2026-11-30 | Consolidated US-01–05 and D1/D2; added area-scoped search. | Christopher Farah (draft coordination; team review pending) |

## 2. Purpose and scope

A signed-in customer chooses food within a calorie budget. Search uses curated complete meals or individual grocery servings. The first demonstration centers on published fast-food menus. The new location requirement narrows restaurant meal results to nearby food locations. A place lookup identifies candidate outlets; the nutrition catalog supplies serving sizes and calories. No source currently establishes outlet-specific stock.

## 3. Stakeholders and user goals

| Stakeholder | Goal / source |
| --- | --- |
| Fast-food customer | Choose a complete meal under a calorie limit (US-01). |
| Grocery shopper | Compare calories per serving (US-02). |
| Nutrition maintainer | Preview changes and preserve correct meal totals (US-03). |
| Screen-reader user | Compare results independently (US-04). |
| Former account holder / privacy reviewer | Verify account and saved-target deletion (US-05). |
| Public data provider | Have source units and provenance preserved during import (UC-02). |

<!-- page -->

## 4. Glossary

| Term | Meaning |
| --- | --- |
| Calorie target / kcal | Maximum food energy per meal search, in kilocalories. |
| Food item / serving | One catalog food and its stated portion; calories refer to that portion. |
| Meal / component | A curated restaurant combo and an item used in it with a positive serving quantity. |
| Restaurant / outlet | Catalog restaurant identity versus a physical food location returned for an area. |
| Nearby / selected area | Geographic boundary used to determine outlet eligibility. Exact radius or boundary rule is open. |
| Search scope | Selected food type, optional restaurant filters and, for local meals, geographic eligibility. |
| Customer / maintainer | Signed-in reader of results / authorized operator who imports nutrition data. |
| Catalog / snapshot | Stored nutrition records / a consistent view used throughout one search. |
| Batch / preview | A staged set of proposed changes / its summary before confirmation. |
| FDC ID | USDA FoodData Central record identifier. |
| Subject / profile | Identity provider’s account ID / application record containing an optional default target. |
| Macro | Protein, carbohydrate or fat, measured in grams per stated serving. |
| MoSCoW | Must, Should, Could and Won’t distinguish delivery priorities for this release. |

Requirements retain their IDs across revisions. Mark a dropped ID withdrawn in the change log; never reuse or renumber it.

¹ The MoSCoW assignments are working groupings inferred from the documented first demo and backlog. Team owners must confirm them.

<!-- page -->

## 5. Functional requirements

| ID | Requirement | Priority¹ | Source | Verification |
| --- | --- | --- | --- | --- |
| REQ-01 | The system shall return at most 20 active meals at or below a whole-number limit of 100–5,000 kcal, ordered by descending kcal then ascending ID. | Must | US-01 | Search 700 against 450/680/900; expect 680 then 450. |
| REQ-02 | The system shall reject an invalid calorie limit before querying food records. | Must | US-01, AC-01.4 | Submit 99, 5001 and abc; expect validation errors and zero catalog queries. |
| REQ-03 | The system shall show each matched meal’s items, quantities, calories and serving sizes, including any rounding adjustment. | Must | US-01, AC-01.2 | Check the component sum against the displayed meal total. |
| REQ-04 | The system shall return zero matches when none qualify and label any above-budget alternative separately within the selected scope. | Should | US-01, AC-01.3 | At 300 expect zero matches and a separate 450 option; empty scope has no alternative. |
| REQ-05 | The system shall prefill a returning account’s explicitly saved calorie target after the next login. | Should | US-01, AC-01.5 | Save 700, sign out and back in; inspect target. |
| REQ-06 | The system shall return a grocery item with calories per stated serving when grocery search is selected. | Should | US-02 | Check a known per-100 g record with a known serving mass against the converted kcal. |
| REQ-07 | The system shall preview additions, removals and changes before confirmation and recalculate every affected meal total on commit. | Should | US-03 | Change one item from 500 to 550 in two single-serving meals; verify both rise by 50 only after confirmation. |
| REQ-08 | The system shall complete account deletion only after identity and saved profile removal, and deny subsequent use of that account. | Must | US-05 | Delete then retry with old credentials and old token; verify no profile remains. |
| REQ-09 | The system shall include a meal in an area-scoped search only if its restaurant has a matched food location inside the selected search area. | Should | US-01 extension; Oct 27 advisor discussion | Use three fixtures: inside, outside and unmatched. Only inside qualifies; zero nearby locations yields zero matches. |

<!-- page -->

## 6. Non-functional requirements

| ID | Requirement | Priority¹ | Source | Verification |
| --- | --- | --- | --- | --- |
| NFR-01 | The system shall render the seeded 700-kcal search results within 2 seconds of submission. | Must | US-01, AC-01.1 | Time submit-to-render for the three-meal fixture; record hardware and load. |
| NFR-02 | The system shall deny every unauthenticated search with 401 and every authenticated non-maintainer import with 403. | Must | US-01/03 | Exercise both negative cases and a permitted maintainer request. |
| NFR-03 | The system shall expose all four result fields (name, type, kcal, serving size) to a screen reader and allow keyboard access to every search control. | Should | US-04 | Run one search without a mouse and check all four announced fields. |
| NFR-04 | The system shall commit zero live catalog changes when any import row is invalid. | Must | US-03, AC-03.3 | Submit errors on lines 7 and 12; verify both reported and identical before/after catalog. |

## 7. MoSCoW summary

- **Must** — REQ-01, REQ-02, REQ-03, REQ-08, NFR-01, NFR-02, NFR-04.

- **Should** — REQ-04, REQ-05, REQ-06, REQ-07, REQ-09, NFR-03.

- **Could** — no additional baseline requirement assigned.
- **Won’t for this release** — protein ranking, precise macro targets and saved food preferences (US-06–08); guest search remains deferred under D2.

The meal fixture checks correctness and latency at demo size. D1’s 10,000 meals, 50,000 food items and 50 simultaneous users are sizing assumptions. Report larger-load measurements separately.

<!-- page -->

## 8. Inherited constraints

| ID | Area | Consequence |
| --- | --- | --- |
| CON-01 | Economic | Use publicly available nutrition data and affordable hosting. A paid API cannot be a prerequisite for the planned demo. |
| CON-02 | Security and privacy | Keep credentials in Keycloak and minimize profile data. Adding a location input requires a decision on collection and retention. |
| CON-03 | Social interpretation | Distinguish complete meals from grocery servings and label results as calorie matches. Avoid an unsupported health claim. |
| CON-04 | Data completeness | Use a known serving basis. An unavailable nutrient stays unknown; future macro ranking needs a missing-data rule. |

## 9. Assumptions and open questions

Dates below record when the issues were logged. Owners follow D0 responsibilities and are proposed for follow-up.

| Logged | Owner | Question / decision needed |
| --- | --- | --- |
| 2026-11-30 | Christopher | Confirm PostgreSQL host, private access and backup/restore owner outside the Kubernetes cluster. |
| 2026-11-30 | Eric | Choose the place-data provider, coverage, lookup limits and reliable outlet-to-catalog matching rule. OpenStreetMap is a candidate. |
| 2026-11-30 | Brayden | Define area input, radius, permission/retention notice and user-visible states for zero outlets or provider failure. |
| 2026-11-30 | Team | Confirm MoSCoW priorities, geography for first demo and Week 10 test IDs. |

Sources: [Week 4 stories](Requirements/User_Stories.md), [constraints essay](Ethics/Constraints_Essay.md), [Week 8 plan](Planning/Assignment_8_Plan.md).
