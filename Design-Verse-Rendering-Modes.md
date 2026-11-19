# Design: Verse Rendering Modes

**Status:** Draft / RFC, revised 2026-11-15. The data mode's query rule is decided and implemented ([PR #188](https://github.com/BibleGet-I-O/endpoint/pull/188)); the rest follows the five-step plan below. Sections from "The three rendering modes" to "Backward-bridge rows" are the original proposal; where the plan departs from it, "Departures from the original proposal" says so. Questions answered so far are marked in "Open questions".

> **Column names.** The original proposal and steps 1-2 use the names of their time: `verseequiv`, `versedescr`, `verseorigin`, `verseID`. Migration `046` ([#184](https://github.com/BibleGet-I-O/endpoint/issues/184)) replaced them with `verse_segment` (the printed letter only), `alt_ref`, `acrostic`, `text_tradition` and `sort_order`, and NABRE's printed Esther labels moved to `verse_label`; see [[Database Schema#verse-identity-in-postgresql-since-migration-046]]. Since migration `045`, the Job 10:1 and Wis 12:1 rows described below as stored where printed are stored at their identity, with `printed_chapter` and `verse_label`.

## Plan (2026-11)

The goal: publish the editions on the BibleGet website as a reader of whole chapters, laid out as each edition prints them, and compare editions side by side the way the Roman Martyrology reader does: each edition shown as printed, and where one edition places a verse differently from the edition it is compared with, a note that links to where it went. The API keeps answering references by verse number.

Three layers, three responsibilities:

1. **Storage.** Each row has an identity (book, chapter, verse, and a segment only where the edition prints letters) and its printed presentation (printed chapter, printed label, reading order). The text is stored once.
2. **Query.** A reference selects verses by the number the edition prints; results come back in printed order.
3. **The printed edition.** The data carries enough (labels, order, printed chapter, later footnote anchors) to rebuild the printed page exactly.

The work, in order; each step is designed and shipped on its own:

| Step | What | Status |
|---|---|---|
| 1 | **References by printed number, on every endpoint.** `Wis12:1` finds the row NABRE prints after 11:26; `Job10:1` returns both parts; results report the verse's own chapter and verse, `verseequiv` keeps the printed label. NABRE's index recomputed (migration `035`: `Wis11:26`, `John7:53` were out of bounds). Rule in one place: `src/Util/PrintedLabel.php`. | [PR #188](https://github.com/BibleGet-I-O/endpoint/pull/188); design `docs/superpowers/specs/2026-11-15-printed-label-queries-design.md` |
| 2 | **Placement columns** ([#184](https://github.com/BibleGet-I-O/endpoint/issues/184) in part, [#180](https://github.com/BibleGet-I-O/endpoint/issues/180)): every row stored at its identity; `printed_chapter` (the chapter it is printed under, when not its own), `verse_label` (what is printed beside it, when not simply the number; empty = printed without a number, as the rest of Job 10:1 at the top of chapter 10) and `omitted` (the number printed without text). Reading order stayed `verseID`; #184's rename to `sort_order` followed in migration `046`, with the rest of the verse-identity columns. Settles open question 1; `PrintedLabel` and its parsing of `verseequiv` are gone. Omitted verses get one representation and a `VERSE_OMITTED` notice. | migrations `044`/`045`; design `docs/superpowers/specs/2026-11-16-placement-columns-design.md` |
| 3 | **Alignment to the Nova Vulgata.** Every edition's verses point to their Nova Vulgata counterpart (the Latin Church's reference edition, as the 2004 editio typica anchors the Martyrology's identifiers). Where an edition moves only part of a verse, the anchor is split into alignment-only segments (never printed, so `verse_segment` keeps meaning printed letters only). This is what lets a reader say what moved and how. | to design |
| 4 | **Curator notes**, kept apart from the edition's own notes ([[Design Footnotes]]), as in the Martyrology registry: notes generated from the alignment ("NABRE prints this at the end of Wis 11") and hand-written notes (why, misprints, translation issues), attached to an anchor verse or to one edition's row. | to design |
| 5 | **Print mode and the website reader.** Whole chapters as printed. The website reader reads through the API with the `reader` key, which is exempt from the rate limit and gets whole chapters of the editions whose full text the admin has switched on (`versions_available.reader_full_text`, set per edition with `PATCH /admin/versions/{sigla}`); every other copyrighted edition stays at 30 verses even for the reader key (design `docs/superpowers/specs/2026-11-19-website-reader-design.md`); this step keeps print mode only. When comparing editions, a difference is shown only where the editions on screen place a verse differently; two editions that move a verse the same way look the same. Partial quotes follow the print too: `Wis12:1-5` shows 12:1 under "Wisdom 11" and 2-5 under "Wisdom 12". | to design; publishing NABRE, CEI 2008 or the Bibbia di Gerusalemme in full needs the rights holders' permission |

## Departures from the original proposal

- **Data mode selects by number, not by placement.** The original table under "Backward-bridge rows and the three modes" had `Job 9:33-35` return four rows, including "I loathe my life." under 9:35. Decided instead (2026-11): `9:35` returns 9:35 only, `10:1` returns both parts. References come from outside the edition (lectionaries, footnotes, cross-references), so they must find the verse that carries the number; placement drives only order and labels.
- **No `&rendering=print|web` parameter for now.** Print mode is for whole chapters read straight through; the reader is generated by a script from the database. An API rendering parameter (and the `continuity` block) can come later if a client needs it.
- **Notes instead of repeated verses on chaptered pages.** Rather than printing John 7:53 at the end of chapter 7 *and* the start of chapter 8 (Bible Gateway), the reader shows each edition as printed and links a moved verse with a note (step 4), as the Martyrology reader does.
- **Cross-edition alignment is in scope.** "Out of scope" below excluded cross-versification mapping; comparing editions needs it, so it becomes step 3, anchored on the Nova Vulgata.
- **Placement on the row rather than a companion table.** The `verse_continuity` table below was proposed to keep placement out of `verseequiv`. Step 2 reaches the same goal with placement columns on the row; step 2's design decides between the two.
- **Order of work.** The original order resolved questions 1 and 2 before implementing anything. Question 2 is answered for data mode and shipped; question 1 waits for step 2. That is safe because the query rule lives in one helper and does not depend on where those rows are stored.

This page proposes a coherent way to serve verse data for three distinct presentation needs from a single source-of-truth data store. It is the companion design to [[Design Footnotes]] and the [[NABRE Verse Anomaly Audit]] — both of which surfaced the same underlying tension between *editorial faithfulness* and *predictable data semantics*.

## The three rendering modes

| Mode | Use case | What it expects |
|------|----------|----------------|
| **Print** | Reproducing the paper edition's linear flow — page after page through one book at a time. | Each verse appears **once**, at its editorial location (which in critical editions is occasionally not the canonical location). |
| **Web (chaptered)** | Online Bible viewer with one chapter per page; users navigate between chapters and books. | Each chapter must be self-contained. Cross-chapter continuity (e.g. NABRE's Pericope Adulterae spilling from John 7 into John 8) needs a continuity marker or repeated verse on the next chapter's page. |
| **Data (JSON)** | Programmatic queries for citations, ranges, search results, downstream tooling. | One row per verse — no duplicates in range responses. Predictable cardinality for any client building a parser, exporter, or counter. |

These modes pull on the data in different ways. The current API serves Mode 3 implicitly (everything is a JSON query). Modes 1 and 2 don't have first-class support today.

## The phenomenon: editorial vs canonical placement

Critical editions sometimes diverge from canonical chapter:verse boundaries. We've cataloged three flavors so far ([[NABRE Verse Anomaly Audit]] has the full data):

### A. Backward bridge — content moved to previous chapter

**Pattern:** A verse canonically belongs to chapter `N+1` but the editor places it at the end of chapter `N`. The text appears **once** in print, at chapter `N`. The canonical position in chapter `N+1` is shifted or empty.

**Examples:** NABRE Job 10:1a (printed at end of ch.9), NABRE Wis 12:1 (printed at end of ch.11).

**Storage:** the row sits at `chapter=N` with `verse` repeating the previous canonical verse number, and `versedescr` + `verseequiv` recording the canonical citation:

```
chapter=9   verse=35  versedescr=NULL    verseequiv=NULL    "that I might speak…"   ← canonical 9:35
chapter=9   verse=35  versedescr='10:1a' verseequiv='10:1a' "I loathe my life."     ← bridged 10:1a
chapter=10  verse=1   versedescr=NULL    verseequiv=NULL    "I will give myself…"   ← canonical 10:1
```

The two rows at `(9, 35)` carry **different text** — they are two distinct verses sharing a `(chapter, verse)` pair, distinguished by `verseequiv`. Not a duplicate.

### B. Forward bridge — content placed at the start of the next chapter

**Pattern:** A verse retains its **canonical** chapter:verse identifier (e.g. "7:53"), but the editor physically places it at the **start of the next chapter** — after the new chapter heading, before that chapter's first canonical verse. The verse marker on the printed page still reads "53" (or "7:53"); only the surrounding chapter heading reveals the editorial relocation. The canonical numbering is maintained; the editorial placement diverges from the canonical placement.

**Example:** NABRE John 7:53 ("Then each went to his own house"). Canonically John 7:53, but NABRE physically places it **once**, under "Chapter 8" and immediately before 8:1, so the Pericope Adulterae (John 7:53–8:11) reads as one continuous unit. The verse marker on the page still reads "53" / "7:53"; the chapter heading is the only signal that the verse has been editorially relocated.

**Three rendering perspectives:**

1. **Print** — faithful to NABRE's editorial decision: the verse is printed **once**, at the start of John 8, with the canonical marker "53". It does *not* appear at the end of John 7 in the printed Bible.

2. **Web (chaptered)** — design choice, no obviously right answer:
   - *Bible Gateway's choice:* print it at the end of ch.7 *and* at the start of ch.8 (each chapter web page becomes self-contained, at the cost of duplication).
   - *Editorial fidelity:* show only at the start of ch.8 (matching the printed book exactly); a reader on the John 7 page would not see 7:53 at all.
   - *Canonical fidelity:* show only at the end of ch.7 (treating the chapter break as the natural seam, ignoring the editorial relocation).

3. **Data (JSON)** — **answered (2026-11):** by number. `John7` and `John7:53` return 7:53 as chapter 7, `John8` does not; only print mode puts it at the start of chapter 8. The original options were:
   - Should `?query=John7` return 7:53? Canonical answer: yes (7:53 belongs to ch.7). Editorial answer: no (NABRE prints it under ch.8). Pure-numeric answer: only verses 1–52.
   - Should `?query=John8` return 7:53? Canonical answer: no. Editorial answer: yes (NABRE puts it before 8:1).
   - `?query=John7:53` should presumably always return the verse — but how is the row identified in the response, as `chapter=7` (canonical) or `chapter=8` (editorial)?
   - `?query=John7-8` is the easiest case: 7:53 appears between 7:52 and 8:1 in the response either way, but its `chapter` field still has to commit to one or the other.

**Storage (since migration `045`):** the row sits at its identity `(book=50, chapter=7, verse=53)` with `printed_chapter = 8` and `verse_label = '7:53'`. Backward bridges (Section A) are stored the same way: Wis 12:1 at `(27, 12, 1)` with `printed_chapter = 11`, `verse_label = '12:1'`. One convention for both directions, the text stored once.

**Storage alternatives under consideration:**

| Option | Row at | Pros | Cons |
|---|---|---|---|
| Canonical-only (current) | `(7, 53)` | `?query=John7:53` works trivially. Range queries dedupe naturally. | Editorial intent unrecorded; web/print modes must consult an external table to know the verse should appear at start of ch.8. |
| Editorial-only | `(8, ?, versedescr='7:53', verseequiv='7:53')` | Symmetric with Section A. Editorial placement intrinsic to the data. | `?query=John7:53` no longer matches by `(chapter, verse)` — clients must filter on `verseequiv`. `?query=John7` silently drops the verse. The numeric `verse` value is awkward (0? 1 with two rows?). |
| Both rows | `(7, 53)` *and* `(8, 1, versedescr='7:53', verseequiv='7:53')` | All query shapes work; matches Bible Gateway's web rendering exactly. | Range `John7-8` returns the same text twice; the single-source-of-truth principle is violated. |
| Companion table | `(7, 53)` plus a `verse_continuity` row recording the editorial bridge into ch.8 | Single source of truth preserved; renderers do an explicit lookup per mode. | New schema; pushes mode-specific logic to the renderer. |

**Verdict — answered (2026-11-16, step 2).** None of the four options below: identity columns plus `printed_chapter` / `verse_label` on the one row record both the canonical number and NABRE's placement. The table is kept for the record.

### C. Pure sub-verse splits — within a single chapter

**Pattern:** A canonical verse split into multiple parts (`16a`, `16b`, …) that all live in the same chapter.

**Example:** NABRE Sirach 41:16, 41:20, 41:21, 47:9, 47:10.

**Storage:** multiple rows at the same `chapter`, distinguished by `verseequiv`. No cross-chapter complication.

## Single-source-of-truth principle

Each verse's **text** is stored exactly once. We do not duplicate the verse content into multiple rows just because some rendering mode wants the same text in two places. The three modes pull from a single canonical text store and render it differently.

What is **not** yet settled is *where* that single row sits when canonical and editorial placement diverge. Section A (backward bridges) stores at the editorial chapter with `verseequiv` recording the canonical citation. Section B (forward bridges) currently stores at the canonical chapter with no editorial annotation. The two are inconsistent; aligning them is one of the open design questions captured in Section B's "Storage alternatives" table and revisited at the bottom of this page.

## Proposed API surface

*Original proposal; not adopted for now, see "Departures".*

A new query parameter that selects the rendering mode:

```
&rendering=data       (default) — current behavior. Single source of truth, no
                                  cross-chapter repeats, no special handling.
&rendering=print      — for paper-style sequential rendering. Returns each verse
                        once, in editorial-flow order. Includes editorial-bridge
                        rows (Job 10:1a, Wis 12:1) at their stored chapter, since
                        that is where NABRE prints them.
&rendering=web        — for chaptered web rendering. The renderer is expected to
                        page by chapter. The API surfaces a "continuity prefix"
                        on the first chapter that opens mid-pericope: extra rows
                        from the previous chapter's tail, marked clearly so the
                        client can label them as carry-overs (e.g. "53" prefix
                        on John 8's page).
```

The `rendering=web` mode introduces a new response shape: a `continuity` key listing the carried-over verses from the prior chapter, distinct from the chapter's own `results` array.

```json
{
  "results": [ /* the chapter's own verses */ ],
  "continuity": {
    "from": { "book": "John", "chapter": 7, "verse": 53 },
    "verses": [ /* verses to display before this chapter's first verse */ ]
  },
  "errors": [], "info": { … }
}
```

For Mode 1 (`print`), there is no `continuity` block — sequential prose handles the flow naturally.

For Mode 3 (`data`, the default), neither block is added; the response shape stays exactly as today.

## Per-edition forward-bridge rules (one option among the alternatives)

*To be decided in step 2, against placement columns on the row.*

This section sketches one of the four storage options listed in Section B — the **companion table** approach. It is included for completeness; whether to adopt it depends on the open editorial questions above.

The set of verses involved in a forward bridge is **per-edition** and small. A companion table would record:

```
verse_continuity                    -- one row per cross-chapter editorial bridge
  edition         VARCHAR(10)
  bridges_into_book   INT           -- the book whose chapter starts mid-pericope
  bridges_into_chapter INT          -- the chapter that opens mid-pericope
  bridges_from_verseID INT          -- the verseID whose text is carried over
  bridge_label    VARCHAR(8)        -- the verse label as printed on the next
                                    -- chapter's page (e.g. "53")
  PRIMARY KEY (edition, bridges_into_book, bridges_into_chapter)
```

NABRE would have one row for John 7:53 → John 8 (and possibly more once we audit). Renderers join this table when serving the affected chapter in `rendering=web` or `rendering=print` mode. The *canonical-only* storage in Section B remains as the source of truth; this table only adds *placement metadata*, not text.

The trade-off vs the alternatives in Section B's table: it's the only option that simultaneously preserves single-source-of-truth, keeps `?query=John7:53` working trivially, and gives the renderer enough information to honor NABRE's editorial choice when needed. The cost is the schema addition and the join overhead in `web`/`print` modes.

## Why a separate continuity table — if we adopt the companion-table option

Specific to the companion-table alternative above:

- Keeps the `verseequiv` semantics clean — currently it carries either a sub-verse marker (`'16a'`) or an editorial backward-bridge citation (`'10:1a'`), both attached to the verse's own row. Forward placement is structurally different (it's about *another* chapter), and bolting it onto `verseequiv` would muddle the meaning.
- Lets us record placement metadata without duplicating verse rows.
- Makes the renderer query explicit: "what should appear at the start of this chapter that isn't canonically here?" is one targeted lookup, not a multi-row scan with a regex on `verseequiv`.

These pros do not apply if we instead choose the editorial-only or both-rows storage alternative — those embed the placement decision into the verse row itself.

## Backward-bridge rows and the three modes

The two-row storage we use for Job 9:35 / Wis 11:26 already works for all three modes (subject to the same caveat as Section A — the two rows are *different* verses sharing a `(chapter, verse)` pair, not duplicates):

| Mode | Behavior at chapter 9 of Job |
|------|------------------------------|
| `data` (default) | A reference selects by the number the edition prints (decided 2026-11, migration `035` and `src/Util/PrintedLabel.php`). `9:33-35` returns 33, 34, 35; `10:1` returns the bridge row (`verseequiv = '10:1a'`, reported as chapter 10, verse 1) and then 10:1; `9:35-10:2` returns 35, 10:1a, 10:1, 10:2 in printed order. Same for Wis 12:1 (stored after 11:26). Every endpoint follows this rule, search included. |
| `print` | Renders ch.9 sequentially: 9:33, 9:34, 9:35 ("that I might speak…"), then 10:1a ("I loathe my life."). Then ch.10 begins. ✅ Matches paper. |
| `web` | Same as print for ch.9's own page. No special carry-over needed because the bridge content is *already in this chapter*, not carried in from elsewhere. |

*(The `data` row above and the next paragraph describe the state when the proposal was written. Since migrations `045`/`046` the bridge row is stored as 10:1 with `printed_chapter = 9` and `verse_label = '10:1'`, and `PrintedLabel.php` is gone; see [Versification Differences](Versification-Differences).)*

So backward bridges work today without further data changes; print mode (step 5 of the plan in the design doc `docs/superpowers/specs/2026-11-15-printed-label-queries-design.md`) will reproduce the printed placement from the stored placement and `verseequiv`. Forward bridges (John 7:53) do not have a settled storage convention yet — see Section B.

## Open questions

1. **[Answered in step 2] Forward-bridge storage convention.** Every row at its identity; `printed_chapter` and `verse_label` record where and how the edition prints it (John 7:53: chapter 7, verse 53, printed under 8 as `7:53`). Original question: Section B's table presented four storage options for John 7:53 (canonical-only, editorial-only, both rows, companion table).

2. **[Answered 2026-11 for data mode] Data-query semantics for the forward-bridge case.** By number: `John7` includes 7:53, `John8` doesn't; migration `035` counts 7:53 in chapter 7. Print mode shows it where NABRE prints it. Original question: Whichever storage convention we adopt, we still have to answer: should `?query=John7` include 7:53? Should `?query=John8`? These choices interact with the storage decision but are not fully implied by it; it is possible for the data to live at chapter=7 *and* the API to surface it under chapter=8 in `?query=John8`, or vice versa. A clear matrix of (storage, query, response shape) needs scholar input.

3. **[Partly answered] Discovery of forward-bridge cases.** The verse-structure snapshots and cases (`tests/fixtures/versification/`, [[Versification Differences]], [PR #186](https://github.com/BibleGet-I-O/endpoint/pull/186)) list every edition's verse order; chapters still to check against the printed editions are in [#185](https://github.com/BibleGet-I-O/endpoint/issues/185). Original question: John 7:53 is the only case we know about in NABRE. The edition almost certainly has more (e.g. Hebrew vs Greek versification crosshatching in some books, cross-book continuity at major seams). An editorial audit is needed before we can claim the convention is correct.

4. **[Answered for the reader] `web` mode vs client-side rendering.** The website reader reads through the API with the `reader` key and applies each edition's rules itself (step 5); an API continuity block is deferred until a client needs it. Original question: Should the API surface a continuity block, or should clients fetch the previous chapter's tail themselves? Trade-off: server-side knows the per-edition editorial rules; client-side is a simpler API but pushes editorial logic to every client.

5. **[Open → step 5] Print mode and editorial sectioning.** Some editions structure books with editorial section headings (NABRE's `title1`/`title2`/`title3`). `rendering=print` may want to surface those; today they're exposed as columns on the verse row.

6. **[Partly answered] Other editions.** The snapshots cover all eight editions; only NABRE prints verses in another chapter, and Esther's two texts are handled by `text_tradition` (`verseorigin` before migration `046`). Comparing editions is step 3. Original question: This RFC is grounded in NABRE. CEI 2008, BLPD, NVBSE may have their own editorial flow rules (especially Esther's Greek/Hebrew interleaving) that this design needs to handle. A pre-implementation audit per edition is warranted.

7. **[Open → steps 4-5] Interaction with footnotes.** [[Design Footnotes]] proposes a `&footnotes=…` flag. Both flags should compose cleanly: e.g. `?query=John8&rendering=web&footnotes=full` returns the chapter's verses + (any) continuity prefix + footnote markers + footnote bodies. No conflict expected, but the response shape grows; spec it explicitly when implementing.

8. **[Answered] Default response shape.** The data view stays the default; the reader does not go through the API. Original question: This RFC keeps `&rendering=data` as the default to preserve current API behavior for existing clients. A minor but principled question: should the default eventually shift, or stay `data` forever?

## Out of scope

- ~~Cross-versification mappings~~ — now in scope as step 3 (alignment to the Nova Vulgata), see "Departures". Originally: Cross-versification mappings (e.g. Vulgate Psalm 9 vs Hebrew Psalms 9–10). That's a separate "canon mapping" concern and lives in [[Psalms Numbering]] today; this RFC is only about a single edition's editorial flow.
- Right-to-left text rendering, alternate scripts, or full-text accessibility (alt text for images embedded in editions). Out of scope for this design.

## Migration / implementation order

*Superseded by the five steps under "Plan (2026-11)". Original order:*

1. Land this RFC on the wiki for review.
2. Resolve open questions 1 & 2 — the forward-bridge storage convention and the corresponding data-query semantics. This is the headline blocker; everything below depends on it.
3. Catalog all forward-bridge cases per edition (audit pass — lightweight once the convention is fixed).
4. Apply schema changes implied by the chosen convention (add `verse_continuity`, or migrate rows, or both).
5. Implement `&rendering=web` first (highest practical demand — online Bible viewers).
6. Implement `&rendering=print` next.
7. Backfill any new tables / converted rows per edition.
8. Document final API on the public OpenAPI spec.
