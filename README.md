# ITIL-style change management (GitHub)

This repository is a **central RFC log**: GitHub **issue forms** for Normal / Standard / Emergency changes and a **pull request template** you can reference from application repositories.

## Using with other repos

Open the RFC issue **here**, then in your app repo’s PR description link it:

`Refs wale-adeagbo/Change-Management-Workflow#<number>`

Canonical URL: [github.com/wale-adeagbo/Change-Management-Workflow](https://github.com/wale-adeagbo/Change-Management-Workflow)

(Or copy `.github/` into another repository if you prefer per-repo RFCs.)

## GitHub setup

1. **Labels** — create labels matching the templates (e.g. `change:normal`, `status:draft`, …). Issues apply labels from templates when those labels exist.
2. **Projects** — add a project, connect this repo, and use Status / dates for your board.
3. **Deployments** — in repos that release to production, use **Environments** with required reviewers for authorization.
