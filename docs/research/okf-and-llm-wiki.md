# Research: Open Knowledge Format (OKF) and the Karpathy LLM-wiki pattern

Issue: nakulbhuwalka/okf_knowledge#2. Researched 2026-12-02. Facts and open uncertainties only, no recommendation.

## Primary sources used

| Short name | Source | Notes |
| --- | --- | --- |
| **Gist** | https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f (raw text fetched) | Karpathy's "LLM Wiki" idea file. Authored by Karpathy per the gist URL. |
| **SPEC** | https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md (raw fetched) | OKF v0.3 specification, normative. |
| **README** | https://github.com/open-knowledge-format/open-knowledge-format (README.md) | Repo overview, reference agent, skills. |
| **Skills** | `skills/okf-generate/SKILL.md`, `skills/okf-consume/SKILL.md` in the same repo | Agent instructions for producing and consuming bundles. |
| **Blog** | https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3 | Google Cloud blog, 2026-11-19, by Sam McVeety and Amir Hormati (Google Cloud). |
| Repo metadata | GitHub API for the repo | License Apache-2.0 (spdx_id); last push 2026-11-18 at fetch time. |

Secondary write-ups (Taskade, DEV, heise, deepwiki, etc.) were seen in search results and deliberately not relied on.

## 1. Karpathy's LLM-wiki pattern

**What it is.** An "idea file", explicitly abstract and "designed to be copy pasted to your own LLM Agent". It is a pattern, not a spec: "The exact directory structure, the schema conventions, the page formats, the tooling ... will depend on your domain" (Gist, "Note"). It has no version, schema or validator.

**Core idea.** Contrast with RAG: instead of re-deriving answers from raw documents at query time, the LLM "incrementally builds and maintains a persistent wiki", a "structured, interlinked collection of markdown files" between the human and the raw sources. New sources are integrated into existing pages, including "noting where new data contradicts old claims" (Gist, "The core idea").

**Three layers** (Gist, "Architecture"):
1. Raw sources: immutable; the LLM reads but never modifies them; "your source of truth".
2. The wiki: a directory of LLM-generated markdown (summaries, entity pages, concept pages, comparisons, overview, synthesis). The LLM owns it entirely.
3. The schema: a document such as CLAUDE.md or AGENTS.md describing structure, conventions and workflows. Co-evolved by human and LLM.

**Operations** (Gist, "Operations"):
- Ingest: read source, discuss takeaways, write a summary page, update the index, update relevant entity/concept pages (one source "might touch 10-15 wiki pages"), append to the log. Author prefers one source at a time with human involvement; batch ingest is an option.
- Query: search pages, synthesize an answer with citations; good answers "can be filed back into the wiki as new pages".
- Lint: periodic health check for contradictions, stale claims superseded by newer sources, orphan pages, concepts lacking a page, missing cross-references, data gaps.

**Special files** (Gist, "Indexing and logging"):
- `index.md`: content-oriented catalog; each page with a link, one-line summary, optional metadata (date, source count), grouped by category; updated on every ingest; read first at query time; said to work "at moderate scale (~100 sources, ~hundreds of pages)".
- `log.md`: append-only chronological record; suggested entry prefix `## [2026-04-02] ingest | Article Title` so it is greppable (`grep "^## \[" log.md | tail -5`).

**Linking and metadata.** The gist says "cross-references" and "interlinked" but prescribes no link syntax. It mentions Obsidian (graph view) and says that if the LLM adds YAML frontmatter (tags, dates, source counts), Dataview can query it. Frontmatter is optional and its fields are unspecified.

**Tooling named** (all optional): Obsidian, Obsidian Web Clipper, Marp, Dataview, qmd (https://github.com/tobi/qmd, local hybrid BM25/vector search with CLI and MCP server), plain git ("The wiki is just a git repo of markdown files").

**Implications (as stated or directly implied by the Gist):**
- Provenance: raw sources are immutable and are the source of truth; query answers carry citations; ingest writes a per-source summary page. No per-claim provenance format is defined. Git history is mentioned as a by-product.
- Conflict handling: contradictions are flagged at ingest and surfaced by lint; no resolution rule or precedence is given. Resolution is by human guidance and LLM judgment.
- Incremental updates: central. Each ingest updates existing pages in place; index and log are updated each time; the author favours human review per ingest.

## 2. OKF (Open Knowledge Format)

**What it is.** An open format spec for "knowledge: the metadata, context, and curated insight about data and systems", "a directory of Markdown files with YAML frontmatter" with "no schema registry, no central authority, and no required tools" (SPEC intro). Current version is **0.3**. Pre-1.0 minor versions may contain breaking changes (SPEC section 12). Stewarded by Google Cloud authors (Blog); the repo was moved from the GoogleCloudPlatform GitHub org to a standalone `open-knowledge-format` org per the Blog. Apache-2.0 per GitHub API metadata. README calls the repo's agent and visualizer proofs of concept; "the format itself is the contribution".

**Name caveat.** "OKF" is also an unrelated abbreviation elsewhere; this note covers only the Google-originated Open Knowledge Format found at the repo above. Whether the issue's author means this one is an assumption (see uncertainties).

**Structure** (SPEC sections 2-3):
- Knowledge Bundle: a directory tree, the unit of distribution (git repo recommended, tarball, or subdirectory).
- Concept: one `.md` file with frontmatter containing a non-empty `type`. Concept ID is the file path minus `.md`.
- Reserved filenames `index.md` and `log.md` at any level; never concepts.
- A `.md` file without `type` frontmatter is not a concept (so README.md, AGENTS.md, SKILL.md may coexist). Non-`.md` files are assets. Dot-files/dirs are not part of the bundle.
- `references/` is a conventional, non-required location for copies of external material, run instructions, and code.
- Directory layout is otherwise producer's choice.

**Frontmatter** (SPEC section 4.1): only `type` is required. Optional `title`, `description`, `resource` (canonical URI of the underlying asset), `tags`. Unknown keys must be accepted and preserved; own keys should be named `x-<producer>-<name>`; future versions will not define `x-` keys. YAML 1.2 core schema, no duplicate keys, no custom tags.

**Body** (section 4.2): CommonMark with GFM tables and `[^label]` footnotes. Conventional headings `# Schema`, `# Examples`, `# Computation`; none required.

**Links** (section 6): standard Markdown links only (`[[wikilinks]]` are explicitly not links). A link is an untyped directed relationship; meaning comes from surrounding text. Targets resolve: URI scheme means absolute URL; leading `/` means bundle root; otherwise relative to the containing file. Broken links must be accepted ("knowledge that nobody has written yet"). Path fields (`resource`, `sources[].resource`, `superseded_by`, etc.) that resolve to concepts are also graph edges. Typed relationships are explicitly deferred (section 12.2).

**Index and log** (sections 8-9): `index.md` lists directory contents with `* [Title](url) - description` entries under headings, for progressive disclosure; may be auto-generated; the bundle-root one may carry `okf_version`, `title`, `description`, `license` and must be preserved on regeneration. `log.md` has no frontmatter; entries grouped under `## YYYY-MM-DD` headings, newest first, bold verbs like **Update**/**Creation** by convention.

**Provenance, trust, lifecycle** (section 5), all optional:
- `sources`: list of entries with required `resource` (followable artifact or a non-followable scope descriptor), optional `id`, `title`, and credibility signals `author`, `usage_count`, `last_modified`; `usage_window` sibling. OKF records signals, not a credibility score. Per-claim attribution via footnote labels equal to `sources[].id`.
- `generated: {by, at}`: how/when the content was last meaningfully changed (`at` not bumped by trivial edits).
- `verified`: list of `{by, at}` events. A verification is current only if `at` >= `generated.at`. Trust tier is computed by the consumer: unverified, machine-confirmed, or human-reviewed (only a current `human:` actor event gives the last). So an agent rewrite after human review drops the concept's tier.
- Actors: `<producer>/<version>` or `<scheme>:<id>` with `human:`, `team:`, `process:`.
- `status` (draft | stable | deprecated; absent means stable; unknown values are not stable), `superseded_by`, `stale_after` (absolute instant; stale means "check again", not "false").
- Attested Computation concepts (section 10): `runtime`, `parameters`, `executor`, `attester`; consumers must not show a value as attested without `runtime` and `attester`. The runtime protocol is deferred.

**Conformance** (section 11): a bundle conforms if frontmatter parses as YAML mappings and `index.md`/`log.md` follow sections 8-9. Consumers must not reject for missing optional fields, unknown types or keys, broken links, or missing indexes.

**Tooling** (README, Skills):
- Reference agent (Python, uses BigQuery and Gemini) producing bundles from datasets plus a web crawl pass; `visualize` subcommand producing a self-contained HTML graph viewer (Cytoscape.js).
- Agent Skills `okf-generate` (write/update/migrate/validate, with `scripts/validate.py`) and `okf-consume` (answer from a bundle and report trust tier, freshness, attestation); installable as plugins for Claude Code, Codex CLI, Antigravity.
- Sample bundles in `bundles/` (GA4, Stack Overflow, Bitcoin, Acme Retail). Use-case guides under `usecases/` layered on the core spec.
- Third-party libraries exist (seen in search: Rust, Go, Python packages) but were not verified against primary sources and are not relied on.

**Implications (OKF):**
- Provenance: first-class and structured (`sources`, footnote attribution, `generated`, `verified`, actors).
- Conflict handling: the spec itself defines no conflict-resolution rule. The `okf-consume` skill (non-normative, agent guidance) gives a precedence order when two concepts disagree: (1) current status (`stable`/`draft`), (2) higher trust tier, (3) not stale, (4) later `generated.at`; and says to tell the user about the conflict and the choice. Spec-level tools: `status: deprecated` + `superseded_by`.
- Incremental updates: spec says a producer modifying a file should not re-serialize unchanged values and must keep unknown keys; `okf-generate` says to change only what sources support, bump `generated.at` only for a change in meaning, keep `verified` history, and that a meaning change needs new verification. `log.md` and git record history. Moving a concept: leave a deprecated stub at the old path with `superseded_by`.

## 3. Comparison points (facts only)

| Aspect | LLM-wiki gist | OKF v0.3 |
| --- | --- | --- |
| Nature | Informal pattern / idea file | Versioned spec (0.3) with conformance rules |
| Layers | raw sources, wiki, schema file | bundle of concept files; raw-source layer not defined (sources referenced via `sources`/`references/`) |
| Files | `index.md`, `log.md`, free-form pages | `index.md`, `log.md` (both with specified formats), concept files with `type` |
| Frontmatter | optional, unspecified | `type` required; defined optional provenance/trust/lifecycle families |
| Links | unspecified (Obsidian context) | standard Markdown links only; untyped |
| Log format | suggested `## [date] op | title`, append-only | `## YYYY-MM-DD` groups, newest first |
| Index | catalog w/ one-line summaries | directory-level listings with descriptions, optional |
| Conflicts | flagged at ingest, found by lint | no spec rule; consumer-skill precedence order |
| Who writes | LLM owns the wiki | humans, agents, or pipelines |
| Scope | personal knowledge/research etc. | primarily catalog knowledge about data and systems, but format is domain-neutral |

Similarity worth noting: both use `index.md` and `log.md` in markdown directories, git, and Obsidian-compatible tooling. Neither primary source cites the other (the Blog and README were checked for "Karpathy" and "wiki"; no mention found in the Blog; in the SPEC the only "wiki" hits were example URLs).

## 4. Open uncertainties

- **Gist date and edit history** not verified from the primary source (GitHub API call returned nothing). A search summary said 2026-04-04; treat as unconfirmed. Gist text may have been edited after fetch date.
- **Relationship between the two** is not stated in either primary source. Any lineage from the gist to OKF's `index.md`/`log.md` is an inference only.
- **Which "OKF"** the issue intends is assumed to be the Google-originated Open Knowledge Format.
- **OKF is pre-1.0** and has had breaking changes between 0.1, 0.2 and 0.3; v0.3 is dated by the Blog at 2026-11-19, and the repo had a push on 2026-11-18 at fetch time; it may have moved since.
- The old GoogleCloudPlatform SPEC.md URL still resolves with older content; the Blog still links the old path. Use the `open-knowledge-format` org.
- The skills' conflict order is guidance for agents, not normative spec text.
- The Attested Computation runtime protocol, typed relationships, source drift signals and a `refuted` verification state are explicitly deferred (SPEC section 12.2).
- The gist's claim that index-only navigation works to "~100 sources, ~hundreds of pages" is the author's experience, not measured.
- Did not read OKF `usecases/`, `connectors/`, `src/` code, or sample bundles in detail, nor the v0.1/v0.2 history beyond SPEC's change notes.
