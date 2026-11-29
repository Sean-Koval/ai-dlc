# Portable profile and machine enrollment

Enroll a machine from a private, pinned profile, subscribe it to team sources,
and compare its setup with a teammate's.

Keep a personal `ai-dlc-profile.toml` in a separate private Git repository and
pin the revision enrolled on each machine.

## Who owns what

- The profile owns portable modules, logical credential requirements and agent
  preferences.
- The project repository owns shared policy and durable docs.
- Each machine independently owns its binding: paths, account selection and
  environment-variable names.
- Credential values belong only to a password manager, keychain or process
  environment.

Local enrollment commands:

| Command | Purpose |
| --- | --- |
| `ai-dlc machine status` | Inspect |
| `ai-dlc machine plan` | Preview |
| `ai-dlc machine apply` | Reconcile |
| `ai-dlc machine sync` | Update |
| `ai-dlc machine doctor` | Diagnose |

Obsidian portals link an explicitly selected existing vault. Provider discovery
and onboarding use the selected adapter; offline readiness is not live
qualification.

## Readiness and onboarding

### Check readiness offline

Inspect the selected component requirements offline:

```sh
ai-dlc project readiness --root PATH
```

Its JSON separates tool availability, provider configuration, credential
presence, harness guidance and provider health, with a next action for each gap.

- Exit 0 means all required offline checks are ready.
- Missing, blocked or unverified required checks return 1.

Tools are located on the current environment's PATH without execution.
Credentials are checked only in that environment; secret files are never
loaded. Provider health stays informational and unverified, and `qualification`
is always `not-assessed`.

### Onboard a target

Machine enrollment is optional for consumer onboarding. A self-contained target
with project-owned client configuration and checks can start with:

```sh
ai-dlc project onboard --root /absolute/path/to/target
```

A fresh target must also supply one or more repeated `--agent-client`
selections. Select enrollment only when portable profile or machine-owned
settings are needed; then provide `--source`, `--ref`, `--profile-id` and
`--machine-id` together.

The planner reads verified local enrollment metadata when it matches. It never:

- calls enrollment preview
- fetches a source
- repairs a cache
- creates a machine file

Its recommended enrollment preview can populate an inactive cache; the separate
`--apply` command activates reviewed state.

On Linux, native machine provisioning is bounded to Ubuntu 24.04 and 26.04.
Another release blocks those machine actions without making project-only Linux
onboarding unsupported.

## Repair the shell and the alias

### `ai-dlc` is missing or the wrong version

When `ai-dlc` is missing, reports an unexpected version, or works only in new
terminals, run:

```sh
ai-dlc project workspace-check --root PATH
```

It separates the executable PATH selects from the ai-dlc-owned shell activation.
If no `ai-dlc` is on PATH, run the same check through the bootstrap's published
alias by its full path, by default `~/.local/share/ai-dlc/bootstrap/bin/ai-dlc`.

- `configured-for-next-shell` needs only a new terminal or sourcing the shell
  file.
- Missing activation includes a copy-pasteable PATH command for bash, zsh or
  fish.

Preview permanent repair with `ai-dlc project workspace-init --shell`; add
`--apply` to write only the owned section. Authored content and other owned
lines are preserved; symlinked, unreadable, non-regular files and edited owned
sections are refused.

### mise is missing from PATH

When mise is missing from PATH, project checks use the executable in the
bootstrap bin directory and emit one stderr note. Checks never install tools,
and the receipt's environment digest is independent of this fallback. When
neither location supplies mise, the command refuses before running checks or
writing a receipt. Rerun the bootstrap if its bin directory is absent.

### Which checkout the alias runs

The shared `ai-dlc` and `ai-dlc-cli` aliases are one machine-wide selection.
Source bootstrap prepares a separate environment per checkout and leaves an
existing working alias alone. Bootstrapping a linked worktree therefore does not
change the `ai-dlc` other shells use; the aliases are published only with
`--publish-aliases` or when no working alias exists.

Bootstrap output names the checkout the alias runs and the executable for the
current checkout. When the alias belongs to another checkout,
`project workspace-check` reports that checkout under activation.

## Render project guidance

`ai-dlc agents render --apply --root PATH` delivers the project-owned provider
and tool index in `AGENTS.md`, which Claude Code receives through its managed
`CLAUDE.md` import. Packaged instructions are owned copies in
`.ai-dlc/providers/`; custom component instructions remain linked project files.
Edited or authored copies are preserved through the existing conflict rules.

A provider selected only in a personal profile can have a missing-delivery gap:
declare the intended shared provider in `ai-dlc.toml` before rendering.
Rendering does not promote private configuration automatically, and the index
does not establish new provider or client support.

Rendering refuses any
managed removal that would leave selected instructions with a dangling link,
including deselected skills in either client directory. Move those instructions
to a project-owned path and update the manifest first.

Setup plan/apply with `--root` adds selected project component requirements to
machine provisioning. Global MCP settings continue to use the personal profile
and machine configuration; project server lists remain scoped to the project.
Root and machine doctor keep their enrollment and readiness decisions and add
these offline diagnostics under `project_readiness`.

## Compare selected environments

Use the reviewed source executable for these commands; historical v0.4.0 release
assets do not include the report interface. Export a selected project's local
environment facts, then compare two explicitly supplied reports:

```sh
ai-dlc machine status --root /absolute/path/to/project --export teammate-a.json
ai-dlc machine status --compare teammate-a.json teammate-b.json
```

Export requires an existing destination folder and refuses an existing file or
link; `--export -` writes JSON to stdout.

### Exit codes

| Command | Exit | Meaning |
| --- | --- | --- |
| Export | 0 | A valid report was produced, including any unknowns |
| Compare | 0 | Complete required identity coverage with no blocking difference |
| Compare | 1 | Blocking drift or incomplete required evidence |
| Compare | 2 | An invalid request or report |

Comparison reads only the two files and performs no local inspection, repair or
provider call.

### Version probes

Default collection is local and does not execute tools. Add `--probe-versions`
to export only when local executable version observations are wanted. This runs
fixed built-in version commands with bounded time and output and a minimal child
environment. It does not authorize arbitrary configured recipes, health checks
or model sessions.

A local PATH executable can itself be a wrapper, so this option is permission
to invoke it, not a sandbox. On Windows, batch wrappers such as `.cmd` and
`.bat` are not launched.

### Doctor's report projection

Both CLI doctor entry points offer the same offline report projection:

```sh
ai-dlc doctor --root /absolute/path/to/project --effective-environment
ai-dlc machine doctor --root /absolute/path/to/project --effective-environment
```

These modes bypass ordinary health inspection. They reject `--target` and
`--machine` overrides, and version probes require `--probe-versions` explicitly.
Status comparison cannot be combined with root, export or version probes.

### What a report holds

Reports compare permitted:

- tool, provider and client selections
- version constraints
- source pins
- managed guidance observations

They exclude:

- private paths
- accounts
- environment-variable values
- raw commands
- URLs
- global client configuration

Excluded content is not secretly included through a hash.

### What a report proves

Profile and source checksums and engine version labels alone do not establish
safe content or exact engine identity. An otherwise useful report can therefore
remain incomplete. Known drift is still reported independently of missing
evidence.

The configuration identity describes the permitted desired fields; the
observation identity also binds known engine, platform, version and guidance
observations. Timestamps, credential presence and evidence-derived
authentication do not change those identities. Matching incomplete digests
cannot establish equivalence.

Reports are unsigned facts, not authentication of
the exporting machine. Follow the reported enrollment, render or check route for
each finding and review changes through the owning operation's normal preview.

## Enroll a private profile

A preview can materialize an inactive cache, but it does not change active
enrollment, client configuration or package state. Repeat the same command with
`--apply` to activate it:

```sh
ai-dlc machine enroll SOURCE --profile-id example-development --machine-id MACHINE_A --ref IMMUTABLE_REF_OR_TAG
ai-dlc machine enroll SOURCE --profile-id example-development --machine-id MACHINE_A --ref IMMUTABLE_REF_OR_TAG --apply
```

The lock always records the exact resolved commit.

- An immutable advertised tag or ref gives cross-machine reproducibility, and
  `ai-dlc machine sync` is idempotent for it. To move from one immutable tag to
  another, reenroll with the new ref.
- A movable advertised branch instead lets `ai-dlc machine sync` preview a
  candidate and `ai-dlc machine sync --apply` activate it after validation.

Enroll a second machine with the same advertised ref and a different machine
ID; its local binding remains independent.

## Project guidance follows selected capabilities

Shared and native guidance follows the project's selected provider roles. Local
projects keep configuration, durable documentation and required checks without
instructions to use unavailable trackers or finish commands. OpenSpec archive
instructions require the OpenSpec runtime provider; a custom specification
provider retains its own linked instructions. Removing prose never relaxes
configured checks or runtime completion gates.

For one repository, start with its existing tools and a small `agents.skills`
selection. A separate personal profile or team-source repository is useful when
sharing practices across projects, but is not needed merely to adopt local checks.

## Team sources

A personal profile can subscribe to reviewed team repositories without installing
or running their contents. Add subscriptions to the private profile, then enroll
it as usual. Source definitions cannot be set by project or machine layers:

```toml
[[sources]]
id = "engineering"
git = "https://example.com/team/practices.git"
ref = "main"
roles = []
tags = ["review"]
# layout = "teamai" # default: "ai-dlc"
```

Each source has an exact commit and content digest in the machine enrollment
lock. Rendering verifies this cache offline.

1. `ai-dlc machine sync` fetches and validates candidates but only previews
   them.
2. `ai-dlc machine sync --apply` activates them after machine reconciliation
   succeeds.
3. `ai-dlc agents render --apply --root PATH` delivers the selected source
   revision to a project.

Session-start checks advertised refs within a three-second total budget and only
reports `team source <id> has a newer revision; run \`ai-dlc machine sync\``. It
never fetches source contents, changes locks or writes client configuration.
Offline status and rendering do not inspect remote refs.

### Roles, tags and selection

A machine binding may add the person's roles with a top-level
`roles = ["developer"]` string list. This is distinct from the profile and
project `[roles]` table selecting providers; machine roles never replace that
table. Role, namespace and tag identifiers may contain lowercase letters,
digits, hyphens and underscores (for example `hai_dev`).

Source `roles` and machine roles are combined, while source `tags` select tag
subscriptions. Items without selectors are universal; other items require any
matching role or tag. Validation applies to every item before filtering, so an
unselected item cannot hide unsafe content. Unenrollment or role deselection
removes only previously owned source outputs on the next render.

Source skill names cannot collide with shipped or selected bundled skills,
other source skills, or authored client skills. Even an identical authored file
remains unowned, and edited owned outputs are preserved through refusal.

Source rules appear in AGENTS.md's owned section, and skills also appear in
selected client skill files. Shared guidance indexes each selected team skill by
name, source, bounded description and links to its complete native skill files;
rules remain inline. Read an applicable skill's linked file before using it.

Codex and Antigravity share `.agents/skills`; Claude uses `.claude/skills`. When
no client is rendered, full skill bodies remain inline.

An ordinary render upgrades intact generated sections to this index without
changing source locks or skill bytes. Edited owned sections and authored
conflicts still refuse. Narrow role and tag subscriptions and `agents.skills`
keep selection relevant; measured guidance bytes are not evidence of model
token savings.

### Native source layout

The native layout contains `manifest.toml`, `skills/<name>/SKILL.md`,
`rules/<name>.md`, and optional `mcp/servers.toml` and `hooks/hooks.toml`.
Every exported item is listed in the manifest; other files are refused:

```toml
schema = 1

[[items]]
kind = "skill"
name = "team-review"
path = "skills/team-review/SKILL.md"
roles = ["developer"]
tags = ["review"]

[[items]]
kind = "rule"
name = "review"
path = "rules/review.md"

[[items]]
kind = "mcp"
name = "team-tools"
path = "mcp/servers.toml"

[[items]]
kind = "hook"
name = "session-context"
path = "hooks/hooks.toml"
```

`mcp/servers.toml` declares `[[servers]]` entries with `id`, `command` and
optional `args = ["serve"]`. Commands are portable executable names; ai-dlc
imports the configuration without executing the command. URLs, headers,
environment values, credential arguments and machine paths are refused.

Hook content is only `features = ["session-context"]` or the existing
`bound-push` and `stop-reminder` features; arbitrary shell hooks are refused.
The selected client's configured version must be at least the client's hook
floor (`claude-code` 2.1.0, `codex` 0.151.0); an unset version is accepted with
a warning.

Machine provisioning pins `claude-code` 2.1.296 and `codex` 0.162.1,
copied from hangar's harness lock, and does not upgrade an existing install.

A source may select `bound-push`, but cannot supply its policy:
`agents.bound_push_policy` belongs only in the project's shared `ai-dlc.toml`.
Omission preserves strict `all-branches`; an explicit project choice of
`tracked-branches` permits the
[bounded record-free publication path](../development-workflow.md#when-a-work-record-is-needed).

All source paths must be regular UTF-8 files without symlinks or execute bits.
Limits are:

- 2 MiB per file
- 10 MiB in total
- 1,024 files
- 16 path segments
- 1 MiB per structured manifest

`env/` directories are refused, and credential diagnostics name the source path
without echoing values.

### teamai layout

Set `layout = "teamai"` to read an existing
[Tencent teamai repository](https://github.com/Tencent/teamai-cli). ai-dlc
imports:

- flat or namespaced skills
- flat rules
- `culture.md` as the `culture` rule
- `mcp/mcp.yaml`'s `servers` list with `name`, optional `transport: stdio`,
  `command` and `args`

It reads role and tag metadata from `teamai.yaml` when present, Markdown
frontmatter, and the upstream `manifest/roles.yaml` and `tags.yaml` maps.

ai-dlc applies the selection rule above rather than upstream's permissive
no-subscription fallback.

- Ignored with notes after safety validation: hooks, agents and docs.
- Refused: `env/`, embedded MCP token or environment values, YAML aliases and
  duplicate keys.

This is a deliberately limited source
reader: it does not install teamai, execute its hooks, import packages, write
back, or access its dashboards.
