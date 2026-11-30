# lazy-carl

The review bot of the talaan-dev organization. It reviews like a lazy senior developer: the best code
is the code never written, but a change is only done when every part it touches is done (callers,
tests, docs, changelog, related repositories, known issues).

| Event | What lazy-carl does |
|---|---|
| A pull request is opened or updated (not a draft, not from a fork, not a bot) | one review comment: findings by severity (`blocking`, `should-fix`, `nit`) with the smallest fix |
| An issue is opened | one triage comment: what it understood, the known issue and workaround if any, what information is missing |
| A maintainer writes `@lazy-carl ...` on an issue or PR | one reply (explain, re-review, look something up) |

## Guardrails

- **Comment-only.** It never approves, requests changes, merges, pushes, closes, labels or edits. The
  workflow token can read code and write comments, nothing more, and the tool allowlist only has
  reading tools and `gh pr|issue view`, `gh pr diff` and `gh pr|issue comment`.
- **Your approval stays yours.** Its review never counts as an approval. Protect `main` with a
  required human review (below), so nothing merges without you.
- **Untrusted input.** PR and issue text is treated as data, not instructions; a PR that tries to
  instruct the reviewer is called out in the review. Secrets are never printed.
- **Who can trigger it.** PRs from this repository only: forks get no secrets, so a maintainer asks
  with `@lazy-carl review` instead. Mentions only from owners, members and collaborators. Drafts and
  bots are skipped.
- **Cost limits.** 25 turns and 15 minutes per run, one run per PR or issue at a time (a new push
  cancels the older review).
- **Off until you turn it on.** Without the `ANTHROPIC_API_KEY` secret every run is skipped with a
  notice, never a failure.

## Turn it on (owner)

1. **API key:** add an organization secret `ANTHROPIC_API_KEY` (Settings → Secrets and variables →
   Actions), visible to all repositories.
2. **The bot's name (optional):** without this, comments come from `github-actions[bot]`. Create a
   GitHub App named `lazy-carl` from [app-manifest.json](app-manifest.json) (Settings → Developer
   settings → GitHub Apps → New, with these permissions: contents read, pull requests write, issues
   write), install it on the organization, then add the org secrets `LAZY_CARL_APP_ID` and
   `LAZY_CARL_PRIVATE_KEY`.
3. **Require your approval:** in each repository, Settings → Branches → protect `main` with
   *Require a pull request before merging* and *Require approvals: 1*. lazy-carl cannot approve, so
   every merge needs a human.

## Add it to a repository

Copy [templates/lazy-carl.yml](templates/lazy-carl.yml) to `.github/workflows/lazy-carl.yml`. It calls
`talaan-dev/lazy-carl/.github/workflows/review.yml@v1`, so every repository follows the rules in
[prompts/](prompts) at tag `v1`. To change the rules, open a PR here (lazy-carl reviews itself), then
move the `v1` tag.

License: Apache-2.0
