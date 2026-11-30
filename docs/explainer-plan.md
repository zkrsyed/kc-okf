# Plan: a visual "knowledge context" explainer page (v2)

Status: **draft v2, for review**. Nothing built yet. v2 follows your story order (2026-11-30): Knowledge Catalog by hand → the MCP server → Studio → aspects → OKF and kcmd. Lineage is out (later).

Labels: **verified** = we ran it and saw it; **docs** = Google's docs, a spec or a README; **guess** = not checked.
Sources: `kc-okf/` = this repo; `app-poc/` = `~/apps/agent-platform-poc` (OK to cite, you said).

## 1. What the page is for

Coworkers build their own tools without knowing what Google's pieces already do. The page walks, in pictures, through **what each piece is, how they work together, what our POCs did, and what we learned about using them well**. Theme: **knowledge context steers agents (what SQL they write) and people (what they read and approve)**.

The agent is only a stand-in: **a home-built ADK agent** (`app-poc/agents/ga4_guide`) that reaches context through tools. The page won't explain agents.

**One data note:** the hand-built exercise was on the **Citi Bike** table (app-poc lesson 26), not GA4, because in GA4 we never wrote descriptions or aspects by hand. Everything else is GA4. The page will say which table each example is on.

## 2. Page outline (the story, 7 chapters)

Mobile-first, one column, light and dark themes, inline SVG, no outside scripts. Each diagram gets a one-line caption with its label.

### Chapter 0. The picture in one glance
**Diagram A (the map):** BigQuery table → its copy in Knowledge Catalog (the entry, "the card") → context set pages beside it → read by people (console) and agents (MCP server / OKF files). Writers around it: **you by hand**, **Studio**, **kcmd push**, **kcagent**. One sentence per piece:

| Piece | What it is |
|---|---|
| Knowledge Catalog | Google's metadata database: one entry ("card") per table, auto-created |
| Aspect | a typed block of fields attached to an entry or a column |
| Context set | a folder of Markdown pages in the catalog, made for agents |
| Knowledge Studio enrichment | a Google-hosted agent that drafts those pages from your documents |
| KC MCP server | Google's hosted endpoint an agent calls to read (or change) the catalog |
| kcmd | a CLI that syncs the catalog with local files (`pull`, `push`, `mcp`) |
| OKF | an open file format for the pages: Markdown + YAML frontmatter in folders |

### Chapter 0b. The words, with one picture (new in v2)
**Diagram A2 (nesting boxes, GA4 names filled in):** project `kc-okf-poc-261122` → location `us` → entry groups: **`@bigquery`** (system, Google fills it) holding entries `ga4_sample` (dataset) and `events` (table); and **`ga4-merch-context`** (a context set, type `context-set`) holding the page entries `agents`, `assets/…/events`, `documents/…`. On the `events` entry: its aspects (schema, storage, overview). A dashed **entry link** (`reference`) from the Studio page to the table, and (Citi Bike) a `definition` link from a column to a glossary term. **verified** (`kc-okf/docs/concepts.md`, `docs/kc-hierarchy.svg`, run snapshots, lesson 26)

**Glossary table** (plain meaning + SQL Server analogy, from `kc-okf/docs/concepts.md`):

| Word | Plain meaning | SQL Server analogy |
|---|---|---|
| Entry | one record per data object (dataset, table, page) | a row in `sys.objects` |
| Entry group | a folder of entries; `@bigquery` is Google's, you can make your own | a schema like `dbo` |
| Entry type | what kind of entry; decides required aspects | the object's class |
| Aspect type | the blueprint of a block of fields | a C# class |
| Aspect | a filled-in block on an entry or one column | an instance / extended property |
| Entry link | a typed link between two entries (`reference`, `definition`, `synonym`, `related`) | a foreign key between metadata rows |
| Glossary / term | business words stored as entries, linked to columns | a data dictionary |
| Context set | an entry group of pages for agents | a schema of curated views |
| Change request | proposed changes waiting for a different person to approve | a pull request |

The later chapters reuse these words and point back to this picture.

### Chapter 1. Knowledge Catalog from scratch (by hand)
**Diagram B (before / after the card):** the same card twice.
- **Before:** Google copies the table in by itself: schema yes; overview, column descriptions, glossary all empty. **verified** (GA4, `kc-okf/results/01-inspect.md`)
- **After, by hand** (Citi Bike, **verified**, `app-poc/results/26-context-layers.md`), each with the tool used:
  1. column + table descriptions, written **in BigQuery** (`bq update`); the card copies them by itself
  2. a custom aspect type `data-tier` on 3 columns (`gcloud dataplex aspect-types create`, `entries update`)
  3. a glossary with 4 terms, linked to `usertype` (gcloud + console; no gcloud command for links)
  4. 3 BigQuery views for metrics
  5. 5 pages in a context set, pushed with `kcmd push`, 1 linked to the table

Key point: **descriptions belong in BigQuery**; the catalog card mirrors them. A `CREATE TABLE AS SELECT` copy drops them. **verified**

### Chapter 2. How the agent reaches it: the KC MCP server
**Diagram C (sequence):** ADK agent → `https://dataplex.googleapis.com/mcp` → catalog, then BigQuery. Real GA4 trace: `search_entries` → `lookup_context` → `execute_sql` → **2,434 December purchases**, filtered on the partition column; `bq query` agreed. **verified** (`app-poc/results/03-tools-and-mcp.md`)

**Tool chips:** 15 tools. The 3 our agent is allowed (`search_entries`, `lookup_context`, `lookup_entry`, via `tool_filter`), 5 other reads, 7 writes greyed out ("not given = can't delete", **verified**).

**Box "what one `lookup_context` call brings":** card (names, types, descriptions, overview) + **every linked context-set page** + the dataset card. It does **not** bring custom aspects or glossary links; those need `lookup_entry`, `lookup_entry_links`, `get_glossary`. **verified** (Citi Bike; GA4 for the linked pages)

**Diagram D (what each layer added to the lookup, Citi Bike, characters):** copy 2,395 → + column descriptions 4,221 → + aspect: no change → + glossary: no change → + linked page 4,837. **verified**
Lesson on one line: a rule only in a column description wasn't enough; the same rule as a linked page + a view was followed (Q3 privacy trap). **verified**

### Chapter 3. Knowledge Studio: the enrichment agent (GA4 runs 1 and 2)
**Diagram E (the run as a pipeline):** inputs (Google's 8 docs + our policy doc in GCS, the table, 12-question eval set) → reads docs, queries the table (run 1: 209 jobs, 65.2 GB, ~USD 0.41) → drafts pages → scores them on the eval set → **one change request** → a person approves page by page (author can't approve their own: 403 even as Owner). Run 1: 29 min, 104K tokens, free in Preview. **verified** (`kc-okf/results/03-studio.md`)

**Diagram F (where it wrote, the key picture):**
- the real BigQuery card: **0 of 24 column descriptions, 0 sensitivity fields, 0 glossary terms**, in both runs. **verified** (run snapshots in `kc-okf/results/07-studio-run2/`)
- the context set beside it: a page tree (`agents` → `assets/…/events`, `documents/…`), each page = a `document` entry with only 2 aspects (`document`, `overview` = the Markdown), plus **1 link** page → table. **verified**
- Google's docs agree it doesn't overwrite BigQuery descriptions or create glossary terms. **docs**

So: **Studio writes pages beside the table, not fields on it.**

**Diagram G (run 1 vs run 2, tiles):** run 2 added one instruction asking for per-field descriptions, tiers, glossary terms, rules. Result: more prose (columns described 12 → 24, 5-term glossary *section*, 8 numbered rules), still **0 fields, 0 terms, 0 rule objects**; SQL blocks 2 → 0; one wrong tier claim at 84% confidence. Eval 67% → 100% (run 1), 50% → 100% (run 2): the baseline is noisy. **verified**. "The instruction changed how much, not what kind."

**Box "same MCP server, more context":** because Studio **links** its table page to the table, `lookup_context` brings it along. GA4 `events` lookup = **37,015 characters** (two linked Studio pages, one per run). **verified**. On Citi Bike, Studio's linked page made the lookup 9,787 vs 4,837 hand-built, and the agent used 282K vs 171K input tokens for the same 4 right answers. **verified**

**What it's good at:** every planted policy fact landed, cited; outside agent went 6/15 → 10–12/15, held-out 0/3 → 3/3. **verified**

### Chapter 4. Aspects, the thread through all of it
**Diagram H (aspect = class, attached aspect = object):** aspect type (blueprint: fields, allowed values) → aspect on the table or on one column (key `type@Schema.column`). **verified** (lesson 26 Q&A)

Three kinds we met:
| Aspect | Who wrote it | Read by `lookup_context`? |
|---|---|---|
| schema, storage, BigQuery table (required) | Google, automatically | schema yes |
| overview | kcagent (GA4 card), Studio (every page) | yes |
| `document` | Studio and kcmd push (required on pages; a page without it failed to push) | page type info |
| `data-tier` (custom) | us, by hand (Citi Bike) | **no**, needs `lookup_entry` |
| `queries` | Studio, on Citi Bike only | not checked |

Takeaway: **aspects and glossaries serve people and governance** (console, search, access rules); what the agent needs every time belongs in descriptions or a linked page. **verified** (Citi Bike) / that this holds generally is a **guess**

### Chapter 5. OKF and kcmd: context as files
**What OKF is:** Markdown + YAML frontmatter in folders, `index.md` per folder, open spec v0.3; Google handed it to `open-knowledge-format/open-knowledge-format` on 2026-11-18. **verified**. Trust fields (`generated`, `verified`, `sources`), `type: Playbook`. **docs**

**Diagram I (kcmd round trip):** catalog ⇄ local folder.
- down: `kcmd init --kb … --format okf --pull` → 7–8 Markdown files + `_links.yaml` (the default layout pulls nothing: 403). **verified**
- up: `kcmd push` → writes **directly, no review, not atomic** (2 of 3 applied). The reviewed route is a change request by API. **verified**
- serve: `kcmd mcp` → 3 tools over the **local** files. **verified**

**Diagram J (file tree + checklist):** the pulled bundle, one page's frontmatter, and "OKF v0.3 field in KC export?": `type` ✓; `title`, `description`, `generated`, `verified`, `sources`, `index.md` ✗ → an OKF reader treats approved pages as "unverified". **verified**

**When OKF is the right tool (your non-Google path), Diagram K:**
1. Don't want Studio? Google's open-source **kcagent** also drafts context, and you can change its code. We ran it: needed 2 patches, no retry on 429, two identical runs shared 0 sentences, SQL valid 8/8 for the table but 0/8 for the dataset; it wrote its overview onto the real BigQuery card. **verified** (`kc-okf/results/02-kcagent.md`)
2. Export to OKF with `kcmd pull --format okf`; keep the files in git (diffs, review, rollback).
3. Serve them to any agent outside Google: read files directly (setup B: 10/15, B2: 12/15), `kcmd mcp` (C: 12/15), or **your own OKF MCP server** (lesson 5: 3 tools, `list_pages`, `get_page`, `search_pages`). **verified**
4. Hand-written playbooks go back with `kcmd push` (fast, unreviewed) or a change request (reviewed).

Note: our lesson-5 server reads the catalog **live**, not files, because a copy drifts. **verified** (design choice). A files-backed version is a small change. **guess**

### Chapter 6. Which to use when (one table + "before you build it")
| I want to… | Use | Don't expect |
|---|---|---|
| describe columns, mark sensitive ones | BigQuery descriptions + custom aspects, by hand or your own pipeline | Studio to do it (0 in 3 runs) |
| turn team documents into agent pages | Studio (or kcagent if you need to own the code) | exact SQL, structured fields |
| let a GCP agent read current, permission-checked context | KC MCP server, with a short `tool_filter` | small token bills: linked pages come with every lookup |
| use the context outside Google, offline, or reviewed in git | `kcmd pull --format okf` → files / `kcmd mcp` / own MCP server | freshness between pulls |
| add hand-written playbooks | `kcmd push` if git PRs are the review; change-request API if the catalog must enforce it | atomic pushes |

**Before you build it:** OKF viewer → it's Markdown; the gap is KC's export missing titles/trust fields. Local "catalog engine" → `kcmd pull` + `kcmd mcp` exist; the gap is kcmd 0.2.5 rough edges. App feeding glossaries into KC → glossary and link APIs exist; the gap is that `lookup_context` doesn't pass glossary links to agents.

### Chapter 7. Sources
Every number links to its results file in this repo or app-poc.

## 3. Things the page won't claim
- Lineage (later).
- Glossaries fed from an outside app (only created by gcloud in lesson 26).
- Anything about work data or many tables.

## 4. Open questions (fewer now)
1. app-poc is public on GitHub (`zkrsyed/agent-platform-poc`, checked). I'll link its results files directly. OK?
2. Link from `README.md` and `AGENTS.md` only, and keep it out of `report.html`? (My suggestion: yes.)
3. Length: ~8 diagrams across 7 chapters. OK, or trim chapter 4 (aspects) into chapter 1?
