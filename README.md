> **Archived.** These skills now live in [gherlein/skills](https://github.com/gherlein/skills), one folder per topic. This snapshot is out of date.

# gherlein-bare-skills

A snapshot of the AI-agent skills I keep in one folder and use every day with coding agents such as Claude Code.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop, so check your own biases before you love it or hate it on principle. Use at your own risk, fork freely, and don't @ me when it explodes. (But do drop me a note if it helps -- pay it forward.)

## What this is

This repo is a moment in time: a copy of the skills folder on my machine as of 2026-12-04. It is not a curated library or a maintained product. Skills here change, get renamed, or disappear as my work changes.

Each skill is a directory holding a `SKILL.md`, the format most coding agents now share. They are "bare" skills: plain folders, not wrapped in a plugin or marketplace.

## How I use it

Every agent keeps its skills in its own location: Claude Code reads `~/.claude/skills`, GitHub Copilot reads `~/.copilot/skills`, and so on. I don't copy skills into each of those by hand. I keep them in agent-neutral **stores** and use [sm (skills-mapper)](https://github.com/gherlein/sm) to link them into whichever agent folders I choose.

```mermaid
flowchart LR
    subgraph Stores
        A["this folder<br/>(hand-written skills)"]
        B["personal store<br/>(skills exported by tools)"]
    end
    T["tools: emx, gogl, gofi, sm"] -- "install-skill" --> B
    A -- "sm sync" --> C["~/.claude/skills"]
    B -- "sm sync" --> C
    A -- "sm sync" --> D["other agents' folders"]
    B -- "sm sync" --> D
    A -- "sm map" --> E["a project or sub-agent folder<br/>(a chosen subset)"]
```

The basic loop:

```bash
sm probe            # detect installed agents and add them to agents.toml
sm sync --dry-run   # preview the links
sm sync             # link every store skill into each agent folder
sm status           # each agent should show missing=0 unmanaged=0 dangling=0
```

`sm map` links a named subset of the store into a single folder, which keeps a project or sub-agent from seeing every skill I own.

## Skills that come from tools

Many of the skills I have installed are not in this repo. They ship inside the command-line tools they describe: each tool carries its own skill and writes it into my store with `install-skill` (`print-skill` shows it without installing). Get those from the tools themselves:

| Tool | What it does | Skill |
|---|---|---|
| [sm](https://github.com/gherlein/sm) | Mirrors one skills store into every agent's folder | `using-skills-mapper` |
| [emx](https://github.com/emergingrobotics/emx) | Terminal editor with Emacs keybindings, built for working alongside coding agents | `using-emx` |
| [gogl](https://github.com/gherlein/gogl) | Command-line control of GL.iNet 4.x travel routers | `gogl-cli` |
| [gofi](https://github.com/gherlein/gofi) | Command-line control of Ubiquiti UniFi UDM Pro controllers | `gofi-cli` |

```bash
gogl install-skill   # write gogl's skill into the store
sm sync              # link it into every agent
```

Because the skill ships with the binary, it always matches the version of the tool installed.

## Skills in this repo

**Engineering practice**

| Skill | Purpose |
|---|---|
| `engineering-principles` | Think before coding, simplicity first, surgical changes, goal-driven execution |
| `spec-driven` | Treat specs as authoritative; code implements them |
| `build-autonomous` | Full design-build-test cycle layered on the superpowers pipeline |
| `test-as-guardrails` | Testing workflow that prevents specification gaming |
| `edge-case-discovery` | Systematic search for missing edge cases |
| `refactoring` | Incremental refactoring with continuous test verification |
| `reverse-engineer` | Ten-phase framework for analysing an unfamiliar codebase |
| `clean-comments` | Remove obvious or redundant comments |
| `documentation` | README structure, writing style, Mermaid diagrams |
| `git-ops` | Commit messages, cherry-picks, rebase conflict resolution |
| `gitignore-policy` | Keep `.gitignore` correct when writing into a repo |
| `llm-context` | Conventions for a repo's `.llm/` directory |
| `onboard` | Layer context files onto a codebase after `CLAUDE.md` exists |
| `learn` | Record tricky problems and their fixes for next time |

**Go**

| Skill | Purpose |
|---|---|
| `go-via-make` | Build and test only through the Makefile |
| `go-build-binaries` | Cross-compiling, version stamping, shrinking, reproducibility |
| `go-code-quality` | Linters and analysers: govulncheck, staticcheck, gosec and others |
| `go-dependency-management` | Go toolchains, module upgrades, workspaces, forks |
| `go-dev-tooling` | Docs, formatting, debugging, modernizing, gopls |
| `go-diagnostics` | Benchmarks, pprof, execution traces, race detection |
| `go-testing-tools` | Focused tests, coverage, fuzzing, flaky tests, load testing |
| `go-third-party-tools` | Installing and pinning Go-written tools |
| `go-usb` | USB, HID and serial devices from Go |

**Releases**

| Skill | Purpose |
|---|---|
| `go-releases-howto` | GitHub Releases, `.deb` packages and a Homebrew formula via GoReleaser |
| `rust-releases-howto` | The same release flow for Rust command-line tools |

**APIs, data and frontend**

| Skill | Purpose |
|---|---|
| `rest-api-design` | REST conventions: status codes, pagination, errors, auth |
| `api-canary` | Black-box canary tests against a deployed API |
| `postgresql` | Data types, indexing, migrations, operations |
| `web-frontend` | React/TypeScript, Tailwind/shadcn, frontend testing |

Some skills refer to others by name (for example `build-autonomous` builds on the [superpowers](https://github.com/obra/superpowers) plugin). They work best installed together.

## Using these yourself

- Copy any skill folder into your agent's skills directory, or
- Clone this repo, add it as a store in sm's `agents.toml`, and run `sm sync`.

Read a skill before you install it. Skills tell an agent what commands to run, and several of these assume my setup: a Makefile in every project, Debian/Ubuntu, and my own GitHub account for releases.

## License

Unless stated otherwise, this repo is licensed under [MIT](LICENSE).

Not every skill here was written by me. Some were adapted from, or written by, other authors, and those authors' licenses take precedence over the MIT license. If a skill's folder includes its own license file or its `SKILL.md` names a license or author, that license applies to that skill. Skills that ship with tools (see [Skills that come from tools](#skills-that-come-from-tools)) are licensed by those tools' authors.
