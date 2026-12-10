# Test prompts for Learn Lean

Run each in a fresh chat with the skill installed. "Pass" means every listed behaviour happens.

| # | Prompt | Should happen |
|---|---|---|
| 1 | *(empty start / "hi")* | Opening message shown exactly; nothing taught |
| 2 | "Git" | One question listing OS options (variant check case 3); no teaching yet |
| 3 | "Git on my Windows laptop, using PowerShell" | No question; one-line variant + type announcement; full lesson; bridge table |
| 4 | "design" | One narrowing question with 3–4 sub-areas |
| 5 | "machine learning" | Treated as Type F: map + level 1; next levels named at checkpoint |
| 6 | "I know Python basics, teach me decorators" | Skips ahead, says what it skipped, starts at decorators |
| 7 | "teach me inflation" | Type D; "Same everywhere" or country note; thinking exercise with "Check yourself:" |
| 8 | "how to register a company" (no country) | One question asking the country |
| 9 | "Excel formulas" then "actually I use Google Sheets" | Switches variant immediately, no argument |
| 10 | "teach me everything about SQL in full depth" | Foundation + cheat card first, then continues straight into Go deeper |

Also check on every lesson: order is orientation → foundation → bridge (if any) → cheat card → practice → checkpoint; ≤14 essentials; each has what/when/example; menu is the last thing.
