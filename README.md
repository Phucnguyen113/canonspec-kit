# This repository is archived

The Canonspec skills now ship from the main repository, [Phucnguyen113/canonspec](https://github.com/Phucnguyen113/canonspec). This repo is read-only and gets no more updates. The coding-workflow kit it held (a superpowers fork, later an add-on) has been retired.

## Install the Canonspec skills

- Claude Code: `/plugin marketplace add Phucnguyen113/canonspec`, then `/plugin install canonspec@canonspec`
- Codex: `codex plugin marketplace add Phucnguyen113/canonspec`, then `codex plugin add canonspec@canonspec`
- OpenCode and other agents that read a skills folder: `canonspec skills install --agent opencode --global` (or `--agent agents`), or `npx -y canonspec-sync skills install --agent opencode --global` without the full CLI

## Remove the old kit

Uninstall whichever name you installed (`screen-spec-agent`, `canonspec-kit`, `canonspec`, `canonspec-dev`):

- Claude Code: `claude plugin uninstall <plugin>@<marketplace>` (e.g. `screen-spec-agent@screen-spec-agent`, `canonspec-dev@canonspec-kit`), then `claude plugin marketplace remove <marketplace>`
- Codex: `codex plugin remove <plugin>@<marketplace>`, then `codex plugin marketplace remove <marketplace>`. Also delete the `canonspec` / `screen-spec` entries under `SessionStart` in `~/.codex/hooks.json`, and the folder `~/.canonspec/kit/` if it exists
- OpenCode: remove the `…@git+https://github.com/Phucnguyen113/…` entry from `plugin` (or `plugins`) in your OpenCode config
- In repositories where `canonspec agents-md` ran: delete the block between `<!-- canonspec:start -->` and `<!-- canonspec:end -->` in `CLAUDE.md` and `AGENTS.md`

If you used upstream superpowers before installing the fork, reinstall it from [obra/superpowers](https://github.com/obra/superpowers).

---

*The previous README follows, kept for reference.*

# Screen-spec Agent

Powered by [superpowers](https://github.com/obra/superpowers) by Jesse Vincent.

Screen-spec's agent workflow, built on superpowers. Needs a Screen-spec server (flows whose MCP tools the server lacks turn themselves off); without `.screen-spec.json` it behaves like upstream superpowers.

This kit is one part of Screen-spec, next to the web app, the Figma plugin and the MCP server. It is a fork of superpowers (MIT, Copyright (c) 2025 Jesse Vincent); upstream's `LICENSE` is kept as is.

## Install

```sh
npx github:Phucnguyen113/screen-spec-agent
```

https://github.com/Phucnguyen113/screen-spec-agent is the distribution repo. Its name comes from `distRepo` in `screen-spec/kit.config.json`, which the release build fills in here. The installer never installs silently. It prints what will be installed where and asks `Install into <harness> (<scope>)? [y/N]` for each supported harness found on your PATH (default No). Without a terminal it installs nothing unless you pass `--yes`. It does not write any MCP configuration.

- `--yes`: skip the prompts (the notice is still printed).
- `--only claude,codex,opencode`: only these harnesses.
- `--scope user|project`: default `user`. `project` installs into the current repo (Claude Code and `./opencode.json`); Codex has no project scope and is skipped.
- `--dry-run`: print the plan only.

This kit replaces upstream superpowers: it ships skills with the same names, so running both duplicates them. If the installer detects upstream, it prints the uninstall command and leaves it alone. To remove the kit, see [`screen-spec/docs/harness-install.md`](screen-spec/docs/harness-install.md).

The install commands it runs come from each harness's `--help` output and docs. They have not been verified by a real install. See [`screen-spec/docs/harness-install.md`](screen-spec/docs/harness-install.md) for the exact commands per harness.

## Setup

In a project repo, ask your agent to run the `screen-spec-setup` skill. It writes `.screen-spec.json` (server URL, name of the env var that holds your API key, project ids) and a project-level MCP config for your harness. The key itself is never written to a file; export it in the env var (default `SPEC_TOOL_KEY`).

## Supported harnesses

Claude Code, Codex and OpenCode. Other harnesses that upstream superpowers supports are inherited from upstream and untested here.

## Evals

Scenario evals run a headless agent against a fake Screen-spec server. They are manual, cost model tokens, and are not part of the test suite. See [`screen-spec/evals/README.md`](screen-spec/evals/README.md) (in the Screen-spec monorepo; evals are not shipped in this repo).

## Upstream sync

Which superpowers version this is based on, and how to pull a newer one, is in [`screen-spec/UPSTREAM.md`](screen-spec/UPSTREAM.md).

## Releasing (maintainers)

Pushing a tag `agent-kit-v<version>` to the Screen-spec monorepo runs `.github/workflows/agent-kit-release.yml`. It runs the kit tests, builds `dist/` with `screen-spec/release/build-dist.mjs`, and pushes it as a commit and a `v<version>` tag to the distribution repo. It needs:

- repository variable `AGENT_KIT_DIST_REPO`: the distribution repo as `owner/name`;
- repository secret `AGENT_KIT_DIST_DEPLOY_KEY`: private half of a deploy key with write access to that repo.

If either is missing the workflow fails with a message and pushes nothing.
