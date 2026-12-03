# Changelog

`v1` is a moving tag: it points at the latest v1.x release. Pin a commit SHA for an immutable version.

## v1.1.1 - 2026-11-30

### Fixed
- The step that drops symlinks from the checkout failed on GNU find (`-prune` next to `-delete`), so runs with an
  API key stopped there. It now deletes every symlink outside `.lazy-carl/` with one `find -type l … -delete`.

## v1.1.0 - 2026-12-01

### Security (found by Patrick)
- New issues start a run only from owners, members and collaborators (like mentions). Before, an issue from anyone
  ran the agent with the API key and the App token in reach, and the action's non-write gate was open (`'*'`).
- The agent has no shell, no `gh` and no web tools. A fixed step fetches the PR or issue into `.lazy-carl-in/`; the
  agent reads that and the checkout and writes `.lazy-carl-out/comment.md`; a fixed step posts it. Before, the
  allowed `gh ... comment --body-file <path>` could post any file, `/proc/self/environ` included.
- File reads outside the checkout are denied; symlinks are removed from the checkout; the posting step refuses a
  comment that contains the API key, the token or a key-shaped string.

## v1.0.0 - 2026-11-30
- First release: PR reviews, issue triage and maintainer mentions, comment-only.
