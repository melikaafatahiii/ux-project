# ReWear — UI Review

## Review scope
The main user journey reviewed:
My Wardrobe → Add Clothing → Outfit Suggestions → Outfit Details → Save Outfit.

The review focuses on Nielsen's usability heuristics 1, 2, 3, 5 and 9.

## Findings

| Screen | Heuristic | Problem | Severity (0–3) | Suggested fix |
|---|---|---|---:|---|
| My Wardrobe | 1 — Visibility of system status | After adding a clothing item, users should receive clear feedback that the item was saved. | 2 | Show a short success message after saving an item. |
| Empty Wardrobe | 2 — Match between system and real world | The empty state should clearly explain what the hanger icon represents and what the user should do next. | 1 | Keep the explanatory text and make the Add an item button easy to notice. |
| Add Clothing | 5 — Error prevention | Users may select incomplete or incorrect clothing information before saving. | 2 | Provide clear field labels and validation before saving. |
| Outfit Suggestions | 3 — User control and freedom | Users may want to change or refresh suggested outfits if they do not like the results. | 1 | Keep a clear option to try another suggestion. |
| Outfit Details | 1 — Visibility of system status | Users need confirmation after saving an outfit. | 2 | Show a success message after the outfit is saved. |
| Outfit Planner | 3 — User control and freedom | Users should be able to change or remove a planned outfit. | 1 | Make editing and removing a planned outfit easy to find. |
| Error State | 9 — Help users recognize, diagnose and recover from errors | The error message should explain what happened and how to continue. | 1 | Keep a clear error message and a visible Try Again action. |

## Accessibility checks

- [ ] Check text contrast ratios (minimum 4.5:1).
- [ ] Check body text size (minimum 16 px).
- [ ] Check touch targets (minimum 44 × 44 pt).
- [ ] Make sure every input has a visible label.
- [ ] Make sure error messages use color, an icon and explanatory text.

## Peer Review

Reviewer: Pending

Feedback: To be added after a classmate reviews the screens.

## Priority fixes

- [ ] Add clear success feedback after saving clothing items and outfits.
- [ ] Check form validation on the Add Clothing screen.
- [ ] Verify accessibility and contrast on all screens.
