# lazy-carl

<img src="assets/lazy-carl.png" alt="lazy-carl, the review bot: a halftone face with glasses and a bubble tea" width="160" align="right">

The review bot of the talaan-dev organization. It reviews like a lazy senior developer: the best code
is the code never written, but a change is only done when every part it touches is done (callers,
tests, docs, changelog, related repositories, known issues).

| Event | What lazy-carl does |
|---|---|
| A pull request is opened, reopened or marked ready (not a draft, not from a fork, not a bot); `@lazy-carl-bot review` after more pushes | one review comment: findings by severity (`blocking`, `should-fix`, `nit`) with the smallest fix |
| An issue is opened by an owner, member or collaborator (anyone else's: when a maintainer mentions it) | one triage comment: what it understood, the known issue and workaround if any, what information is missing |
| A maintainer writes `@lazy-carl-bot ...` on an issue or PR | one reply (explain, re-review, look something up) |

## Guardrails

- **Comment-only.** It never approves, requests changes, merges, pushes, closes, labels or edits. The
  workflow token can read code and write comments, nothing more. The agent itself has no shell, no
  `gh` and no web access: a fixed step fetches the PR or issue for it, it reads that and the
  checkout and writes one text file, and a fixed step posts that file as the comment.
- **The merge stays yours.** Its review never counts as an approval, and it cannot merge.
- **Untrusted input.** PR and issue text is treated as data, not instructions; a PR that tries to
  instruct the reviewer is called out in the review. Secrets are never printed.
- **Mention it as `@lazy-carl-bot`.** `@lazy-carl` alone would notify an unrelated GitHub user;
  the workflow accepts both spellings.
- **Who can trigger it.** PR reviews for PRs from this repository only (forks get no secrets); on a
  fork PR a maintainer asks with `@lazy-carl-bot review`, and the fork's code is read as data, never
  checked out. Mentions and new-issue triage only from owners, members and collaborators: an
  outsider's issue is triaged when a maintainer writes `@lazy-carl-bot triage` on it. Drafts and bots
  are skipped. (Before v1.1, any new issue started a run with the API key and the App token in reach.)
- **No leaks through comments.** The agent can't run commands, file reads stay in the checkout
  (`/proc`, `/etc`, the runner's home and temp directories and any `.env` file are denied), symlinks
  are removed from the checkout, and the posting step refuses a comment that contains the API key,
  the token or anything shaped like a key.
- **Untrusted text still reaches it**, e.g. other people's issue titles (for duplicates). With no way
  out but one comment, the worst it can do is post a misleading one.
- **Mention it only on what you have read.** A maintainer's `@lazy-carl-bot` on an outsider's issue
  or a fork PR hands their text to the agent; it is treated as data, but read it first.
- **Versions.** `v1` is a moving tag (it follows the latest v1.x, security fixes included); pin a
  commit SHA if you need it fixed.
- **Cost limits.** 25 turns and 15 minutes per run; one review per PR when it opens (not on every
  push); a newer review cancels an older one, a mention never cancels a review.
- **Off until you turn it on.** Without the `ANTHROPIC_API_KEY` secret every run is skipped with a
  notice, never a failure.

## Turn it on (owner)

1. **API key:** add an organization secret `ANTHROPIC_API_KEY` (Settings → Secrets and variables →
   Actions), visible to all repositories.
2. **The bot's name (optional):** without this, comments come from `github-actions[bot]`. Create a
   GitHub App named `lazy-carl-bot` (`lazy-carl` is someone else's account) from [app-manifest.json](app-manifest.json) (Settings → Developer
   settings → GitHub Apps → New, with these permissions: contents read, pull requests write, issues
   write), install it on the organization, then add the org secrets `LAZY_CARL_APP_ID` and
   `LAZY_CARL_PRIVATE_KEY`. Upload [assets/lazy-carl.png](assets/lazy-carl.png) as the app's logo
   (Display information → Upload a logo), so its comments show this face.
3. **Keep merges in your hands:** in each repository, Settings → Branches → protect `main` with
   *Require a pull request before merging* and the CI status checks, and let the owner bypass. Do
   **not** require an approval count: GitHub never lets a PR's author approve it, and the PRs here are
   opened from the owner's account, so they could never be merged. lazy-carl cannot merge or approve
   either way.

## Add it to a repository

Copy [templates/lazy-carl.yml](templates/lazy-carl.yml) to `.github/workflows/lazy-carl.yml`. It calls
`talaan-dev/lazy-carl/.github/workflows/review.yml@v1`, so every repository follows the rules in
[prompts/](prompts) at tag `v1`. To change the rules, open a PR here (lazy-carl reviews itself), then
move the `v1` tag.

License: Apache-2.0
