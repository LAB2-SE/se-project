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
| ---  | ---  | --- |
| ---  | ---  | --- |
| ---  | ---  | --- |
| ---  | ---  | --- |
| ---  | ---  | --- |
| ---  | ---  | --- |
| ---  | ---  | --- |
| ---  | ---  | --- |

**Top 3 risks and reduction measures**
1. ---
2. ---
3. ---

### Risk Review of Student Task and Deadline Management System
| Risk (from AI)                                      | Agree / Disagree / Unsure | Our reason                                               |
|-----------------------------------------------------|---------------------------|----------------------------------------------------------|
| Reminders are late, duplicated or never sent        | Agree                     | Reminders are the core value                             |
| Personal data leak                                  | Agree                     | Accounts and task data are personal.                     |
| Scope creep                                         | Agree                     | Each is a big feature on its own.                        |
| Time zone and date bugs cause wrong due dates       | Agree                     | Deadline times at midnight or across daylight settings are easy to get wrong.  |
| Third-party API limits, changes or approval delays  | Agree                     | Only matters if we add calendar sync.                    |
| Low adoption                                        | Agree                     | Real risk.                                               |
| Team members have uneven skills in the chosen stack | Agree                     | Background jobs and notifications are new to most of us. |
| Schedule slips because of exams and other subjects  | Agree                     | Finals and other deadlines will compete with sprint work.|

**Top 3 risks and reduction measures**
1. Reminders late, duplicated or never sent - Keep reminder logic simple and tested
2. Personal data leak (RA 10173) - Collect only name, email and tasks, hash passwords and use fake data in testing.
3. Scope creep (calendar sync, LMS, group sharing) - MVP is tasks, due dates, reminders and a dashboard. 

## Definition of Done
- [ ] The completed work satisfies all requirements and conditions stated in its GitHub issue.
- [ ] At least one other team member has checked the work and approved it before it is marked as Done.
- [ ] All relevant tests have been completed successfully, and no known errors remain in the implemented feature.
- [ ] The code does not contain exposed passwords, API tokens, or unnecessary personal data.
- [ ] The README or other relevant documentation has been updated whenever a change affects the project's features, setup, or usage.
- [ ] Any AI assistance used during the task has been properly documented in `AI_LOG.md`.
