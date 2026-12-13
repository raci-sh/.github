# org/: the raci-sh GitHub settings, kept as code

- `repos.json` lists every repository with its class, visibility and whether it publishes releases (REPO-001, REPO-007). Each class sets the default branch, the merge methods, the strspc commands its repositories run and the checks they require (REPO-002, REPO-003, REPO-004, REPO-008, WORKFLOW-001, WORKFLOW-004 to WORKFLOW-006). Required checks are check-run names as GitHub reports them.
- `rulesets/` holds one file per org ruleset, in the body format of GitHub's rulesets API (ORG-001), with its bypass actors (ORG-006).
- `Compliance` and `Signed Commit` are enterprise rulesets: they are listed in `repos.json` and are not managed here.

## Status: draft, do not apply yet

`pr-copilot.json` and `pr-mandatory.json` were rebuilt from the repository view of the live rulesets, which hides their repository conditions and actor IDs; `repository_name: ~ALL` is assumed. `release-tags-immutable.json` is new. Before any of them is applied, regenerate the existing two from `gh api orgs/raci-sh/rulesets/<id>` (needs the `admin:org` scope) and settle the open questions below. Until then the org audit only reports differences.

## Open questions for the Chef

1. **Code owner review.** REPO-006 asks for a CODEOWNERS file naming the Chef on `.github/`, `rules/` and `.strspc/`. Enforcing it needs `require_code_owner_review: true` in `pr-mandatory`, which would also stop the strspc-pr-review bot from approving changes to those paths alone.
2. **Release tag creation.** `release-tags-immutable` blocks updating and deleting `v*` tags. Blocking their creation too would need a bypass for whatever creates release tags (release-please, through the raci-sh-app App or `GITHUB_TOKEN`).
3. **Admin bypass.** `pr-mandatory` lets enterprise owners and org admins skip it always (ORG-006). `pull_request` mode would keep the bypass for merges but stop direct pushes.
