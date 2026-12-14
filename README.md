<p align="center">
  <img src="assets/banner.png" alt="Pixel art banner: a crab on rocky tide pools at sunset, with waves, sea stacks, and a forested headland, under the title Beautiful Rust and the subtitle Idiomatic Rust, distilled">
</p>

# Beautiful Rust

Three standard [Agent Skills](https://agentskills.io) and a lints config that teach coding
agents to write, review, port, and enforce idiomatic Rust:

- **`rust-best-practices`** loads whenever an agent writes or changes Rust, and steers it
  toward idiomatic, robust, maintainable code.
- **`rust-review`** reviews existing Rust code, a file, a crate, or a diff, and writes a
  prioritized report where every finding cites the rule it breaks and shows the fix.
- **`rust-port`** ports C, C++, Python, Go, or JavaScript to idiomatic Rust with the same
  behavior, porting the original tests first so you can prove the two match.
- **`lints/`** is a drop-in clippy configuration that enforces the machine-checkable rules
  in CI.

They work with Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Gemini CLI, and any other
agent that reads the Agent Skills format. Every code example in the skills compiles on
stable Rust, and every lint in the config was checked against current clippy.

The guidance is distilled from five sources, with a condensed digest of each bundled in
the skill so the agent can consult the original reasoning when it needs to:

- [Google Rust Style Guide](https://google.github.io/styleguide/rustguide.html)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) (official rust-lang checklist)
- [Effective Rust](https://www.lurklurk.org/effective-rust/) by David Drysdale
- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/) (idioms, patterns, anti-patterns)
- [Microsoft Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/)

Where the sources disagree, the skill picks a side and says why.

### Changelog

Every change to this repository is recorded in [CHANGELOG.md](CHANGELOG.md) — Keep a
Changelog format, dated entries, newest first (see CLAUDE.md for the convention).
Latest, in one line: the sibling registry grew to the twenty-one Beautiful
implementations, adding the devops CLI, mobile and extension companions, this
repository established the dated-changelog convention that records each session's
change alongside it, and the kit plane gained a `core/robustness-reviewer` agent —
a Facta-Dev customization of the ei2 aap-robustness fault-tolerance methodology.

## The playbooks

These skills are the runnable, machine-checked enforcement of the
[facta playbooks](https://github.com/Facta-Dev/ai-coding-playbook). Start with
[`PLAYBOOK_MASTER.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER.md) — the catalog, precedence and
cross-playbook invariants — then read
[`PLAYBOOK_RUST.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_RUST.md) for this stack, and use this repository as
the worked example. The set has the master plus the platform playbooks indexed in the playbook set's README §3,
split into `_PART<n>` files where needed; the repository also ships thirteen
runnable kits (Go, Rust, Node.js, Python, Java, extension, desktop, desktop-electron, React
Native, Android, iOS, frontend, CLI), the model-routing guide and the
instruction-budget tooling. The shared contracts (`PLAYBOOK_URLS.md`,
`PLAYBOOK_TESTS.md`, `PLAYBOOK_SECURITY.md`, `PLAYBOOK_AUDIT.md`,
`PLAYBOOK_CLAUDE_CODE.md`) apply across the series.

This repository is one of the fifteen implementations of the single playbook
set (the **1:n** series: `ai-coding-playbook` is the 1, the Beautiful
repositories are the n). It implements `PLAYBOOK_RUST.md`; the playbook governs this
repository, and implementation gaps are reported upstream. The rule is in
[`PLAYBOOK_MASTER_PART3.md` §12](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER_PART3.md).

Before this repository's build, review or port skills run, a system or change is designed under [`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md): the user-scope `blueprint` skill interviews, locks the stack, and hands off a self-contained bundle naming this repository as the implementation.


## What it changes

Asked for a small semver-parsing library, an agent without the skill produced working
code with public fields, no `# Errors` docs, and `unwrap()` in its doc examples. With the
skill, the same agent kept the fields private, documented failure modes, and wrote doc
examples users can copy safely. Condensed from those two runs:

```rust
// Without the skill
/// A semantic version. The fields are public for convenience.
pub struct Version {
    pub major: u64,
    pub minor: u64,
    pub patch: u64,
    pub pre: Vec<Identifier>,
    pub build: Vec<String>,
}

impl Version {
    /// Parses a version string.
    ///
    /// ```
    /// let v = Version::parse("1.2.3").unwrap();
    /// ```
    pub fn parse(s: &str) -> Result<Version, ParseError> { /* ... */ }
}
```

```rust
// With the skill
/// A semantic version. Equality, hashing, and ordering ignore build metadata.
pub struct Version {
    major: u64,
    minor: u64,
    patch: u64,
    pre: Vec<Identifier>,
    build: Vec<String>,
}

impl Version {
    /// Parses a version string according to SemVer 2.0.0.
    ///
    /// # Errors
    ///
    /// Returns [`ParseVersionError`] if the string is empty, a numeric part has a
    /// leading zero or overflows `u64`, or an identifier contains invalid characters.
    ///
    /// ```
    /// # use semver_lite::Version;
    /// # fn main() -> Result<(), semver_lite::ParseVersionError> {
    /// let v = Version::parse("1.2.3-beta.1")?;
    /// assert_eq!(v.major(), 1);
    /// # Ok(())
    /// # }
    /// ```
    pub fn parse(s: &str) -> Result<Self, ParseVersionError> { /* ... */ }

    /// Returns the major version number.
    pub fn major(&self) -> u64 { self.major }
}
```

Across three test tasks (a library, a CLI, and refactoring a messy module), the skill
passed 29 of 30 checks against 24 of 30 without it. See [Testing the skills](#testing-the-skills).

## Agent kit (Claude Code)

This repo carries the `rust` kit plane from
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):
`.claude/agents`, `.claude/skills`, `.claude/commands`, and the
`model-routing:ollama` block in `CLAUDE.md`. Some agents in this pack are
Facta-Dev customizations of ei2 methodology agents
(https://facta.dev/products/ei2), used under their MIT license.

Verify or repair the wiring from the playbook checkout:

```
bash ai-coding-playbook/scripts/claude-kit/configure-repo.sh . --kit=rust --check
```

`configure-repo.sh` is idempotent, never deletes, and backs up
`.claude/settings.json` under `.claude/backups/` before any merge.

## Toolchain

The repository is built and maintained with the same code-intelligence and
token stack as the Beautiful series, installed and wired by
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):

| Tool | Role in this repository |
| --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | Generates the repository diagrams in `docs/architecture/` as explorable HTML, typed JSON and SVG exports. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Builds the queryable knowledge graph at `graphify-out/graph.json`; `/graphify` and `graphify query` answer cross-file questions. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Indexes symbols into `.codegraph/`; `codegraph explore`, `impact` and `affected` answer structural questions before grep. |
| [RTK](https://github.com/rtk-ai/rtk) | Token-optimized shell proxy: a `PreToolUse` hook rewrites commands and `rtk gain` reports the savings. |
| [Open Code Review](https://github.com/Facta-Dev/open-code-review) | Runs the deterministic review pre-pass: `ocr delegate` selects the reviewable files and rules, and `ocr review` adds line-level findings with a per-run model tier. |
| [claudectx](https://github.com/Horilla/claudectx) | Audits what the context loads and what it costs; `npx claudectx analyze` is read-only. |
| [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) | Optional second code graph over MCP, with the startup timeouts its large binary needs. |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | Codebase-comprehension plugin: layers, guided tours and the knowledge-graph dashboard. |
| [claude-code-cli-cost-tracker](https://github.com/Facta-Dev/claude-code-cli-cost-tracker) | Stop-hook accounting: per-model token totals, with USD, land in `.claude/costs.json`. |

`scripts/hooks/knowledge-sync.sh` runs `codegraph sync` and `graphify update`
after an edit and when a response ends; `scripts/hooks/cost-sync.sh` bills the
session. The `memory-ops` rule in `.claude/rules/memory-ops.md` makes the order
explicit: CodeGraph and Graphify before grep, the repository `MEMORY.md` before
re-deriving history. The indexes and the cost file are local to the checkout and
gitignored; nothing here is imported by the product build.

Install reference and the verified versions: [`PLAYBOOK_INSTALL.md` §4.2](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_INSTALL.md#42-code-intelligence-and-token-tools) and the [playbook README §4.4](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/README.md#44-the-ai-toolchain).

## Install

Each skill is a folder under `skills/`: `rust-best-practices/`, `rust-review/`, and
`rust-port/`. Every option below puts those folders where your agent looks for skills.
Install all three; the review and port skills lean on the best-practices skill for style.

### Any agent, one command

The [`skills`](https://github.com/vercel-labs/skills) installer supports most agents
(Node 22.20 or later):

```bash
npx skills add morganlinton/BeautifulRust
```

Add `-g` to install for your user instead of the current project, or `-a <agent>` to pick
an agent, such as `-a codex` or `-a cursor`.

### Claude Code

Install it as a plugin so updates arrive with one command:

```bash
claude plugin install beautiful-rust --marketplace morganlinton/BeautifulRust
```

Inside a session, the same thing is:

```
/plugin marketplace add morganlinton/BeautifulRust
/plugin install beautiful-rust@beautiful-rust
```

This installs all three skills. They appear as `/beautiful-rust:rust-best-practices`,
`/beautiful-rust:rust-review`, and `/beautiful-rust:rust-port`, though you rarely need to
call them, since they trigger on their own. To try it for one session without installing, clone the repo
and run `claude --plugin-dir ./BeautifulRust`.

### OpenAI Codex

Install it as a plugin:

```bash
codex plugin marketplace add morganlinton/BeautifulRust
codex plugin add beautiful-rust@beautiful-rust
```

This installs all three skills as `beautiful-rust:rust-best-practices`,
`beautiful-rust:rust-review`, and `beautiful-rust:rust-port`. The same package works in
the ChatGPT desktop app.

### GitHub Copilot

With GitHub CLI 2.90 or later:

```bash
gh skill install morganlinton/BeautifulRust rust-best-practices
gh skill install morganlinton/BeautifulRust rust-review
gh skill install morganlinton/BeautifulRust rust-port
```

This installs into the current project by default. Add `--scope user` to install for your
user, or `--agent <name>` to install for a different agent.

### Gemini CLI

```bash
gemini skills install https://github.com/morganlinton/BeautifulRust --path skills/rust-best-practices
gemini skills install https://github.com/morganlinton/BeautifulRust --path skills/rust-review
gemini skills install https://github.com/morganlinton/BeautifulRust --path skills/rust-port
```

### Cursor or anything else: copy the folder

Clone the repo and copy the three skill folders into your agent's skills directory.
Most agents now read the shared `.agents/skills/` location:

```bash
git clone https://github.com/morganlinton/BeautifulRust
mkdir -p ~/.agents/skills
cp -R BeautifulRust/skills/rust-* ~/.agents/skills/
```

| Agent | User directory | Project directory |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` or `~/.agents/skills/` | `.github/skills/` or `.agents/skills/` |
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/` | `.cursor/skills/` or `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |

Claude Code does not read `.agents/skills/`, so use its own directory or the plugin.
Restart the agent if the skill doesn't show up right away.

### claude.ai

claude.ai takes one zip per skill, with the skill folder as the zip root:

```bash
cd skills
zip -r ../rust-best-practices.zip rust-best-practices -x '*.DS_Store' -x '*/evals/*'
zip -r ../rust-review.zip rust-review -x '*.DS_Store' -x '*/evals/*'
zip -r ../rust-port.zip rust-port -x '*.DS_Store' -x '*/evals/*'
```

Upload each under **Customize > Skills**. Code execution must be enabled first.

## Reviewing existing code

Ask your agent to review a file, crate, or diff, for example "review src/parser.rs" or
"what would you change in this PR". The `rust-review` skill runs `cargo fmt`, `clippy`, and
the tests when a toolchain is available, then writes a report with three tiers: must fix,
should fix, and consider. Every finding gives a `file:line` location, the rule it breaks
with its source (an API Guidelines code such as `C-GETTER`, an Effective Rust item, a
Microsoft guideline, or a clippy lint), and the smallest code change that fixes it. Each
report ends with what the code already does well.

[`examples/review-inventory.md`](examples/review-inventory.md) is a real review the skill
produced for the deliberately messy module in the eval cases.

## Porting code to Rust

Ask your agent to port a module, for example "port parser.c to Rust" or "rewrite this
Python service in Rust". The `rust-port` skill reads the original and its tests, ports the
tests first, designs a Rust API instead of transliterating the original, and verifies with
`cargo test` and `clippy`. It maps each language's habits to their Rust equivalents:
`NULL` and `None` to `Option`, error codes and exceptions to an error enum, out-parameters
to return values, flag ints and magic strings to typed enums and options, and dict
insertion order to an ordered collection instead of a `HashMap` that would silently
reorder output. Each port comes with a `PORTING.md` that maps the old API and tests to the
new ones and lists every deliberate difference.

## Bevy

Bevy calls your systems and builds their arguments, so some general Rust advice is wrong
for them. Taken at face value, the skills would tell an agent to change `Res<Time>` to a
reference, replace `use bevy::prelude::*` with explicit imports, and split a system to
quiet clippy. When a crate depends on `bevy` or `bevy_ecs`, both the writing and review
skills now read [`references/bevy.md`](skills/rust-best-practices/references/bevy.md)
first. It covers Bevy 0.20 and does two things:

- **It names the conventions to leave alone:** system parameters taken by value, the
  Bevy prelude, public fields on plain-data components, and complex query types.
- **It lists the ECS bugs that compile cleanly.** Two queries that can both mutate the
  same component panic with error B0001 on the first frame. A system can read the world
  before another system's `Commands` have applied. Systems that depend on each other may
  have no order between them. A `.single().unwrap()` crashes the game once the player
  dies.

Every behavior in the reference was checked with a test against bevy 0.20.0. Two eval
cases cover it: a review of a combat plugin with two of those bugs planted, and a feature
added to the fixed plugin, which checks that the agent keeps Bevy's conventions.

## Enforcing the rules with clippy

The skills teach the rules; the lints keep them from slipping back in. Copy
[`lints/clippy.toml`](lints/clippy.toml) next to your `Cargo.toml` and paste the `[lints]`
block from [`lints/lints.toml`](lints/lints.toml) into it, then run:

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

It flags `unwrap()` outside tests, `unsafe` blocks without a `// SAFETY:` comment, `#[allow]`
without a reason, any `bool` function parameter, silent lossy `as` casts, missing `# Errors`
and `# Panics` docs, `assert!` without a message, exported enums that aren't
`#[non_exhaustive]`, and leftover `dbg!` and `todo!`. Lints marked `[lib]` in the file are
for libraries, and applications can drop them. Bevy crates need four extra allows,
listed in the [Bevy reference](skills/rust-best-practices/references/bevy.md#keep-bevys-conventions),
because the table otherwise flags every idiomatic system signature.

Every lint in the table is proven to fire. [`lints/check/`](lints/check/src/lib.rs) is a small crate
with one deliberate violation per lint, and this script runs clippy on it from the repo
root:

```bash
bash scripts/check-lints.sh
```

It fails if a lint stops firing, if something unexpected fires, or if the check crate's
copy of the table drifts from `lints/lints.toml`. `allow_attributes` and
`allow_attributes_without_reason` need `rust-version = "1.81"` or later, because clippy
switches them off for crates that can't use `#[expect]`.

## What the writing skill covers

`skills/rust-best-practices/SKILL.md` is about 500 lines, organized so an agent can scan
it while coding:

1. Mindset: Rust-shaped code, invalid states unrepresentable, application vs library
2. Pre-handback checklist: fmt, clippy with `-D warnings`, test, doc; lint policy
3. Ownership and borrowing: what to do instead of cloning for the borrow checker
4. Types and API design: naming, newtypes, common traits, builders, visibility, generics vs `dyn`
5. Errors and panics: `Option` vs `Result` vs panic, library vs application error types
6. Everyday idioms: iterators, combinators, `format!`, imports, drop guards
7. Concurrency and async: `Send` assertions, lock discipline, `async fn`, yield points
8. Unsafe and FFI: when it's allowed, `SAFETY:` comments, soundness, bindgen
9. Crates, modules, dependencies: workspace layout, features, semver
10. Documentation and comments
11. Tests
12. Performance, in order
13. Final checklist

`skills/rust-best-practices/references/` holds one digest per source for deeper lookups.

## Architecture diagrams

This repo ships eight [Archify](https://github.com/tt-a1i/archify) diagrams under
[`docs/architecture/`](docs/architecture/README.md), each explorable as a standalone HTML
page with an SVG export. They document the backend-rust contract this guidance is
distilled from.

<p align="center">
  <img src="docs/architecture/c4-containers.svg" alt="C4 container diagram of the backend-rust contract: browser and CLI clients reach an edge nginx that fronts the axum API with PostgreSQL 17 behind the sqlx pool, the OIDC provider stands in front of the warden guard, and mail and OTLP vendors leave through port traits">
</p>

| Diagram | SVG | What it shows |
|---|---|---|
| [c4-containers](docs/architecture/c4-containers.html) | [svg](docs/architecture/c4-containers.svg) | Container view: clients → edge nginx → axum API + Postgres, OIDC provider, mail and OTLP vendors |
| [services-slices](docs/architecture/services-slices.architecture.html) | [svg](docs/architecture/services-slices.architecture.svg) | Crate topology: composition root, feature slices, platform crates, shared kernel |
| [auth-algorithm](docs/architecture/auth-algorithm.workflow.html) | [svg](docs/architecture/auth-algorithm.workflow.svg) | The auth algorithm as gated steps: code, gates, token minting, refresh rotation |
| [outbox-algorithm](docs/architecture/outbox-algorithm.workflow.html) | [svg](docs/architecture/outbox-algorithm.workflow.svg) | Durable mail delivery on the zero-broker `email_jobs` outbox: claim, send, backoff |
| [auth-sequence](docs/architecture/auth-sequence.sequence.html) | [svg](docs/architecture/auth-sequence.sequence.svg) | The full auth request chain across client, API, Postgres, worker and mail vendor |
| [outbox-sequence](docs/architecture/outbox-sequence.sequence.html) | [svg](docs/architecture/outbox-sequence.sequence.svg) | The worker's message trace: enqueue, claim, send, retry, purge |
| [database-dataflow](docs/architecture/database-dataflow.dataflow.html) | [svg](docs/architecture/database-dataflow.dataflow.svg) | Where identity data goes: tables, outbox rows, delivery and ledgers |
| [runtime-lifecycle](docs/architecture/runtime-lifecycle.lifecycle.html) | [svg](docs/architecture/runtime-lifecycle.lifecycle.svg) | Process states: boot → wire → serve → readyz → request flow, with the drain loop |

## Layout

```
BeautifulRust/
├── .claude-plugin/
│   ├── plugin.json         Claude Code plugin manifest
│   └── marketplace.json    lets this repo act as its own marketplace
├── .agents/plugins/
│   └── marketplace.json    the same, for Codex
├── plugin.json             Codex and ChatGPT plugin manifest
├── assets/icon.png         plugin icon for Codex and ChatGPT
├── skills/
│   ├── rust-best-practices/   writing skill
│   │   ├── SKILL.md
│   │   ├── references/        one digest per source, plus bevy.md
│   │   └── evals/
│   ├── rust-review/           review skill
│   │   ├── SKILL.md
│   │   └── evals/
│   └── rust-port/             porting skill
│       ├── SKILL.md
│       └── evals/             a C module and a Python module to port
├── lints/
│   ├── lints.toml             [lints] block for Cargo.toml
│   ├── clippy.toml            clippy thresholds
│   └── check/                 one deliberate violation per lint
├── scripts/
│   ├── check-skill.py         validates skills, evals, and manifests
│   ├── check-lints.sh         proves every lint in the table fires
│   ├── check-examples.py      compiles every Rust example in the docs
│   ├── examples.json          context that lets fragment examples compile
│   ├── package-openai-plugin.py   builds the ChatGPT / Codex directory ZIP
│   └── build-mcp-data.py      builds the MCP server's search index and lint catalog
├── mcp/                       MCP server (Vercel Function) at mcp.beautiful-rust.dev
├── benchmarks/
│   └── cross-agent-2026-10/   Claude Code vs Codex, with and without the skills
├── docs/
│   └── architecture/          eight Archify diagrams (C4, slices, auth,
│                              outbox, dataflow, lifecycle) + an index
├── examples/
│   └── review-inventory.md    a real review report
├── CHANGELOG.md
├── CONTRIBUTING.md
├── PRIVACY.md
└── README.md
```

## Testing the skills

`skills/rust-best-practices/evals/` holds four test cases in the layout `claude plugin eval`
reads: a library API design task, an application CLI task, and a refactor-this-module task
with an input file. Each case has the prompt, a description of a good result, and one
assertion per file under `graders/`. Run them with and without the skill from the skill
directory:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

`skills/rust-review/evals/` holds a review case for the same messy module and one for a
Bevy plugin with two ECS bugs planted, and `skills/rust-port/evals/` holds a C module and
a Python module to port, each with its original test suite. The writing skill also has a
Bevy case that adds a feature to a working plugin. Run them the same way from each
skill's directory.

These are real model runs and are billed.

**Across agents.** The [October 2026 benchmark](benchmarks/cross-agent-2026-10/README.md)
ran all eight cases on Claude Code and OpenAI's Codex CLI, with and without the skills,
and graded the results blind:

| | No skills | Skills |
| --- | --- | --- |
| Claude Code (Opus 5.5) | 72/85 (85%) | 80/85 (94%) |
| Codex CLI (default model) | 53/85 (62%) | 76/85 (89%) |

The skills helped Codex more than Claude, and helped reviews most. They hurt in one case:
Claude did worse on the Bevy feature task with them. The benchmark page has the details,
the method, and the caveats. Notably, it was one run per configuration, graded by a
Claude model.

## Updating

Edit the skill, bump `version` in both `.claude-plugin/plugin.json` and `plugin.json`
(the checker fails if they differ), commit, and push. Claude Code plugin users pick up the
new version with:

```bash
claude plugin update beautiful-rust
```

Codex users refresh the marketplace with:

```bash
codex plugin marketplace upgrade beautiful-rust
```

Anyone who copied the folder or used an installer re-runs the install command. Record
each release in [CHANGELOG.md](CHANGELOG.md).

Validate before pushing. `python3 scripts/check-skill.py` checks skill
frontmatter, links, eval cases, and plugin manifests. Pass `--json` for
machine-readable output. `python3 scripts/check-examples.py` compiles every Rust
block in the skills, reference digests, README, and examples with `cargo check`.

```bash
python3 scripts/check-skill.py
python3 scripts/check-examples.py
claude plugin validate .
```

To publish a release to the ChatGPT / Codex Plugins Directory, update `release_notes` in
`plugin.json`, then build the upload:

```bash
python3 scripts/package-openai-plugin.py
```

This writes `dist/beautiful-rust-<version>.zip` with the manifest, the skills and their
references, the icon, the license, and the privacy policy, but not the eval cases. Upload
it at [platform.openai.com/plugins](https://platform.openai.com/plugins) from a verified
developer account, as described in OpenAI's
[submission guide](https://developers.openai.com/plugins/deploy/submission).

## Contributing

Issues and pull requests are welcome. Every rule needs a published source; see
[CONTRIBUTING.md](CONTRIBUTING.md) for how to propose a rule, report a review false
positive, or add an eval case.

## Sources and attribution

The guidance in this skill is a synthesis. The five digests in
`skills/rust-best-practices/references/` are paraphrased summaries written for this
project; they restate each source's advice in condensed form and link back to the
original. Read the originals for the full reasoning.

| Source | Author | License |
|---|---|---|
| [Google Rust Style Guide](https://google.github.io/styleguide/rustguide.html) | Google | CC BY 3.0 |
| [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) | The Rust Project | MIT or Apache-2.0 |
| [Effective Rust](https://www.lurklurk.org/effective-rust/) | David Drysdale, published by O'Reilly | CC BY-NC-ND 4.0 (online edition) |
| [Rust Design Patterns](https://rust-unofficial.github.io/patterns/) | rust-unofficial contributors | MPL-2.0 |
| [Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/) | Microsoft | MIT |

The skill text, the digests, the banner, and the generator script in this repository
are MIT licensed (see [LICENSE](LICENSE)). The crab is a crab, not the Rust mascot.

## Siblings

Beautiful Rust is part of the Beautiful series for the facta playbooks, the
21 implementations of [ai-coding-playbook](https://github.com/Facta-Dev/ai-coding-playbook):
[beautiful-android](https://github.com/Facta-Dev/beautiful-android),
[beautiful-cli](https://github.com/Facta-Dev/beautiful-cli),
[beautiful-cli-rust](https://github.com/Facta-Dev/beautiful-cli-rust),
[beautiful-desktop-gpui](https://github.com/Facta-Dev/beautiful-desktop-gpui),
[beautiful-devops](https://github.com/Facta-Dev/beautiful-devops),
[beautiful-devops-cli](https://github.com/Facta-Dev/beautiful-devops-cli),
[beautiful-devops-extension](https://github.com/Facta-Dev/beautiful-devops-extension),
[beautiful-devops-frontend](https://github.com/Facta-Dev/beautiful-devops-frontend),
[beautiful-devops-mobile](https://github.com/Facta-Dev/beautiful-devops-mobile),
[beautiful-electron](https://github.com/Facta-Dev/beautiful-electron),
[beautiful-extension](https://github.com/Facta-Dev/beautiful-extension),
[beautiful-go](https://github.com/Facta-Dev/beautiful-go),
[beautiful-ios](https://github.com/Facta-Dev/beautiful-ios),
[beautiful-j2ee](https://github.com/Facta-Dev/beautiful-j2ee),
[beautiful-mcp](https://github.com/Facta-Dev/beautiful-mcp),
[beautiful-nodejs](https://github.com/Facta-Dev/beautiful-nodejs),
[beautiful-python](https://github.com/Facta-Dev/beautiful-python),
[beautiful-qt](https://github.com/Facta-Dev/beautiful-qt),
[beautiful-react](https://github.com/Facta-Dev/beautiful-react),
[beautiful-react-native](https://github.com/Facta-Dev/beautiful-react-native).

The playbook is the normative 1 in the 1:n series; this repository is one of the
21 implementations, and every sibling ships the same three-skill shape.

## License

MIT. See [LICENSE](LICENSE).
