# GitHub Issues

Track issues and specs in `italik/AZ-Lighthouse`. Run `gh` from the repository root.
Before filing the first issue in a session, verify the target with `gh repo view --json nameWithOwner`.

- Publish a ticket with `gh issue create --title "..." --body-file <file>`.
- Fetch a ticket with `gh issue view <number> --json number,title,body,labels,comments`.
- Find work with `gh issue list --state open --label <label>`.
- Apply or remove labels with `gh issue edit`.
- Link child tickets as GitHub sub-issues and record blockers as issue dependencies.
  Where those features are unavailable, use `Part of #<parent>` or `Blocked by: #<blocker>` in the issue body.
- Record the resolution with `gh issue comment` before closing the ticket with `gh issue close`.

PRs as a request surface: no.
