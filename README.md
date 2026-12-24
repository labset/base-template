# base-template

Labset base template: an [Nx](https://nx.dev) + [pnpm](https://pnpm.io) monorepo with a [mise](https://mise.jdx.dev)-pinned toolchain (Node, Go, protobuf/buf codegen), CI, and an optional [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) for agent work.

## Getting started

Install [mise](https://mise.jdx.dev/installing-mise.html) (`brew install mise`) and [activate it in your shell](https://mise.jdx.dev/getting-started.html#activate-mise), then:

```bash
mise install   # pinned toolchain from mise.toml
pnpm install

pnpm dev       # start everything in dev mode
pnpm lint
pnpm test
pnpm build
pnpm affected  # lint, build and test projects changed since origin/main
```

## Task graph

Defined in [`nx.json`](nx.json):

- `build`, `lint`, `test` and `dev` first run the project's `generate` (codegen) and the `build` of its dependencies, so workspace packages are used built, as if from a registry.
- `dev` is [continuous](https://nx.dev/docs/concepts/mental-model#continuous-tasks): Nx doesn't wait for it to exit, so `pnpm dev` runs every dev server at once.
- `generate`, `build`, `lint` and `test` are cached in `.nx/cache`. A cache hit restores the task's declared `outputs` (`dist`, `build` and `out` for `build`), so a `generate` that writes files must declare them as `outputs`.

```bash
pnpm exec nx graph   # explore the project graph
```

## Sandbox

To run an agent with network access limited to [`.sandbox/network-policy`](.sandbox/network-policy/network-policy.yaml), install [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`brew install docker/tap/sbx && sbx login`) and run:

```bash
.sandbox/run.sh [name]   # create the sandbox, or reopen it
```

See [`.sandbox/README.md`](.sandbox/README.md) for details.

## CI

- **ci-pr**: on pull requests to `main`, runs `pnpm format:check` and `pnpm affected`.
- **ci-main**: on pushes to `main`, full verification.
