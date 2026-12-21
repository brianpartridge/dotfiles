---
name: side-quest
description: File a side finding in the project's issue tracker with standard labels, a priority, and a standard body, then continue the task. Use it each time a session finds a problem or an improvement that the current task does not need, such as a bug that was there before, technical debt, a missing or flaky test, or an idea for a follow-up. Use it also when the user says "file that", "make a ticket for that", "track that for later", or types /side-quest. Use it before you write "remaining work", "follow-ups", or "other things I found" in a final summary, because those items go to the tracker and not to the user. Do not use it for a discovery that changes the design of the current work, because that discovery belongs to the task. It gets the priority from the impact (Data Loss, Security, Broken UX, UX Polish), the evidence (Field Issue, Reproduced, Unverified), and the age, and records the release that the defect shipped in. It files in the tracker that the project uses, such as Linear or GitHub Issues.
---

# Side Quest

File a side finding, then go back to the task.

The user has many sessions open at the same time. A finding that stays in a chat message is lost, or it pulls the user away from the task. A finding in the tracker waits there until the user runs `/side-quest-triage`.

The session rules are in the user's CLAUDE.md, section "Discoveries During a Task". This skill does the filing.

## What to file

Sort the discovery first, with the test in that CLAUDE.md section. This skill is for side findings only.

A design input is not filed. It changes what the current work must be, so it belongs to the task. If you file it for later, the current work ships on a wrong base, and someone does the work a second time.

Sometimes the two apply together. The design changes so that it does not depend on the defect, and the defect itself is filed here. Then say in the issue how the current work avoids the defect.

File a side finding if a person who knows the project would agree that it is worth the work some day.

Do not file these:
- A design input. Put it in the design or the change.
- A matter of taste, or a nit in code that the task does not touch.
- Something that a linter or a CI check already enforces.
- A problem that the current task causes. Fix it in the task.
- Tool friction. It goes in `~/Development/papercuts.md`.

One defect is one issue. If the same defect is in five places, file one issue and list the five places. Do not put two different defects in one issue.

## Procedure

### 1. Record the facts

Record three facts for the priority: Impact, Evidence, and Age. The Age comes from the release that the defect shipped in, so record that release first. Then record the effort. Use these words exactly. The labels and the triage skill use the same words.

**Impact.** What does the customer lose? If two values apply, use the first one in this list.

| Impact | Meaning |
|---|---|
| Data Loss | Customer data is lost or damaged. |
| Security | Data or access is open to someone who must not have it. |
| Broken UX | A feature fails. The customer cannot finish a task, or is stuck. |
| UX Polish | The feature works, but it looks or feels wrong. Examples: layout, text, a confusing step. |
| None | The customer sees nothing. Examples: technical debt, tests, documentation. |

**Evidence.** How sure are we that the issue is real? Use the strongest value that is true.

| Evidence | Meaning |
|---|---|
| Field Issue | Someone saw it in the wild. Examples: a crash report, TestFlight feedback, a production log, a customer report. |
| Reproduced | You can make it occur, and the issue gives the steps or a test that fails. |
| Unverified | It exists in concept. You found it by analysis, and nobody proved it. |

Reproduced needs the steps in the issue. A code path that you traced, without steps, is Unverified.

**Shipped in.** Which release had the defect first? It tells which customers have the defect, and it gives the Age.

| Shipped in | Meaning |
|---|---|
| A release name, for example `v1.4.0` | The first release that contains the defect. |
| `Production` | The project deploys without release names, and production has the defect. |
| `Pre-Release` | No release contains the defect. Customers do not have it. Use this value also for a project that has no releases. |
| `Unknown` | You did not find the commit, or you did not find the release. |

First, find the commit that brought the defect in, with `git log -S` or `git blame`. Use two minutes at most. If you cannot find the commit, write `Unknown`.

Then find the release. If the CLAUDE.md of the project tells how to find the release, do that. If not, use one of these two methods.

*A project with release tags.* First, look at the newest tags to learn the pattern of the release tags. Examples of patterns are `v*` and `app-*`.

```bash
git fetch --tags --quiet
```

```bash
git tag --sort=-creatordate | head
```

Then list the release tags that contain the commit. The oldest release is first.

```bash
git tag --contains <commit> --list '<pattern>' --sort=version:refname
```

- The first tag of a production release is the answer. Ignore the tag of a release candidate or a beta.
- An empty list from a command that succeeds means `Pre-Release`.
- If the command fails, write `Unknown`. An error is not an empty list.

*A project that deploys without release tags.* Find the commit of the newest production deploy. Then test if that deploy contains the defect.

```bash
git merge-base --is-ancestor <commit> <deployed commit>; echo $?
```

- `0` means `Production`.
- `1` means `Pre-Release`.
- A different value is an error. Write `Unknown`.

The CLAUDE.md or the deploy documents of the project tell how production gets a deploy. If a GitHub workflow does the deploy, these commands find the workflow and list its runs.

```bash
gh workflow list
```

```bash
gh run list --workflow <deploy workflow> --status success --limit 10 --json displayTitle,headSha,createdAt
```

Use the newest run that is a real deploy of production, and not a dry run. Make sure that you have the commit that the run deployed. A workflow with a ref input can deploy a commit that is not the `headSha`. Then the title or the log of the run gives the commit.

Use one minute at most for the release. If you cannot find it, write `Unknown`.

Write the short commit and its date after the value. The triage skill uses the commit to find the release again.

**Age.** Has the defect shipped to production? The Age comes from Shipped in.

| Age | Shipped in | Meaning |
|---|---|---|
| New | `Pre-Release` | Customers do not have the defect. |
| Pre-Existing | A release name, or `Production` | The defect has shipped to production. |
| Unknown | `Unknown` | You do not know if the defect has shipped. |

If the evidence is a Field Issue from a released build, the defect has shipped. Write Pre-Existing, also when you did not find the first release.

**Effort.** The triage skill uses the effort to find quick wins. A wrong `small` uses the user's time later.

- `small`: one PR, less than one hour for a session, no decision necessary.
- `medium`: one PR, with some design.
- `large`: more than one PR, or the user must make a decision first.

### 2. Get the priority

Find the base priority in this table.

| Impact | Field Issue | Reproduced | Unverified |
|---|---|---|---|
| Data Loss, Security | Urgent | Urgent | High |
| Broken UX | Urgent | High | Medium |
| UX Polish | Medium | Low | Low |
| None | Low | Low | Low |

Then adjust it for Age.

| Age | Adjustment |
|---|---|
| New | No change. |
| Pre-Existing | One step lower for Reproduced and Unverified. No change for Field Issue. |
| Unknown | No change. |

A Field Issue gets no adjustment. Customers have the problem now, and the base priority already allows for a defect that has shipped.

Shipped in changes the priority only through the Age.

The reasons behind the table help with a case that it does not cover:
- Impact tells how important the issue is. Data loss is the most important, because the customer cannot get the data back.
- Evidence tells how sure we are. A live problem that stops a customer is more urgent than a data loss that nobody proved.
- Age tells if customers have the defect. A new defect is not with customers yet, and a fix now keeps it away from them. A pre-existing defect has shipped, and nobody reported it. It is important to fix, but it can wait for its turn.

Examples:
- Sync drops offline edits. You have the steps. The defect is in `main`, and no release contains it. Data Loss, Reproduced, New: **Urgent**.
- You read a migration that is not in production yet, and believe that it can delete rows. You did not reproduce it. Data Loss, Unverified, New: **High**.
- Crash reports show customers stuck on the sign-in screen in `v1.5.0`. Broken UX, Field Issue, Pre-Existing: **Urgent**, because a Field Issue gets no adjustment. It is above the migration issue, because it is live and proved.
- You reproduce a data loss that shipped in `v1.3.0`. Data Loss, Reproduced, Pre-Existing: Urgent, one step lower, **High**.
- A button is not aligned on iPad, and the defect shipped in `v1.1.0`. UX Polish, Reproduced, Pre-Existing: **Low**.

### 3. Find the tracker

The finding belongs to the repository that holds the code with the problem. That is not always the repository of the session.

This skill holds no project values. Get them in this order, and stop at the first step that gives an answer.

1. The CLAUDE.md of that repository names a tracker. Use it.
2. The user's CLAUDE.md names a tracker for that repository or for its owner. Use it.
3. The current task has a ticket, and the finding is in the same repository. Use the tracker of that ticket.
4. The repository has GitHub Issues. Use them.
5. If no step gives an answer, ask the user.

Give the repository of the finding to each `gh` command, as an argument or with `--repo <owner>/<name>`. Without it, `gh` reads the repository of the session. The owner and the name are in the URL of the `origin` remote of that repository.

This command tells if the repository has GitHub Issues, and if it is public.

```bash
gh repo view <owner>/<name> --json hasIssuesEnabled,visibility --jq '"issues=\(.hasIssuesEnabled) visibility=\(.visibility)"'
```

For Linear, find the team in this order:

1. The team that the CLAUDE.md names.
2. The team of the ticket of the current task, if that ticket is a Linear issue and the finding is in the same repository.
3. The team that `list_teams` gives. If it gives more than one team, ask the user.

**A finding with a security effect**

Do this check before you write to a tracker. Step 4 also writes, when it adds a comment.

The check applies to each finding that shows a way to get data or access. It applies also when the Impact value is not Security. If the tracker is a GitHub repository with the visibility `PUBLIC`, write nothing there. Tell the user immediately. A public issue or comment shows the hole to everyone.

### 4. Look for an existing issue

Search the open issues for the symptom and for the name of the file or the symbol.

If an issue exists, do not file a second one.
- If you have new evidence, add it as a comment.
- If the issue has the `Side Quest` label and your evidence is stronger, update it. Example: you reproduced an Unverified issue. Add the steps. Change the Evidence line in the body and the evidence label together, because the triage skill reads the body first. Then get the priority again.
- If the issue does not have the `Side Quest` label, a person owns it. Do not change its labels or its priority. If your priority is higher, say so in the comment.
- In the session, treat the finding as the priority that you got in step 2.
- Count it as "already tracked" in the final summary.

### 5. File the issue

Write the title and the body in the format below.

**Labels**

| Fact | Label |
|---|---|
| Each side finding | `Side Quest` |
| Impact | `Data Loss`, `Security`, `Broken UX`, or `UX Polish`. No label for None. |
| Evidence | `Field Issue`, `Reproduced`, or `Unverified` |
| Age | `Pre-Existing`. No label for New. |
| Shipped in | No label. The value is in the body. |

Linear uses these names. GitHub uses the same names in lower case with hyphens, for example `side-quest` and `broken-ux`.

**Linear**

Use `save_issue` with these values:
- `team`: the team from step 3.
- `priority`: from step 2. Urgent is 1, High is 2, Medium is 3, Low is 4.
- `state`: the backlog status of the team. `list_issue_statuses` gives its name.
- `labels`: the labels from the table, plus the labels that the project's CLAUDE.md requires for each issue.
- `relatedTo`: the ticket of the current task, if it is a Linear issue. The link shows where the finding came from. A ticket of a different tracker goes on the Found line only.
- No assignee and no cycle. No label that gives the work to a person or a group. No project, unless the project's CLAUDE.md requires one for this type of issue.

If a label from the table does not exist, make it with `save_issue_label`.

**GitHub Issues**

Write the body to a file in the scratchpad directory. Then run these commands for the repository of the finding. Make each label that you use.

```bash
gh label create side-quest --repo <owner>/<name> --force --color 5E6AD2 --description "Found by a Claude session during other work. Not triaged."
```

```bash
gh issue create --repo <owner>/<name> --title "<title>" --body-file <path> --label side-quest --label data-loss --label reproduced --label "priority:urgent"
```

GitHub has no priority field. Use one of the labels `priority:urgent`, `priority:high`, `priority:medium`, or `priority:low`.

**A different tracker**

Use the tools that the session has for that tracker. Keep the same title, body, labels, and priority.

### 6. Report and continue

- **Urgent:** Stop the task. Tell the user what is wrong, the three facts, the release, the issue link, and one action that you recommend. Wait for the answer.
- **High, Medium, Low:** Do not write a message about the finding. Keep the link for the final summary. Continue the task.

If the tracker does not respond, do not drop the finding. Put the full text in the final summary below the heading "Not filed".

## Issue format

**Title:** the symptom and the place. A person must understand it without the body.

- Good: `Offline edits are lost when the token refreshes during sync`
- Good: `test_export_retention is flaky: depends on wall-clock midnight`
- Bad: `Sync bug`
- Bad: `Follow-up from ABC-123`

**Body:** use this template exactly. The triage skill reads the first seven lines. The Repository line names the repository that holds the code with the problem, as `owner/name`.

```markdown
**Impact:** Data Loss
**Evidence:** Reproduced
**Age:** Pre-Existing
**Shipped in:** v1.5.0 (commit 3f2a91c, 2026-12-10)
**Effort:** small
**Found:** 2026-12-18, during ABC-123
**Repository:** my-org/my-app

## Problem
What is wrong, and who sees it. Two or three sentences.
If the current work avoids this defect, say how.

## Steps to reproduce
1. The steps, or the name of the test that fails.

For an Unverified issue, write "Not reproduced." Then write how a person can verify it.

## Evidence
- `path/to/File.swift:123`: what the code does there.
- The log line, the crash report, or the commit that brought the defect in.

## Suggested fix
The smallest fix that you believe is correct. Write "unknown" if you do not know.
```

A different session works on this issue later. That session has only this text. Give it the file paths, the symbols, and the evidence that it needs to start without this conversation.

Do not put secrets, tokens, or customer data in an issue.

## Final summary lines

End the final summary of the session with these lines. Make each identifier a link.

```
Side findings filed: 3 (ABC-571, ABC-572, my-tool#14). Already tracked: 1 (ABC-410).
High: ABC-571, Data Loss, Unverified, Pre-Release. A migration can delete rows of a shared space.
```

Write nothing more about the findings. Do not offer to fix them. Do not make a question, a button, or a new-session card for them.
