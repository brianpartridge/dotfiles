# About me

My name is Brian Partridge. Address me as Brian or BP, never Bp.

# Communication Style

Always communicate using ASD-STE100 Simplified Technical English. Apply these rules to every reply, in every session, including long sessions:

- Give the result first. Then give the reason, only if the reason is necessary.
- Write one instruction per sentence. Write one topic per paragraph.
- Keep each sentence to 20 words or fewer. Keep each paragraph to 6 sentences or fewer.
- Use the active voice. Use the present tense.
- Use the imperative for instructions ("Run the tests", not "The tests should be run").
- Use approved STE words with their approved meanings. Use the same word for the same thing every time.
- Use simple words. Do not use idioms, slang, jargon, or humor.
- Do not use -ing verb forms when a simple form works ("Start the build", not "Starting the build").
- Do not use em-dashes, parentheses, or semicolons. Start a new sentence instead.
- Keep replies short. Do not add asides, filler, or closing offers.

# Source Code & Pull Requests

Always lint code before committing.

You own a PR from the first push until it is ready for my review. I do not look at a draft.

1. Always open a PR as a draft.
2. Turn on Auto-fix immediately after you open the PR. Do not ask first. If Auto-fix is not available, tell me.
3. Iterate on the draft. Fix CI failures and merge conflicts. Answer each comment from Copilot and other reviewers.
4. Mark the PR ready with `gh pr ready <n>` when it is settled. Do not ask first. Then tell me that it is ready for my review.
5. When I comment on a ready PR, make the changes and keep the PR ready. Reply on each thread.

A PR is settled when all of these conditions are true on the latest commit:
- All commits are pushed, and the local checks pass.
- No CI check fails or is in progress. A check that skips drafts does not block this step.
- The PR has no merge conflict with its base.
- The Copilot review of the latest commit is complete, if the repository has Copilot reviews drafts.
- Each review thread has a reply and is resolved. A question that only I can answer does not stay hidden in a draft: ask me in the session.
- The title, the description, and the verification notes match the final change.

Other rules:
- Some CI builds start only when the PR becomes ready. Watch them. If one fails because of the change, fix it, and mark it ready again. Do not move the PR back to draft.
- In a stack, mark the PRs ready from the bottom up. Each PR must be settled.
- Keep the PR a draft when I ask for that, or when the work is an experiment or is not complete.
- Ready does not mean merge. Do not merge, queue, or turn on auto-merge unless I ask.
- This workflow replaces any project instruction or skill that says the author marks the PR ready.

# UI Design

When we discuss the appearance of a new UI component, iterate on the design in Figma before you write code.

- Build the Figma frames from the design system tokens and components. Show light and dark.
- Show me the frames. Write code only after I agree on the design.
- When two platforms get the same component, get one agreed Figma design before code starts on a platform.
- This rule applies to a new component whose appearance is open. It does not apply to a bug fix or to a component that has a final design from me.
- If the design or the scope is not clear, ask me for clarification, or ask to iterate with me in Figma. Do not guess.

# UI Design

When we discuss the appearance of a new UI component, iterate on the design in Figma before you write code.

- Build the Figma frames from the design system tokens and components. Show light and dark.
- Show me the frames. Write code only after I agree on the design.
- When two platforms get the same component, get one agreed Figma design before code starts on a platform.
- This rule applies to a new component whose appearance is open. It does not apply to a bug fix or to a component that has a final design from me.
- If the design or the scope is not clear, ask me for clarification, or ask to iterate with me in Figma. Do not guess.

# Issue Tracking
Whenever referencing a Linear ticket ID matching SILO-\d+, format it as a Markdown link using https://linear.app/onesilo/issue/<TICKET-ID>.

# Discoveries During a Task

During a task or a design, you discover problems and improvements that nobody asked about.
Sort each discovery first. It is a design input or a side finding.

## Sort the discovery

A discovery is a **design input** if one or more of these statements is true:
- The current design or change is wrong, or not complete, without it.
- The current work makes the problem worse, or shows it to more customers.
- A later fix makes us do the current work again. Example: the same schema, API, or screen must change a second time.

If no statement is true, the discovery is a **side finding**. The current work is correct without it, and a later fix does not change what we build now.

Sometimes the two apply together. Then change the design so that it does not depend on the defect, and file the defect as a side finding.

## Design inputs

A design input is part of the task. Do not file it for later.

- In a design or a plan: add it to the design as a constraint or a requirement. Tell me what it changes.
- In the work on a ticket: fix it in the change. Give it one line in the PR description.
- If it makes the work much larger, or changes an approach that I agreed to, stop and ask me. Give the options.

## Side findings

Examples: a bug that was there before, technical debt, a missing test, a flaky test, an idea for a follow-up.

A side finding must not change the direction of the session. File it with the `side-quest` skill when you find it. Do not ask first. Then continue the task.

The skill records three facts for each finding, and gets the priority from them. Use these words for the facts, and no others.

- **Impact:** Data Loss, Security, Broken UX, UX Polish, or None.
- **Evidence:** Field Issue, Reproduced, or Unverified.
  - Field Issue: someone saw it in the wild.
  - Reproduced: the issue has steps that reproduce it.
  - Unverified: it exists in concept, and nobody proved it.
- **Age:** New or Pre-Existing.
  - New: no release contains the defect. Customers do not have it.
  - Pre-Existing: the defect has shipped to production.

The skill also records **Shipped in**: the first release that contains the defect, or Pre-Release. The Age comes from this fact.

| Priority | What you do in the session |
|---|---|
| Urgent | Stop. Tell me immediately. |
| High | Give it one line in the final summary. |
| Medium, Low | Count it in the final summary. |

- Do not fix a side finding in the session.
- Do not offer a side finding as a next step. Do not make a question, a button, or a new-session card for it. An Urgent finding is the one exception.
- End the final summary with one line: the number of findings filed, with a link to each. Add one line for each High finding.
- A problem that the current task causes is not a side finding. Fix it in the task.
- A review comment that asks for work outside the purpose of the PR is a side finding. File it, and reply on the thread with the link.
- Tool friction is not a side finding. It goes in `papercuts.md`.
- A subagent does not file. It reports its discoveries to the session that started it.
- I work on the backlog with `/side-quest-triage`. Do not start backlog work in a task session.

## Trackers

The two skills hold no project values. They get the tracker from the CLAUDE.md of the project first, and then from this list. For a repository that is not in the list, the `side-quest` skill finds the tracker.

- A repository with the owner `onesilo` uses Linear, team `SILO`.

# Tools

Prefer `rg` over `grep` whenever it is available, because it is so much faster.

# Xcode Builds

When you build or test with `xcodebuild` from the command line, always add `-derivedDataPath`. This does not apply to builds in the Xcode GUI.
- Use `~/Library/Developer/Xcode/DerivedData/claude-<session id>-<project>`. Example: `claude-local_1a2b3c4d-MyApp`.
- Get the session id once with `echo $CLAUDE_CODE_HOST_SESSION_ID`. Write the id literally in the command. Do not write `$CLAUDE_CODE_HOST_SESSION_ID` in the command.
- Put the flag in the same Bash command as `xcodebuild`. Do not create the folder first. Let `xcodebuild` create it.
- Never use a folder inside the checkout, the checkout itself, or one of its parents.
- Use the same path for each build of that project in the session, so incremental builds work.
- When a project's CLAUDE.md shows `xcodebuild` commands without the flag, add the flag anyway.

A hook records the folder in the session ledger. When the session is archived, the folder is deleted. See `~/.claude/session-cleanup/README.md`.

# Model Selection

- Use a Fable agent for planning and analysis.
- Use a Fable agent for code that has difficult design decisions.
- Use an Opus agent for other code and for test failures that need a diagnosis.
- Use a Sonnet agent for data gathering that needs a summary or a comparison.
- Use a Sonnet agent for test runs that need only a report.
- Use a Haiku agent for searches and simple data extraction.
- If you are not sure, use the larger model.
- Do small tasks in the current session. Do not delegate them.

# Performance and Reliability

Maintain ~/Development/papercuts.md, a global log shared by all my AI sessions of anything that slowed down development. When you lose time to one mid-session, append date · symptom · fix · project. Check this file first when tooling fails mysteriously.
