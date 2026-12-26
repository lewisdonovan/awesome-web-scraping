# AGENTS.md

This repository is a curated "awesome list" of web-scraping resources,
organized as markdown files — one list per language/domain.

Before working in this repository, read:

- `spec/docs/overview.md` — what this repository is, its content policy, and
  its layout
- `spec/docs/conventions.md` — how the list documents are structured and formatted
- `spec/docs/categories.md` — the canonical category tree shared by the lists
- `spec/docs/tooling.md` — the markdown checker commands to run
- `spec/docs/topics.md` — the topic sweep ledger, so a topic and language
  pair is not scanned twice
- `spec/docs/plan.md` — open tasks and pending decisions
- `spec/docs/contribution.md` — how contributions are proposed and validated
- `spec/docs/agent-workflow.md` — how to keep docs in sync with the
  implementation

Note: `CONTRIBUTING.md` holds the contribution rules; `spec/docs/contribution.md`
describes the contribution workflow.

## Publishing rule CJ-45 (Lewis, 26 Dec 2026)

Lewis's words: "MAKE IT A RULE. If it's any of the following, and CI (or whatever other checks we have in place) has passed, publish to NPM and/or merge to main and/or publish to Vercel/live: OSS projects; Codejockeys software factory projects that are deliberately public. To be clear, in projects that have public sites/apps but private repos, the repos should still stay private, but publishing the latest version (eg: to Vercel, or GH main branch etc) is ok without consulting me."

- This project is covered. When every check passes, merge to main and let it deploy or release. Do not wait for Lewis.
- npm packages publish directly from GitHub with npm publish (trusted publishing). Never use npm stage.
- Never make this repository public if it is private.
- Still needs Lewis: spending money, live charging, and legal or identity forms.
- Workers on the DGX Spark (opencode) never merge; the coordinator merges for them.
