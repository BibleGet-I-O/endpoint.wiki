# Design: Verse Rendering Modes

**Status:** Draft / RFC. Not yet implemented.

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

### B. Continuity marker — content stays canonical, repeats on next chapter (web only)

**Pattern:** A verse stays at its canonical position. In the printed book it appears once. In a chapter-paginated web rendering, it is repeated on the next chapter's page so the next chapter is intelligible standalone.

**Example:** NABRE John 7:53 — appears once at John 7:53 in the paper edition. Bible Gateway's NABRE web rendering shows it at the end of John 7 *and* at the start of John 8 (with the verse number "53") so each chapter page is self-contained.

**Storage:** *single canonical row*. The repetition for the chapter-8 web page is purely a rendering decision, owned by the renderer, not by the data store.

### C. Pure sub-verse splits — within a single chapter

**Pattern:** A canonical verse split into multiple parts (`16a`, `16b`, …) that all live in the same chapter.

**Example:** NABRE Sirach 41:16, 41:20, 41:21, 47:9, 47:10.

**Storage:** multiple rows at the same `chapter`, distinguished by `verseequiv`. No cross-chapter complication.

## Single-source-of-truth principle

Each verse is stored **exactly once**. No row exists solely to satisfy a chapter-level rendering convenience. The mapping from stored data → rendered output is the renderer's job.

This rules out the "duplicate the John 7:53 row at chapter=8 v=1" approach: it would help web-chapter rendering but break Mode 1 (print would show it twice if we're not careful) and Mode 3 (range queries return same text twice).

## Proposed API surface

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

## Per-edition continuity rules

The set of verses needing a continuity prefix is **per-edition** and small. For each edition that has any cross-chapter editorial flow, we'd record a small mapping:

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

NABRE would have one row in this table for John 7:53 → John 8 (and possibly a few more we haven't catalogued yet). The renderer for `rendering=web` joins this table when serving John ch.8 to fetch the continuity prefix.

## Why a separate continuity table, not encoding it in `verseequiv`?

- Keeps the `verseequiv` semantics clean — currently it carries either a sub-verse marker (`'16a'`) or an editorial backward-bridge citation (`'10:1a'`), both attached to the verse's own row. Forward continuity is structurally different (it's about *another* chapter), and bolting it onto `verseequiv` would muddle the meaning.
- Lets us record continuity without duplicating verse rows.
- Makes the renderer query explicit: "what's carried over into this chapter?" is one targeted lookup, not a multi-row scan with a regex on `verseequiv`.

## Backward-bridge rows and the three modes

The two-row storage we use for Job 9:35 / Wis 11:26 already works correctly for all three modes:

| Mode | Behavior at chapter 9 of Job |
|------|------------------------------|
| `data` (default) | Range `9:33-35` returns 4 rows (33, 34, 35-canonical, 35-bridge). Caller dedupes if needed; rows have distinct text and distinct `verseequiv` so they're not duplicates of each other. |
| `print` | Renders chapter 9 sequentially: 9:33, 9:34, 9:35 ("that I might speak…"), then 10:1a ("I loathe my life."). Then chapter 10 begins. ✅ Matches paper. |
| `web` | Same as print for chapter 9's own page. No `continuity` block needed because the bridge content is *already in this chapter*, not carried in from elsewhere. |

So backward bridges need no further data work for any mode — only forward-continuity cases (John 7:53) need the new `verse_continuity` table.

## Open questions

1. **Discovery of forward-continuity cases.** John 7:53 is the case we know about. NABRE almost certainly has more (e.g. cross-book continuity at the Acts → Romans seam? Hebrew vs Greek psalter splits?). Initial population of `verse_continuity` requires a manual editorial pass per edition.

2. **`web` mode vs client-side rendering.** Should the API surface the continuity block, or should clients fetch the previous chapter's tail themselves? Trade-off: server-side knows the editorial rules per edition; client-side is simpler API but pushes editorial logic to every client.

3. **Print mode and editorial sectioning.** Some editions structure books with editorial section headings (NABRE's `title1`/`title2`/`title3`). `rendering=print` may want to surface those, currently exposed as columns on the verse row.

4. **Other editions.** This RFC is grounded in NABRE because that's where the cataloged anomalies live. CEI 2008, BLPD, NVBSE may have their own editorial flow rules (especially Esther's Greek/Hebrew interleaving) that this design needs to handle. A pre-implementation audit per edition is warranted.

5. **Interaction with footnotes.** [[Design Footnotes]] proposes a `&footnotes=…` flag. Both flags should compose cleanly: e.g. `?query=John8&rendering=web&footnotes=full` returns the chapter's verses + continuity prefix + footnote markers + footnote bodies. No conflict expected, but the response shape grows; spec it explicitly when implementing.

6. **Default response shape.** This RFC keeps `&rendering=data` as the default to preserve current API behavior for existing clients. A minor but principled question: should the default eventually shift, or stay `data` forever?

## Out of scope

- Cross-versification mappings (e.g. Vulgate Psalm 9 vs Hebrew Psalms 9–10). That's a separate "canon mapping" concern and lives in [[Psalms Numbering]] today; this RFC is only about a single edition's editorial flow.
- Right-to-left text rendering, alternate scripts, or full-text accessibility (alt text for images embedded in editions). Out of scope for this design.

## Migration / implementation order

1. Land this RFC on the wiki for review.
2. Catalog all forward-continuity cases per edition (audit pass — lightweight).
3. Add the `verse_continuity` table to `production-schema.sql` (no data yet).
4. Implement `&rendering=web` first (highest practical demand — online Bible viewers).
5. Implement `&rendering=print` next.
6. Backfill `verse_continuity` rows per edition.
7. Document final API on the public OpenAPI spec.
