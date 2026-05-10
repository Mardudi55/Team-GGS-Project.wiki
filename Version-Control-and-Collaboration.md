## Version Control and Collaboration

The project is maintained in a central GitHub repository. A consistent Git-Flow is applied, based on two types of branches:

- **`main`**, the stable branch, containing only approved and tested code,
- **`feature`**, where each new functional element is developed on a separate branch.

Merging code into the `main` branch is done exclusively via **Pull Requests**. Each PR must be approved by at least one other team member before merging. This serves the purpose of mutual code review and quality assurance.

Each commit must have a descriptive message in _<TBD>_, concisely describing the introduced change (e.g., `Add block fetching service`, `Fix null pointer in transaction parser`).

The non-functional documentation of the project (architecture, technology stack, Git-Flow, methodology) is maintained in the repository's **GitHub Wiki**.


## Time Constraints and Team Organization

- The team consists of **5 members**.
- Face-to-face meetings, during which the closing and opening of a sprint takes place, are organized every Thursday at 12:00 PM.
- If necessary, additional meetings, communication, and questions will be handled online via GitHub, Discord, Messenger, and in person between university classes.
- **GitHub Projects** - a Kanban board for task management (backlog, in progress, done). Each task is represented as an Issue linked to the corresponding Pull Request.
- The project is executed in accordance with a simplified Scrum methodology, tailored to the academic nature of the endeavor.

Work is divided into sprints. Each sprint includes:

  1. **Sprint Planning** - the team collaboratively selects tasks from the backlog for a given sprint, estimates their complexity, and assigns responsibility to individual members.
  2. **Individual / Pair work** - execution of tasks on `feature` branches, regular commits, opening Pull Requests.
  3. **Code Review** - each PR is reviewed by at least one person other than the author before merging.
  4. **Sprint Review & Retrospective** - a short summary meeting: what was accomplished, what were the obstacles, what to improve in the next sprint.

### Definition of Done

A task is considered done when:
- the code is committed to a `feature` branch,
- the PR has been approved by at least one team member,
- the code has been merged into `main`,
- the task has been closed on the GitHub Projects board.