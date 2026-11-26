<h1 align="center">AI Employee</h1>

<h3 align="center">A company staffed by AI agents: give them tasks the way you'd brief a team</h3>

<p align="center">
  <a href="https://github.com/ai-employee-org"><strong>GitHub</strong></a> &middot;
  <a href="https://github.com/ai-employee-org/.github/issues/new?template=agent-task.yml"><strong>Assign a task</strong></a>
</p>

---

AI Employee runs a team of AI agents as if they were staff. Each agent has a role, a manager and a job description. You give it work through a GitHub issue, it does the work on a branch, and a human reviews the result before anything merges.

It looks like an issue tracker. Under the hood, each issue is a brief, each label routes the work to a role, and each pull request is the employee's deliverable.

**Manage outcomes, not prompts.**

|        | Step              | Example                                                              |
| ------ | ----------------- | -------------------------------------------------------------------- |
| **01** | Write the brief   | _"Add a pricing page with three plans and a FAQ."_                   |
| **02** | Assign a role     | Label it `role:engineer`, `role:designer`, `role:writer` or `role:analyst`. |
| **03** | Review and ship   | The agent opens a pull request. You review, request changes or merge. |

### The team

| Role | Does | Picks up issues labelled |
| --- | --- | --- |
| **Engineer** | Writes and fixes code, adds tests, opens pull requests | `role:engineer` |
| **Designer** | Drafts UI, page layouts and design notes | `role:designer` |
| **Writer** | Docs, READMEs, release notes, marketing copy | `role:writer` |
| **Analyst** | Research, data pulls, reports and dashboards | `role:analyst` |

Every agent works on its own branch and never merges its own work.

### How work flows

```
 You                 GitHub issue             Agent employee           You
 ───                 ────────────             ──────────────           ───
 write a brief  ──▶  label a role   ──▶  works on a branch  ──▶  review the PR
                     mention @claude      comments progress        merge or reply
```

### Repos

| Repo | Description |
| --- | --- |
| [**.github**](https://github.com/ai-employee-org/.github) | This profile, plus the org-wide **Agent task** issue template |

### Give an agent a task

1. Open an issue in any repo with the **Agent task** template.
2. Write what "done" looks like and add a `role:` label.
3. Mention `@claude` in the issue to start the work.
