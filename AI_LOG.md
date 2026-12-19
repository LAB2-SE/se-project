# AI Usage Log

## Week 2 Lab

- **Tool:** ChatGPT, Gemini
- **What we asked:** For ChatGPT, it was to help us describe two student-focused application ideas: a personal finance tracker for students and young adults, and an academic task manager for BSCS students. The prompts explained the problems, intended users, main features, and why each application would be useful. For Gemini, it summarized the *BSCS 3213L Week 2 Lab Activity* (`Week02_Lab_Activity.pdf`, due Thursday, December 17, 2026) covering team working agreements, GitHub organization/repository (`se-project`) and Scrum board setup, backlog/Sprint 0 issues, process selection (`PROCESS.md`), Definition of Done, AI-assisted risk identification and RA 10173 (Data Privacy Act) review, and team reflection/submission deliverables.

    Prompt for Idea #1: Personal Expense Tracker

        Here is a student software project idea:
   
        Problem
            Most students and young people find it difficult to manage their finances due to the struggle of tracking their expenses and savings which leads them in making bad decisions while planning for their financial future. The existing budget tracking apps in the market usually concentrate more on the tracking of transactions rather than helping users develop better spending behavior.

        Users
            University students managing limited allowances.
            Young adults who are starting to manage their own finances.
            Individuals who want to monitor their expenses and build better saving habits.
    
        Main features:
            Income and Expense Tracking – Allow users to record their income and expenses, including the amount, category, date, and description.
            Financial Goals – Allow users to create savings goals for specific purposes, such as buying a laptop, purchasing a phone, or saving for emergencies.
            Savings Tracker – Monitor progress toward financial goals by recording savings contributions and displaying progress bars.
            Monthly Budget Management – Allow users to set monthly spending limits for different expense categories.
            Expense Analytics – Display charts and summaries showing spending habits, income, expenses, and remaining balance.
    
        Why it matters
            Without a simple financial management tool, students and young adults may develop poor spending habits, struggle to save money, and lose track of where their allowance or income goes. This application aims to make budgeting and saving easier, more organized, and more motivating.

        List the 8 biggest risks for a team of 4-5 students building this in one semester. Include technical, people, schedule and legal/privacy risks.

    Prompt for Idea #2: Student Task and Deadline Management System

        Here is a student software project idea:

        Problem
            College students juggle tasks, projects and exams across multiple subjects. Without one place to track them, they miss deadlines.

        Users
            BSCS students at our school who manage several projects at once.

        Main features
            Add, edit and delete academic tasks
            Set due dates and priority levels
            Dashboard of upcoming and overdue tasks
       
        Why it matters
            Students keep relying on memory and scattered notes, which leads to late or missed submissions and lower grades.

        List the 8 biggest risks for a team of 4-5 students building this in one semester. Include technical, people, schedule and legal/privacy risks.

- **What it gave us:** A list of risks for the projects, including possible schedule, technical, privacy, product, and team-related problems, together with their likelihood, impact, and suggested ways to reduce them. It also helped organize the ideas into clear sections and make the purpose, target users, and key features easier to understand.
- **What was wrong or missing:** The suggested risks and solutions were general and still needed to be checked against our actual project plans and team situation.
- **How we checked it:** Cross-checked every requirement against the Lab 2 instructions and grading rubric, verified each risk against our actual team capacity and RA 10173 data collection scope, and confirmed all required files (`TEAM.md`, `README.md`, `PROCESS.md`, `AI_LOG.md`) and GitHub issues/board columns exist.
- **What we changed:** Tailored the working agreement, `PROCESS.md` risk table (including team-identified risks, top 3 mitigations, and sprint dates), Definition of Done checklist, and team reflection to match our team's actual workflow and individual commits.

## Week 3 Lab

- **Tool:** ChatGPT, Claude
- **What we asked:** We gave the AI the titles, descriptions and "Done when" checks of 10 Personal Expense Tracker backlog items (#1 to #9 and #12), including our reference item (#1 Add an income transaction = 2 points). We left out our own estimates and the suggested starting estimates from the backlog file. We asked it to estimate the other items using 1, 2, 3, 5, 8, 13 or 21 story points and to give one reason for each.

    Prompt used for the AI estimate comparison:

        These are backlog items for a student project:

        #1 Add an income transaction
        A user can record an income transaction with an amount, date, category, and description so that the money they receive is included in their financial records.
        Done when:
        - A user can submit an income amount, date, category, and description.
        - The saved income transaction appears in the transaction list.
        - Invalid or missing required values are rejected with a clear message.

        #2 Add an expense transaction
        A user can record an expense transaction with an amount, date, category, and description so that their spending is included in their financial records.
        Done when:
        - A user can submit an expense amount, date, category, and description.
        - The saved expense transaction appears in the transaction list.
        - Invalid or missing required values are rejected with a clear message.

        #3 View transaction history
        A user can view their recorded income and expenses so that they can review their financial activity.
        Done when:
        - The transaction list displays the amount, type, category, date, and description.
        - The list displays an appropriate empty state when there are no transactions.
        - Income and expenses can be visually distinguished.

        #4 Edit a transaction
        A user can edit an existing transaction so that incorrect or outdated financial information can be corrected.
        Done when:
        - A user can open an existing transaction for editing.
        - The form displays the transaction's current values.
        - Saving valid changes updates the transaction and relevant totals.

        #5 Delete a transaction
        A user can delete an existing transaction so that duplicate or incorrect records can be removed.
        Done when:
        - A user can select a transaction to delete.
        - The application asks for confirmation before deletion.
        - The transaction disappears after confirmed deletion and relevant totals are updated.

        #6 View income, expense, and balance summary
        A user can view total income, total expenses, and remaining balance so that they can understand their current financial position.
        Done when:
        - The summary displays total income and total expenses.
        - Remaining balance is calculated as income minus expenses for the same selected period.
        - The displayed values update when transactions are added, edited, or deleted.

        #7 Filter transactions by date
        A user can filter transactions by a selected date range so that they can review financial activity for a particular period.
        Done when:
        - A user can select a start date and end date.
        - Only transactions within the selected range are displayed.
        - The summary uses the same selected date range.

        #8 View expense breakdown by category
        A user can view how expenses are distributed across categories so that they can identify where most of their money goes.
        Done when:
        - Expense totals are grouped by category.
        - The displayed category totals match the underlying sample transactions.
        - Categories with no expenses are handled clearly.

        #9 Set a monthly category budget
        A user can set a monthly spending limit for an expense category so that they can plan how much to spend.
        Done when:
        - A user can select a category and enter a monthly limit.
        - The budget amount is saved and displayed.
        - Invalid or negative budget amounts are rejected.

        #12 Record a savings contribution
        A user can record an amount contributed toward a savings goal so that their progress can be monitored.
        Done when:
        - A user can select a savings goal and enter a contribution amount.
        - The contribution is added to the goal's saved amount.
        - Invalid or non-positive contributions are rejected.

        Item "#1 Add an income transaction" is worth 2 story points.
        Estimate every other item in story points using
        1, 2, 3, 5, 8, 13 or 21, and give one reason for each.

- **What it gave us:** A story-point estimate and a short reason for each item. It matched our final estimate on 6 of the 9 non-reference items (#2, #3, #4, #6, #7, #8). It went lower on the other three: #5 Delete a transaction (AI 2, team 3), #9 Set a monthly category budget (AI 3, team 5) and #12 Record a savings contribution (AI 3, team 5).
- **What was wrong or missing:** In all three gaps the AI treated the item as a basic create or delete action and underweighted the extra rules our team worked out. For #9 it assumed saving a single numeric limit, so it missed the monthly period resets and duplicate-category validation we raised in planning poker. For #12 it treated the contribution as a standalone entry, so it missed the goal-linking validation and the updating of cumulative progress. For #5 it assumed a simple delete query, so it underweighted the confirmation prompt and the immediate recalculation of totals. We judged the team to be closer on all three, because these rules came out of our discussion of how the features must behave.
- **How we checked it:** We put the AI estimates next to our final planning-poker estimates in the AI comparison table in `ESTIMATES.md`. We picked the three biggest gaps (#9, #12, #5), checked each against our acceptance criteria and validation rules, and wrote down who was closer and why.
- **What we changed:** No estimates were changed. The team agreed that its estimates already reflect our acceptance criteria, so the Project Board and `SPRINT1.md` did not need updating. We recorded the three gaps and this decision in `ESTIMATES.md`.