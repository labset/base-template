# AGENTS.md

Nx + pnpm monorepo for Go services and TypeScript surfaces, with tools pinned in `mise.toml`. Setup is in [README.md](README.md).

## Tasks

- Run tasks from the root through Nx: `pnpm dev`, `pnpm lint`, `pnpm test`, `pnpm build`.
- Don't run `generate` yourself: `build`, `lint`, `test` and `dev` run it first, along with their dependencies' `build` (see `nx.json`).
- Mark any new long-running target `continuous` in `nx.json`.
- Before pushing, run `pnpm format:check` and `pnpm affected`, as CI does.
- CI installs only the tools listed in `mise.ci.toml`. When you add a tool to `mise.toml` that a CI task needs, add it there too.

## Sandbox

- If Go can't create its cache, run `export GOPATH=$HOME/go`.
- Outbound network is default-deny; allowed hosts are in `.sandbox/network-policy/network-policy.yaml`. You can't approve your own access: ask the user to approve on the host, or propose a change to that file (it takes effect in a new sandbox).
- Use HTTPS for GitHub and don't change `origin`. Derive the repo rather than hardcoding it:

```bash
repo="$(gh repo view --json nameWithOwner -q .nameWithOwner)"
git push -u "https://github.com/$repo.git" <branch>
gh pr create --repo "$repo" --base main --head <branch>
```

## Commits

- Work on a feature branch, never on `main`. Commit and push only when asked.
- Short, lowercase, imperative messages (e.g. `add sandbox network policy kit`).
- Don't run `pnpm sign`; the author signs commits outside the sandbox.
