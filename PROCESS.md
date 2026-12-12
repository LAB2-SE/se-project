# Our Process
## Choosing a process
| Question | Idea 1 | Idea 2 |
|-------------------------------------------------|--------|--------|
| Are requirements fixed and well understood? | No. Although the main purpose is clear, specific features such as savings goals, budget notifications, and expense analytics still need to be finalized based on user feedback. | No. The basic purpose is clear, but features such as calendar customization, deadline reminders, and task organization may change depending on students' needs. |
| Could a failure harm people or break the law? | Yes. Incorrect financial calculations could mislead users about their available money or savings. Exposing personal financial information could also create privacy risks. | No, generally. Most failures would cause inconvenience, such as missed reminders or lost task information, rather than directly harming users. However, personal information must still be protected. |
| Will requirements change as users try it? | Yes. Users may request additional budgeting options, different expense categories, or improvements to the savings tracker after testing the application. | Yes. Students may suggest improvements to task management, scheduling, notifications, and other features after using the application. |
| Can users give us feedback often? | Yes. Students and young adults who manage their own allowances or income can regularly test the application and provide feedback about its usefulness. | Yes. Students can frequently provide feedback about how they organize assignments, manage deadlines, and track their academic responsibilities. |
| Will it run as a live online service? | Yes. We plan to develop it as a web application that users can access through a browser to manage their finances. | Yes. We plan to develop it as a web application that students can access through a browser to organize their academic activities. |
## Our decision
**We will use:** Scrum with DevOps habits, with 2-week sprints.

**Why it fits our project:** We chose Scrum because our project may change as we gather feedback from students and other potential users. Using 2-week sprints allows us to divide development into smaller tasks, monitor our progress, and improve the application regularly. We will also follow DevOps habits by testing our code frequently, using GitHub for version control, and integrating updates carefully to reduce errors.
Because both systems may handle personal or business-sensitive information, the team will use test data during development, restrict access, and review changes, before demonstrating them.

## Sprint dates
- **Sprint 1:** December 17, 2026 – December 24, 2026
- **Sprint 2:** December 24, 2026 – December 31, 2026
- **Sprint 3:** January 7, 2026 – January 14, 2026
- **Sprint 4:** January 14, 2026 – January 21, 2026
- **Sprint 5:** January 21, 2026 – January 28, 2026

## Risk review

### Risk Review of Personal Expense Tracker
| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|----------------|---------------------------|------------|
| Scope creep: Tracking, goals, budgets, analytics, charts, and polished UX can exceed one semester. | Agree | Developing too many features could make it difficult to finish the application within one semester. |
| Incorrect financial calculations: Date boundaries, currency rounding, edits, or duplicate entries could produce misleading balances and progress. | Agree | The application depends on accurate totals and balances. Even a small calculation error when editing or deleting an expense could display an incorrect amount and reduce users' trust in the application. |
| Exposure of sensitive financial data: A database leak, weak authentication, or accidental sharing could reveal users’ spending details.| Agree | Financial records can reveal personal spending habits and income information. Poor access control or accidental exposure could allow other people to view information that should remain private. |
| Legal or privacy obligations are misunderstood: Collecting personal data may trigger applicable privacy requirements; financial guidance could be mistaken for professional advice.| Agree | The application may collect personal information and financial records. The team must understand what information is necessary, explain its purpose, and handle it responsibly instead of assuming that a school project has no privacy responsibilities. |
| The product doesn’t improve spending habits: Charts and progress bars may track activity without motivating users or fitting their routines.| Agree  | Users have different ways of managing money. If recording expenses takes too many steps or the available categories do not match their needs, they may find the application inconvenient and stop using it. |
| Uneven contributions or coordination failures: A 4–5 person team may have unclear ownership, incompatible implementations, or missed handoffs. | Agree | If members develop features independently without agreeing on how information should be stored and shared, the expense, budget, and savings functions may not work properly when combined. |
| Integration or deployment problems arrive late: The chosen stack, charting library, database, or hosting setup may prove difficult to connect or demo reliably. | Agree | The application may use separate components for the interface, database, and charts. If these are not tested together early, connecting them near the deadline could introduce errors that are difficult to fix. |
| Testing and polish are squeezed out near the deadline: Bugs in core flows—or a failed demo—may remain when the semester ends. | Agree | Calculation errors, missing transactions, and other problems could remain if testing is delayed. Since financial information must be accurate, testing should happen throughout development rather than only before submission. |

**Top 3 risks and reduction measures**
1. **Incorrect Financial Calculations:** Incorrect balances or savings totals could mislead users about how much money they have spent or saved.
    - **Mitigation:** Test adding, editing, and deleting transactions using different amounts and dates. Compare displayed totals against manually calculated expected results.
2. **Exposure of Sensitive Financial Information:** The application may contain personal income, spending records, and savings goals that should not be visible to unauthorized people.
    - **Mitigation:** Collect only necessary information, apply appropriate account and database access controls, and use sample data instead of real financial records during demonstrations.
3. **Scope Creep:** Too many features could consume development time and prevent the team from completing the essential functions.
    - **Mitigation:** Set a clear MVP consisting of manual expense tracking, category budgets, financial goals, and savings progress. Treat advanced analytics and other extra features as optional.

### Risk Review of Student Task and Deadline Management System
| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|----------------|---------------------------|------------|
| Scope creep: Adding calendars, reminders, subject management, progress tracking, and other features may exceed the team's available time. | Agree | Adding too many features could make the application difficult to finish within the semester.|
| Incorrect deadline or reminder handling: Tasks may display incorrect dates or reminders may not trigger when expected. | Agree  | Students depend on deadlines to organize their schoolwork. If dates are saved incorrectly or reminders appear at the wrong time, users could miss important assignments or become confused about their schedules. |
| Loss of academic records: Assignments, schedules, or task information may be accidentally deleted or lost. | Agree | Students may rely on the application to remember assignments and deadlines. If records disappear after an update or database error, they could lose information needed to manage their school responsibilities. |
| Exposure of personal information: Student names, email addresses, schedules, and academic activities may be exposed. | Agree | The planner may contain personal schedules, school-related activities, and account information. These records should not be accessible to unauthorized users or unnecessarily shared. |
| Poor user experience: Students may find the application confusing or difficult to navigate. | Agree | Students need to find upcoming tasks and deadlines quickly. If subjects and assignments are poorly organized, task statuses are unclear, or navigation requires too many steps, users may struggle to manage their workload efficiently.|
| Inconsistent team contributions: Members may have different coding approaches or fail to complete assigned tasks. | Agree | Different features may be developed separately, resulting in inconsistent designs or incompatible data structures. Regular coordination and integration can help prevent these problems. |
| Compatibility and synchronization issues: Calendar dates or task information may not display consistently across devices or browsers. | Agree | The interface may not display correctly on different screen sizes or browsers. Inconsistent date formats could also cause deadlines to appear differently, so the team should test the application in different environments. |
| Insufficient testing before submission: Bugs in task creation, editing, deletion, or deadline tracking may remain undiscovered. | Agree | Problems such as tasks not saving, incorrect deadlines, or statuses not updating could affect the planner's main purpose. Testing each feature during development will reduce the chance of these issues reaching the final version. |

**Top 3 risks and reduction measures**
1. **Incorrect Deadline and Reminder Handling:** Incorrect dates or reminders could cause students to misunderstand deadlines and potentially miss assignments.
    - **Mitigation:** Test deadline creation, editing, overdue tasks, and reminder behavior using different dates and times.
2. **Loss of Academic Records:** Missing tasks or subject information could prevent students from relying on the planner to organize their schoolwork.
    - **Mitigation:** Validate saving, editing, and deleting records, test database operations, and maintain backups during development.
3. **Scope Creep:** Adding too many features could delay the completion of the planner's essential functions.
    - **Mitigation:** Prioritize task management, deadline tracking, and subject organization. Add optional features only after the core functions are working.

## Risks the AI missed
### Idea #1: Personal Expense Tracker
| Missed risk | Why it matters | How to reduce it |
| Users may enter incorrect or incomplete financial information. | The application depends on user-entered transactions. Missing expenses or incorrect amounts can make the displayed balance misleading. | Add input validation, confirmation messages, and options to edit or delete transactions. |
### Idea #2: Personal Expense Tracker
| Missed risk | Why it matters | How to reduce it |
| Students may forget to update their tasks after completing or changing academic requirements. | Outdated task information can make the planner unreliable and cause confusion about pending assignments. | Provide simple task status controls, such as Pending, In Progress, and Completed, and allow users to update deadlines. |

## Definition of Done
- [ ] The completed work satisfies all requirements and conditions stated in its GitHub issue.
- [ ] At least one other team member has checked the work and approved it before it is marked as Done.
- [ ] All relevant tests have been completed successfully, and no known errors remain in the implemented feature.
- [ ] The code does not contain exposed passwords, API tokens, or unnecessary personal data.
- [ ] The README or other relevant documentation has been updated whenever a change affects the project's features, setup, or usage.
- [ ] Any AI assistance used during the task has been properly documented in `AI_LOG.md`.

## Privacy Considerations Under RA 10173 (Data Privacy Act of 2012)
Both project ideas may collect personal information and must be developed with privacy in mind. The team will follow data minimization, explain the purpose of data collection, apply appropriate access restrictions, and use sample information during development and demonstrations. The team should also review applicable requirements under RA 10173 before collecting or handling real users' personal information.

## Team Reflection
1. **Which Agile value from the Manifesto will be hardest for your team, and why?**
    - We believe responding to change over following a plan will be the hardest Agile value for our team. Since we are still learning and developing the project, we may discover new requirements or receive suggestions from users that require us to change our original plans. We will need to balance these changes with our sprint schedules to avoid delays and unnecessary additions to the project.
2. **Which risk did the AI get wrong or exaggerate, and how did you know?**
    - The AI may have exaggerated the risk of users mistaking the application for professional financial advice. Our planned application focuses on recording expenses, setting budgets, and monitoring savings goals rather than providing investment recommendations or professional financial guidance. However, we still recognize the importance of protecting users' personal and financial information.
3. **What will your Scrum Master do if a task is stuck in In Progress for too long?**
    - The Scrum Master will communicate with the assigned member to identify what is preventing the task from being completed. If the member needs assistance, the Scrum Master will help coordinate with other teammates, divide the task into smaller steps, or address any technical or scheduling problems. The task's progress will then be monitored and updated on the Scrum board.
