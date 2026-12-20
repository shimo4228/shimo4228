# shimo4228 (hub repo)

This repo is a **hub**, not a source of truth. Its README aggregates the five independently-evolving practice lines — three agent-design lines (AKC / Contemplative Agent / AAP) and two cross-cutting lines (Authorship Strategy / Attention Not Self); the AI-facing surfaces (`llms.txt` / `llms-full.txt` / `graph.jsonld`) additionally carry the paper records and the full supporting-ecosystem inventory.

## Design rules for hub content

1. **No volatile state**. Do not put software versions, test counts, exact ADR/skill counts, or evolving skill-name enumerations here. Each line releases on its own cadence; replicating volatile state forces sync work and produces drift (e.g. `8 ADR ↔ 10 ADR` reversal between AKC and AAP). State queries → click-through to the line repo.

2. **Concept DOIs only**. All Zenodo links must use the **concept DOI** (parent record, always resolves to the latest version), never a version-specific DOI. Current concept DOIs:
   - AKC: `10.5281/zenodo.19200726`
   - Contemplative Agent: `10.5281/zenodo.19212118`
   - AAP: `10.5281/zenodo.19652013`
   - Authorship Strategy: `10.5281/zenodo.20263316`
   - Attention Not Self: `10.5281/zenodo.20262112`

3. **Describe what something *is*, not what state it's *in***. Stable architectural facts (`three-layer structure`, `six-phase loop`, `local 9B stack on Apple Silicon`, `prohibition-strength hierarchy`, `Four Business AI Quadrants`) are fine. Counts, versions, enumerations of churning sets are not.

4. **Ecosystem membership lives in the machine surfaces, not the README**. The human README carries the five lines and pointers; the canonical supporting-ecosystem inventory (satellite repos, datasets, writing/probe surfaces) is maintained in `llms.txt`, `llms-full.txt`, and `graph.jsonld`. Two deliberate exceptions, both owner decisions:
   - **`claude-harness`** (2026-08-08, revised 2026-10-06). As the living instance of value-layer harness engineering it is named in the README: as the "Then" pointer of the Start here rows and once in the Through-line paragraph, in both languages. The dedicated Through-line paragraph and the mermaid `artifact` node that the 2026-08-08 decision called for were removed on 2026-10-06 when the README was compressed to roughly half its length; the mermaid diagram itself is gone (the relationship map lives in `graph.jsonld` and the concept pages). Do not trim the two remaining mentions on design-rule grounds.
   - **Start here rows** (2026-10-06). After the Main project section, the README opens its routing with a two-column Start here table ("If you came from" | "Start with") whose three rows route a reader by where they came from; the Claude plugin directory row comes first (owner decision, 2026-10-06). A repo may appear there only if it is either listed in an external directory (today: Anthropic's Claude plugin directory, for `akc-cycle` and `harness-scope`) or observed as a human inflow path to the profile (today: `jev-skill-router` and `jev-research-pipeline`). One clause per repo, saying the same thing as the repo's About description; no versions, counts, or skill enumerations. The row label names the source, so the README does not restate the listing as a status claim (design rule 3). Remove a repo from its row when neither condition holds any more.
   - **Main project** (2026-12-20). `unwritten-textbook` is the author's main project (owner decision). Both READMEs carry a short "Main project" section just before Start here, one sentence saying the same thing as the repo's About description (README.ja uses the repo's own Japanese opening). It stays an `EcosystemRepo` in the machine surfaces, outside the five lines. Change or remove the section only when the owner names a different main project.
   Other ecosystem repos still get no README row. Add/remove an ecosystem entry across the three machine surfaces when a repo is added/retired — the README needs no per-repo row. Keep the README's "Machines" pointer truthful (it directs readers to those files for the full inventory).

## When *should* this hub be touched

- A **new structural concept** appears in a line (e.g. AAP added `Four Business AI Quadrants` — that earned a 1-句 mention).
- An **ecosystem repo** is added or retired — update `llms.txt`, `llms-full.txt`, and the `graph.jsonld` `EcosystemRepo` nodes (not a README row; the README only points to them).
- A repo becomes a **practitioner entry** (listed in an external directory, or observed as a human inflow path to the profile) — add its Start here row in both READMEs (design rule 4); remove the row when neither condition holds.
- A **new practice line** starts.
- A **paper is deposited** from a line as a standalone Zenodo record — add a membership row to the Papers section of `llms.txt` and `llms-full.txt`, and a `Paper` node in `graph.jsonld`. Concept DOI only; rows are never edited afterwards (paper records are immutable once deposited). **The two READMEs deliberately carry no Papers section (owner decision, 2026-08-17: keep the human hub short and avoid researcher framing) — do not re-add one.**
- The 3 concept DOIs themselves move (rare; only if a record is restructured on Zenodo).

Routine `vX.Y.Z` releases of any line should require **zero edits** here.

The `graph.jsonld` artifact follows the same triggers: a new `Concept`, `EcosystemRepo`, `ResearchLine`, or `Paper` adds the corresponding node and edges; nothing else does. `Paper` nodes attach to their line via schema.org `isPartOf` (no custom edge type). The schema has no fields for versions, counts, or enumerations of churning sets, so routine releases cannot leak into the graph even by accident.

`graph.jsonld` is a raw repo file, not structured data embedded in a served page — crawlers that read JSON-LD from HTML markup never see it there. A full copy is mirrored into a `<script type="application/ld+json">` block in `traffic/dashboard/index.html` (an already-indexable served page) via `scripts/sync_graph_jsonld_mirror.py`. Re-run that script after any `graph.jsonld` edit, before committing.

## Files in scope

- `README.md` / `README.ja.md` — human-facing hub
- `llms.txt` / `llms-full.txt` — AI-facing hub (Answer.AI llms.txt standard)
- `vocab.html` — dereference target for the `shimo:` vocabulary namespace (`…/vocab#Term`). Update only when a graph introduces a new class/property or a new hub-level `Concept` node; routine releases do not touch it. Its `<head>` JSON-LD block is a mirror of `vocab.jsonld` — **do not hand-edit the block**; edit `vocab.jsonld` and re-run `scripts/sync_vocab_jsonld_mirror.py`. Keep the human-readable table definitions and `vocab.jsonld` `rdfs:comment` values saying the same thing when either changes
- `vocab.jsonld` — canonical machine-readable layer of the vocabulary (RDFS + `schema:domainIncludes`/`rangeIncludes`; deliberately no OWL axioms). Served adjacent to the page (`…/vocab.jsonld`, referenced via `<link rel="alternate">`) because GitHub Pages cannot content-negotiate. Term `@id`s must match the `vocab.html` row anchors 1:1; definitions are induced from actual graph usage, not invented
- `CITATION.cff` — GitHub "Cite this repository" → ORCID federation. Points citations to the line concept DOIs; stable identity facts only
- `index.html` — entity landing page for the Pages site (Person/ProfilePage JSON-LD with `sameAs` federation, five-line membership list, pointers to concepts/vocab/dashboard). Stable identity facts and concept DOIs only; no volatile state, no essay prose (SEO role split: GitHub README = human navigational canonical, Pages = entity / technical-SEO surface)
- `concepts/` — generated concept-term landing pages (one per coined/distinctive term) + index. **Do not hand-edit** — edit `scripts/concepts_data.json` and re-run `scripts/build_concept_pages.py`. Definitions must stay faithful to the line glossaries (source of truth); adding/removing a term follows the same trigger as a graph `Concept` node
- `sitemap.xml` — generated by `scripts/build_concept_pages.py`; submitted to search consoles by hand. Since 2026-10-18 the domain-root `robots.txt` belongs to the personal site (`shimo4228/shimo4228.github.io`, served at the root of the same host): it allows all crawling and lists this sitemap too. Changes to crawling rules for the hub go there, not here
- `565d70d4e0464749a4c2984b43cfed7e.txt` — IndexNow key-verification file at the Pages root (filename = contents = the key), proving key ownership so IndexNow-aware engines (Bing / Yandex) accept update pings; hand-added, not generated by any script. Do not rename or delete — that revokes the key
- `traffic/` — auto-generated dashboard and data (daily traffic, referrers, `stars.jsonl`; `weekly/` pages from `scripts/weekly_summary.py`), do not hand-edit; `dashboard/index.html`'s `graph-jsonld-mirror` block is the one exception, regenerated by `scripts/sync_graph_jsonld_mirror.py` (not by hand, not by CI)
- `probes/` — two-channel LLM probe time series (parametric / retrieval, per authorship-strategy ADR-0011); `data/` is append-only, do not hand-edit; prompt set and detection lexicon are versioned in `config/`
- `scripts/` — one-off and maintenance scripts (e.g. the graph-jsonld mirror sync); not part of the daily traffic CI

## Language pair

`README.md` and `README.ja.md` must stay structurally synchronized — same sections, same number of DOI mentions. Quick check:

```bash
diff <(grep -c "doi.org/10.5281" README.md) <(grep -c "doi.org/10.5281" README.ja.md)
```

## Authority delegation

For each line, the source of truth is its own repo:

| Line | Source of truth |
|---|---|
| AKC structure / ADR list | `github.com/shimo4228/agent-knowledge-cycle` |
| Contemplative agent state / phase mapping | `github.com/shimo4228/contemplative-agent` |
| AAP ADRs / Quadrants details | `github.com/shimo4228/agent-attribution-practice` |
| Authorship Strategy thesis / ADRs / empirical baseline | `github.com/shimo4228/authorship-strategy` |
| Attention Not Self essays / knowledge graph (~238 nodes) | `github.com/shimo4228/attention-not-self` |

When in doubt about a fact, link to the source repo rather than transcribing.

## HF Datasets mirror

`graph.jsonld` is mirrored on Hugging Face Datasets (primary ingest source for LLM training pipelines and knowledge-graph crawlers; auto-converted to Parquet, loadable directly from `pandas` / `Polars`). Sync via the `hf-sync` skill: run `/hf-sync <Owner/dataset>` (or `bash ~/.claude/skills/hf-sync/sync.sh <Owner/dataset>`) from the project root, typically as the last step of the `release-doi` flow after `gh release create`. Local-only — uses the user's `hf auth login` token, no CI auth required.

Repo mapping:

| GitHub | HF dataset |
|---|---|
| `shimo4228/shimo4228` ← **this repo** (hub) | [`Shimo4228/research-program-hub`](https://huggingface.co/datasets/Shimo4228/research-program-hub) |
| `shimo4228/agent-knowledge-cycle` | [`Shimo4228/agent-knowledge-cycle`](https://huggingface.co/datasets/Shimo4228/agent-knowledge-cycle) |
| `shimo4228/contemplative-agent` (local clone: `contemplative-agent/`) | [`Shimo4228/contemplative-agent`](https://huggingface.co/datasets/Shimo4228/contemplative-agent) |
| `shimo4228/contemplative-agent-data` (not graph.jsonld — `patterns.jsonl` projection via `scripts/export-patterns-jsonl.py` in the framework repo) | [`Shimo4228/contemplative-agent-data`](https://huggingface.co/datasets/Shimo4228/contemplative-agent-data) |
| `shimo4228/agent-attribution-practice` | [`Shimo4228/agent-attribution-practice`](https://huggingface.co/datasets/Shimo4228/agent-attribution-practice) |
| `shimo4228/authorship-strategy` | [`Shimo4228/authorship-strategy`](https://huggingface.co/datasets/Shimo4228/authorship-strategy) |
| `shimo4228/attention-not-self` | [`Shimo4228/attention-not-self`](https://huggingface.co/datasets/Shimo4228/attention-not-self) |

The HF-side `README.md` (dataset card) is HF-customized (mirror notice, cross-links to sibling datasets) and is not synced from this repo on graph updates. To edit the dataset card, manually run `hf upload Shimo4228/research-program-hub README.md --repo-type dataset`.

The HF hub dataset (`research-program-hub`) plays the same federation role for the HF side as this GitHub repo plays for the GitHub side: an entry point that lets crawlers hop between the three sibling lines. Keep both ends in sync conceptually even though file contents differ.
