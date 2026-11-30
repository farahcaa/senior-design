# Advisor feedback on the project design
Calorie and Macro Meal Finder · Fall presentation  
Christopher Farah, Eric Braverman, and Brayden Molinyawe

## Meeting record
The team discussed the project design with its advisor on Tuesday, October 27, 2026. Christopher Farah supplied this account on November 30. The meeting duration, format, and full attendance list were not recorded here. The advisor did not review a slide deck, so there is no reviewed deck version or commit hash.

## Feedback log

| Presentation topic | Advisor's feedback (paraphrased) | Response and documented change | Follow-up owner and status |
| --- | --- | --- | --- |
| System design | Move PostgreSQL outside the Kubernetes cluster so the database can be maintained separately. | Accepted in the design. The technical specification places the application database outside the cluster for the Kubernetes deployment. | Christopher, database lead. Placement documented. Hosting, private connectivity, and restore responsibility remain open. |
| User story and Expo walkthrough | The calorie-only concept felt too simple. Incorporate location so the suggestions reflect food a user can find nearby. | Accepted in scope. REQ-09 limits area-scoped meal results to restaurants with a matched outlet inside the selected area. | Eric, search lead, and Brayden, frontend lead (proposed). Requirement documented. Provider, area definition, and user input remain open. |

## Summary of changes
The design now gives PostgreSQL a maintenance boundary separate from the application cluster. The local-search requirement adds a second eligibility check alongside calories. For example, a meal under 700 kcal qualifies for an area-scoped search only when its restaurant has a matching outlet in that area. These changes are documented in the requirements and technical specification; slide revisions have not been verified.

## Open items
- Confirm the database host, private connection, and backup owner. Proposed review date: December 9, 2026, at the planned fall review.
- Agree how users specify an area and how nearby outlets are matched to menu records. Proposed review date: December 9, 2026.
- Presentation review status: the presentation was delivered without advisor review of the deck. No deck-review date was scheduled.

Sources: Requirements Document v0.1, REQ-09; Technical Specification, section 7. AI assisted in drafting and formatting this meeting record from Christopher's account.
