# se-project



## Team Rules
| Question | Answer |
| :--- | :--- |
| **Where do we talk?** | Messenger group chat for quick daily updates and coordination; GitHub Issues and Project Board comments for task details and technical decisions. |
| **When do we meet?** | Async Daily Scrum update in the group chat every weekday by 9:00 PM, plus live sprint planning/review meetings during BSCS 3213L lab hours (or via Discord/Google Meet if needed). |
| **How fast do we reply?** | Within 12 hours on school days (maximum 24 hours), and within 24 hours on weekends. |
| **How do we decide?** | Open team discussion followed by a majority vote. If there is a tie on backlog priorities or scope, the Product Owner makes the final call. |
| **What if someone can't finish a task?** | Notify the Scrum Master and post a blocker update on the GitHub issue at least 2 days before the deadline so the team can re-scope or pair up. |
| **What if someone stops contributing?** | The Scrum Master and team reach out directly first to check in and set a clear catch-up deadline; if non-contribution continues, we document it and report to the instructor. |

## Team Reflection

1. **Which Agile value from the Manifesto will be hardest for your team, and why?**
   
   **Individuals and interactions over processes and tools** will be hardest for our team because we have heavy coursework schedules and asynchronous availability, making it tempting to rely on quick status updates in chat or GitHub issues rather than having real conversations when priorities or blockers shift. Keeping communication clear and responsive without letting tooling replace direct check-ins will take deliberate effort.

2. **Which risk did the AI get wrong or exaggerate, and how did you know?**

   **AI exaggerates enterprise-scale failure modes** such as multi-team deployment outages or complex compliance frameworks, while underestimating practical student-project bottlenecks like uneven weekly availability, scope creep, and basic personal data handling under RA 10173 (Data Privacy Act). We can tell by comparing those generic risks against our actual one-semester scope, team size, and what user data our app realistically collects.

3. **What will your Scrum Master do if a task is stuck in In Progress for too long?**

   **If a task stays stuck in In Progress for too long**, our Scrum Master will check in with the assignee during our daily check-in or sooner to identify blockers, help break the task into smaller steps, or coordinate reassigning/re-scoping the work with the team so sprint momentum isn't lost.

## Planning Reflection

**1. Which estimate is your team least sure about, and why?**

   Our team is least sure about the 5-point estimates for the items where our first votes were spread from 3 to 8—especially **#6 View income, expense, and balance summary**, **#7 Filter transactions by date**, and **#9 Set a monthly category budget**. Those items depend on period-boundary rules (such as monthly resets and start/end dates) and how summaries recalculate after edits or deletions, which could be simpler or trickier once we implement them. We will know for sure once we finish the underlying transaction workflow and test edge cases.

**2. Which risk in your register worries you most, and what will its owner do this sprint?**

   **Incorrect Financial Calculations** worries us the most because our app's core value depends on accurate balances and savings totals, and even a small rounding or update bug would mislead users and reduce their trust. This sprint, risk owner **John Benedict Andaya** (`@johnbenedictandaya`) and developer **Isagani Rubio** will define clear math rules in the acceptance criteria and manually verify totals against expected results whenever transactions are added, edited, or deleted.

**3. If Sprint 1 falls behind, what will your team cut or change first?**

   If Sprint 1 falls behind, we will protect our core MVP—manual expense tracking, category budgets, financial goals, and savings progress—and defer optional features like advanced analytics or extra UI polish to a later sprint. Scrum Master **Perez Lyncoln** (`@PerezLyncoln`) will also flag blockers early during our daily check-ins and split or re-scope oversized tasks so the team can still complete a working increment by December 30.

   
## SPRINT 1 Roles:
- **Product Owner:** [Jam Marquez] (@jammarquez-dev)
- **Scrum Master:** [Lyncoln Perez] (@PerezLyncoln) 
- **Developers:** [John Benedict Andaya] (@johnbenedictandaya) 
- **Developers:** [Isagani C. Rubio Jr.] (@RubioIsagani)

## Definition of Done
- [ ] Meets the acceptance criteria in the issue
- [ ] Reviewed by at least one other team member
- [ ] All tests pass
- [ ] No passwords, tokens or personal data in the code
- [ ] README or docs updated if anything changed
- [ ] AI use recorded in AI_LOG.md
