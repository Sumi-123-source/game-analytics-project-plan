# Project Plan: Real-Time Analytics for a Fighting Game

A project management plan for adding a real-time decision support system to a fighting game. The system would show players how they are performing and suggest strategies as they play.

The work shown here is my own. It was submitted as part of a team assignment for the MSc Business Analytics at Dublin Business School (2025). The project is hypothetical, and all budget and performance figures are simulated.

## At a glance

| | |
|---|---|
| **Budget** | $1.2 million, including a $140,000 buffer |
| **Timeline** | 12 months, July 2025 to June 2026 |
| **Team** | 15 people across development, data science, design and testing |
| **Approach** | Hybrid: Scrum sprints with a Gantt chart and critical path |
| **Success targets** | 95% user satisfaction in beta testing, response time under 100 ms, no critical bugs |

## Scope (MoSCoW)

| Priority | Features |
|---|---|
| **Must have** | Real-time dashboard, response time under 100 ms, scalable cloud backend, GDPR and CCPA compliance |
| **Should have** | Strategy recommendations, cross-platform support, player guides |
| **Could have** | Opponent prediction, dashboard themes, social media sharing |
| **Won't have** | New game engine, support for old consoles, real-time multiplayer analytics |

Scope changes go through a change control process that checks the effect on cost, time, quality and risk before a decision is made.

## Schedule

```mermaid
gantt
    title Project schedule
    dateFormat YYYY-MM-DD
    axisFormat %b %y
    section Plan
    Project charter            :2025-07-01, 2025-08-01
    Requirements analysis      :2025-08-01, 2025-09-01
    System design              :2025-09-01, 2025-10-01
    section Build
    Analytics backend          :2025-10-01, 2026-01-01
    Game integration           :2025-10-01, 2026-01-01
    Recommendation engine      :2025-11-01, 2026-02-01
    section Test
    Unit testing               :2026-01-01, 2026-02-01
    Integration testing        :2026-02-01, 2026-03-01
    Beta testing               :2026-03-01, 2026-05-01
    section Release
    Final deployment           :2026-05-01, 2026-07-01
    Project closure            :2026-06-01, 2026-07-01
```

## Earned value analysis

A simulated 12-month run shows how cost and schedule would be tracked.

| Measure | Result at month 12 | Meaning |
|---|---|---|
| Planned value | $1,060,000 | Work that should be complete |
| Earned value | $1,033,000 | Work actually complete |
| Actual cost | $1,069,000 | Money spent |
| Cost variance | -$36,000 | Slightly over budget |
| Schedule variance | -$27,000 | Slightly behind schedule |
| Cost performance index | 0.97 | $0.97 of work for every $1 spent |
| Schedule performance index | 0.97 | 97% of planned work complete |

![Line chart of simulated cost and schedule variance by month](evm-variance.png)

The cost gap peaked at $40,000 in February, and the schedule gap at $32,000 in March and April. Both then narrowed slightly. The monthly figures are in [`earned-value.csv`](earned-value.csv).

## Main risks

| Risk | Likelihood | Impact | Response |
|---|---|---|---|
| Key developer unavailable during a sprint | Medium | High | Cross-train team members |
| Delays in stakeholder feedback | High | Medium | Schedule reviews early and send reminders |
| Problems integrating with the game engine | Medium | High | Build an early prototype |
| Budget overrun from scope creep | Medium | High | Use change control and weekly cost reviews |
| Data privacy failure | Low | High | Regular GDPR and CCPA audits and legal review |

**Escalation rules:** a delay of more than two weeks triggers a change request, and an overspend of more than $60,000 is escalated.

## What I would do differently

- Use one tool for sprints and the overall schedule, to avoid entering updates twice
- Fast-track small, low-risk changes
- Keep the risk register in Jira so it is updated as work happens

## Skills used

Project planning, scope management, MoSCoW, Agile and Scrum, scheduling, earned value management, risk management, Jira, Microsoft Project

## Author

Sumi Mandal
