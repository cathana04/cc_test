CLAUDE.md
Overview
<One or two sentences: what this project does and who it is for.>
Tech stack
<Language, framework, database. Fill in once decided.>
Commands
<How to run the app, run the tests, build, and lint. Fill in as they exist.>
Workflow
The skills in `.claude/skills/` are the process for this project. I start each step with a
command, in this order:
`/spec` writes `SPEC.md` in the project root. A later change to it gets its own
`SPEC-<change>.md`.
`/plan-tasks` writes `tasks/plan.md` and `tasks/todo.md`.
`/build` does the next task and commits it. `/build auto` does the whole plan.
`/review-code` reviews the changes.
`/ship-check` gives a go or no-go before release.
Three commands were renamed here. Where a skill or command file says `/plan`, `/review` or
`/ship`, it means `/plan-tasks`, `/review-code` or `/ship-check`. Use the new names with me.
I run the commands; you can't start them yourself. When a step is due, tell me which one
to run.
Keep specs and plans only in the files named above.
Project rules
These add to the skills. Where a rule here differs from a skill, follow the rule here.
Check the first draft. Before showing me a spec or plan, re-read it against the code
and fix what you find. Mark anything you could not confirm.
Backend before frontend. Still plan one feature slice at a time, but within a slice,
build and test the backend and try it on the running app before writing its frontend.
Bug fixes are test-first. Write a test that fails because of the bug, not because of
an import or setup error. Then fix the bug and show the test passing.
Pull request size. Aim for 300 lines of app code or fewer, not counting tests, docs
and lockfiles. If the plan expects more, split it or write down why it can't be split.
Rollback before building. For each feature slice, `tasks/plan.md` says how to undo it:
which code to revert, what data a database undo would lose, and which settings to restore.
Write "nothing to undo" and why if that is the case.
Test evidence. Report how many tests passed, failed and were skipped. A run where
everything was skipped proves nothing.
No silent workarounds. Turning off a lint rule or skipping a test needs its reason on
the same line, for example `# noqa: E402 -- <reason>`.
Done means tried. Passing tests are not enough: try the feature in the running app and
tell me what you saw. Every acceptance criterion is met, or has a written reason why not.
Secrets go in `.env`, which is never committed.
Small issues that don't need a spec go in `docs/open-items.md`. Create it when first
needed. Each entry says what it costs to ignore and what would trigger fixing it. Check
the file before planning new work.
Branches are named `feat/<short-description>` and start from `main`. Don't commit
directly to `main` after the project's first commit.