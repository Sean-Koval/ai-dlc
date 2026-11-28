# Project documentation ownership and navigation

Understand what ai-dlc's documentation tools own, what they check, and where
specifications, private notes and team pages stay.

ai-dlc organizes references to canonical documents. It does not own a second copy
of specifications, a private-note mirror, or a Confluence synchronization engine.
The maintained reusable instructions are the
[project documentation guide](https://github.com/Sean-Koval/ai-dlc/blob/main/project-templates/project/docs/documentation-guide.md),
which ships into adopted repositories and owns setup, catalog examples and the
upkeep workflow.

The five pillars are navigation questions. What is the system, why were
decisions made, what behavior is required, how is it operated, and where are
the reference details? Existing project layouts answer them without relocation.
OpenSpec owns formal behavior and change artifacts. Repository `docs/` owns durable
architecture, decisions and operational material. A project index and optional
catalog identify canonical paths, ownership, lifecycle and source provenance.

The catalog is `docs/catalog.toml` plus one fragment per later document in
`docs/catalog.d/`, so two pull requests that each add a page don't conflict. A
fragment entry may name its `nav` section and `title`. `scripts/site_config.py`
then adds the page to the site's navigation in `site.yml`.

`docs check` exposes deterministic gaps for review: unknown ownership/review,
missing paths, limited local Markdown-link checks, uncatalogued files and exact
content duplicates. It does not certify accuracy or automatically consolidate
content. Review dates represent an actual review, not filesystem timestamps.
OpenSpec remains responsible for its own artifact lifecycle.

Decision records in `docs/decisions/` carry the knowledge-record frontmatter of
[`contracts/knowledge-record.schema.json`](https://github.com/Sean-Koval/ai-dlc/blob/main/contracts/knowledge-record.schema.json)
(`type: decision`, `status`, optional `checks:`). `docs check` validates that
frontmatter when present and reports records without it as information. It
fails when an accepted record's body differs from the committed version unless
the record moves to `superseded`.

`checks:` entries use flightdeck's `flightdeck.spec/v1` grammar; ai-dlc checks
their shape (unique `id`, one `assert` operator, `scope` and `severity` values)
and never evaluates them. The two-person rule for loosening a check is branch
protection and CODEOWNERS, not ai-dlc code. The adopted-project convention is
the template's
[decisions README](https://github.com/Sean-Koval/ai-dlc/blob/main/project-templates/project/docs/decisions/README.md).

An Obsidian portal is a machine-local Markdown note linking to canonical repository
files. It copies no document body and does not mount repository files as editable
notes inside the main vault. Personal note operations retain their original vault
boundary. Existing project directory links are preserved for manual inspection.
No direct Obsidian client qualification is claimed by filesystem tests.

Existing team pages remain authoritative in Confluence; relevant page links and
on-demand reads provide context. Later, an explicitly selected repository-authored
team guide can have a publication binding with source digest, target identity and
expected remote version. Team edits require reconciliation. Reuse the custom
Confluence MCP after inspecting its interface. See
[local and shared knowledge](local-and-shared-knowledge.md) for that workflow.

The formal requirements and repair rationale are in the
[OpenSpec change](https://github.com/Sean-Koval/ai-dlc/tree/main/openspec/changes/archive/2026-09-10-obsidian-vault-linking).

## Evidence and private-workspace extensions

The approved documentation program adds Git impact inspection, explicit
content-bound dispositions, scoped harness review packets and citation validation.
Work records are validated by the `work-records` check and are not documentation
evidence unless explicitly mapped in the catalog. These services coordinate
review; they cannot infer semantic accuracy.

A linked Obsidian workspace adds personal navigation and templates while
canonical document bodies remain in Git. SDK workflow bundles may carry declared
references and exact version applicability, preserving pinned ownership and
independent company authority.

The reusable documentation guide linked above owns commands and editorial process.
Formal behavior remains in the corresponding OpenSpec changes; verified execution
and remaining live qualification are recorded in
[documentation workflow verification](https://github.com/Sean-Koval/ai-dlc/blob/main/docs/verification/documentation-workflow.md).

## Next

<div class="af-next" markdown>

- [Local and shared knowledge](local-and-shared-knowledge.md) Where private notes,
  records and wiki pages live, and which one is the source of truth.
- [Workflow tool map](../workflows/tool-map.md) The command, MCP tool or skill
  that each stage of the development workflow uses.

</div>
