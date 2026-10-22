# Contributing and workflow

- Code comments, documentation and commit messages are in English.
- Commit messages: a short title, a one- or two-sentence description, then
  bullet points describing what changed at a high level. No implementation
  internals, no attribution trailers.
- Work happens in a git worktree on a task branch; the branch is pushed after
  every batch of commits, then merged into `main` and `main` is pushed. As the
  project grows, merging moves to pull requests.
- Several sessions (human or agent) may be active at once. Check
  `git worktree list` and `git branch -a` before committing or merging.

