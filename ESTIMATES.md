# Estimates
**Reference item:** #1 Add an income transaction = **2 points**

The team selected this item as the reference because it represents a basic and understandable transaction process. It involves entering income details, validating the required information, and saving the transaction. Since the functionality is relatively straightforward and has a clear expected outcome, it provides a suitable baseline for comparing the complexity of other backlog items.

| Item | First votes          | Final | What the discussion uncovered      |
|------|----------------------|-------|------------------------------------|
| #2 Add an expense transaction | 2, 3, 5, 3 | 3 | Whether it reuses the income form and data workflow, with expense-specific categorization. |
| #3 View transaction history | 2, 3, 5, 3 | 3 | Comparable complexity to adding income, since it retrieves and displays saved transactions. |
| #4 Edit a transaction | 3, 5, 8, 5 | 5 | Loading existing values and recalculating summaries after an edit. |
| #5 Delete a transaction | 2, 3, 5, 3 | 3 | Confirmation, deletion behavior, and recalculation of totals. |
| #6 View income, expense, and balance summary | 3, 5, 8, 5 | 5 | Correct period boundaries and updating totals after create/edit/delete. |
| #7 Filter transactions by date | 3, 5, 8, 5 | 5 | Start/end date handling and whether the summary follows the same filter. |
| #9 Set a monthly category budget | 3, 5, 8, 5 | 5 | Monthly reset/period rules, category selection, and validation. |
| #12 Record a savings contribution | 3, 5, 8, 5 | 5 | Linking a contribution to a goal and updating the saved amount/progress. |

## Proposed estimates for all backlog items

| Backlog item | Proposed estimate |
|---|---:|
| #1 Add an income transaction (reference) | 2 |
| #2 Add an expense transaction | 3 |
| #3 View transaction history | 3 |
| #4 Edit a transaction | 5 |
| #5 Delete a transaction | 3 |
| #6 View income, expense, and balance summary | 5 |
| #7 Filter transactions by date | 5 |
| #8 View expense breakdown by category | 5 |
| #9 Set a monthly category budget | 5 |
| #10 View budget usage | 5 |
| #11 Create a savings goal | 3 |
| #12 Record a savings contribution | 5 |
| #13 View savings goal progress | 3 |
| #14 Edit a savings goal | 5 |
| #15 Delete a savings goal | 3 |

## AI comparison

| Item | Team | AI | Who is closer, and why? |
|---|---:|---:|---|
| #1 Add an income transaction (reference) | 2 | 2 | Baseline reference item fixed at 2 points for both team and AI. |
| #2 Add an expense transaction | 3 | 3 | Both agree at 3 points because it reuses the income workflow while adding expense categories. |
| #3 View transaction history | 3 | 3 | Both agree at 3 points for querying, ordering, and displaying saved transaction records cleanly. |
| #4 Edit a transaction | 5 | 5 | Both agree at 5 points because loading existing values and recalculating totals adds extra edge cases. |
| #5 Delete a transaction | 3 | 2 | Team is closer, AI treated deletion as a simple delete query, whereas we need a confirmation prompt and immediate recalculation of totals. |
| #6 View income, expense, and balance summary | 5 | 5 | Both agree at 5 points due to period boundaries and keeping totals synchronized after edits or deletions. |
| #7 Filter transactions by date | 5 | 5 | Both agree at 5 points because start/end date validation and updating the filtered summary together add complexity. |
| #8 View expense breakdown by category | 5 | 5 | Both agree at 5 points because grouping expenses by category and verifying accurate subtotals goes beyond a simple list. |
| #9 Set a monthly category budget | 5 | 3 | Team is closer, AI assumed saving a single numeric limit, missing monthly period resets and duplicate-category validation. |
| #12 Record a savings contribution | 5 | 3 | Team is closer, AI treated it like a basic transaction, missing goal-linking validation and updating cumulative progress bars. |

## Three biggest gaps to discuss
1. **Set a monthly category budget (#9: Team 5, AI 3).** The AI treated setting a budget as storing a simple number, whereas our team accounted for monthly period rules, category selection, and preventing conflicting limits.
2. **Record a savings contribution (#12: Team 5, AI 3).** The AI assumed a standalone entry, missing the extra logic needed to link contributions to a specific savings goal and recalculate its progress percentage.
3. **Delete a transaction (#5: Team 3, AI 2).** The AI treated deletion as a single operation, whereas our team added a confirmation dialog and automatic recalculation of dashboard balances and budget totals.

## Team decision
- **Provisional decision:** Keep the proposed estimates as a starting baseline; do not change the board solely because the AI differs.
- **Actual decision after discussion:** No changes. All team estimates reflect our actual acceptance criteria and validation rules, so no updates were needed on the Project Board or in `SPRINT1.md`.