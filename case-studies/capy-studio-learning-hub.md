# Capy Studio Learning Hub: A Local-First Learning Workflow MVP

> **Status:** Functional browser MVP; ongoing validation  
> **Built:** December 2026  
> **Scope:** Personal learning-system project using no private student data in this case study

## The problem

A learner can have access to assignments, classes, tutors, and digital resources yet still struggle to begin the right task at the right time. The issue is not necessarily effort or ability. Often, the next action is unclear, work feels too large, progress is invisible, and easier distractions compete for attention.

**Problem statement:** Learners and their support teams need a clearer way to choose, begin, and follow through on meaningful learning tasks because schedules, resources, assignments, and progress can be spread across multiple places. This matters because unclear next steps can create delay, growing unfinished work, stress, and reduced confidence.

## Systems view

The project treats the challenge as a system rather than blaming a learner.

> Unclear next task → delay → more unfinished work → more stress → even less clarity and motivation.

Capy Studio aims to introduce a balancing loop:

> Clear next step → focused time → visible progress → more confidence → easier task starts.

## Who it serves

| User | Goal | Relevant experience in the MVP |
|---|---|---|
| Learner | Know what to do and make progress | Home view, subjects, weekly plan, focus room, progress and reflection tools |
| Parent or support person | Support without constant directing | Dashboard, planning tools, reports, calendar, tutor updates, backups |
| Tutor | See context and support next steps | Today/work/session views, questions, and learning summaries |

## What I built

Capy Studio Learning Hub is a working, local-first browser app. It is intentionally designed as a calm learning hub—not a replacement for teachers, tutors, learning platforms, or professional educational support.

### Learner experience

- A prioritized “start here” task instead of an overwhelming list
- Subjects and direct links to learning resources
- Weekly, monthly, and yearly calendar views
- Assignment statuses such as To Do, Doing, Need Help, Waiting for Tutor, Submitted, and Approved
- A focus room with 10/3, 25/5, and 45/10 focus-and-break presets
- Focus logs, optional music links, movement breaks, and reflections
- Progress, rewards, and a learning journey view

### Parent and tutor experience

- A parent dashboard, planning workspace, calendar, reports, and portfolio view
- Tutor-focused views for today’s work, learner questions, and session notes
- Weekly and monthly summary tools
- Flexible learning areas, including core subjects and interest-based learning such as creative writing, coding, video editing, public speaking, life skills, and financial literacy

## Implementation

| Area | Implementation choice | Why it matters |
|---|---|---|
| Delivery | A static HTML, CSS, and JavaScript app | Runs directly in a browser with no install or server required |
| Data | Browser-local storage, separated by learner profile | Keeps planning data on the device rather than sending it to a central service |
| Recovery | Downloadable or copyable backup plus restore workflow | Helps a family move devices or recover from browser-data loss |
| Access boundaries | Optional learner and grown-up PIN flows | Creates simple household boundaries; it is not represented as strong security |
| Interface | Responsive layout, light/dark/system themes, keyboard-focus styling | Supports everyday use across screen sizes and modes; formal accessibility testing remains future work |
| AI support | Optional “Ask Capy” study helper when opened in Claude | Offers explanations, hints, quizzes, and planning support without completing graded work |

## Privacy and AI boundaries

The core app is local-first: it has no server, accounts, ads, or tracking in this prototype. Clearing browser data can erase saved work, which is why backups are prominent.

“Ask Capy” is an optional exception. When enabled and used inside Claude, a learner’s question, relevant assignment context, and any chosen screenshot can be sent to Claude to generate an answer. The design states this clearly, allows adult control over whether it is enabled, and positions the tool as help—not a substitute for the learner’s own work. Families should use first names only and avoid storing passwords, official records, medical information, or financial details.

## Design decisions and tradeoffs

| Decision | Benefit | Tradeoff |
|---|---|---|
| Local-first data | Reduces data-sharing surface and removes account setup | Data stays on one device unless the family saves a backup |
| Single-file prototype | Makes the app easy to open and iterate | It will need modularization as the product grows |
| Three role views | Gives learner, parent, and tutor relevant context | Adds design and testing complexity |
| Optional AI helper | Provides tailored explanations and planning support | Requires informed adult controls and careful data sharing |

## Validation plan

The MVP exists; effectiveness still needs evidence. The first pilot will track:

| Measure | What it tests |
|---|---|
| Planned study-session starts | Whether the first task is easier to begin |
| Tasks completed or meaningfully moved forward | Whether visible planning supports progress |
| Learner rating of clarity before a session | Whether decision friction falls |
| Parent and tutor feedback | Whether shared context is useful without becoming controlling or overwhelming |
| Backup completion | Whether local-only data risks are understandable and manageable |

## What this project demonstrates

- Human-centered problem framing
- Systems thinking and feedback loops
- Translation of requirements into a working browser MVP
- Role-based workflow design for learners, parents, and tutors
- Responsible, transparent AI boundaries
- Practical privacy tradeoffs and backup planning
- Honest separation of implemented features from outcomes that still require testing

## Next build steps

1. Run a small, consent-based pilot using non-sensitive data.
2. Record usability observations and refine the daily “start here” experience.
3. Add automated tests and modularize the single-file prototype.
4. Conduct accessibility testing with real keyboard and screen-reader use.
5. Revisit storage, authentication, and consent design before any cloud or multi-family release.

---

*This case study describes a personal product MVP. It does not publish private learner information or claim validated educational outcomes before testing.*
