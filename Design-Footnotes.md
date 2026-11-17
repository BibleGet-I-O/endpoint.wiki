# Design: Footnote Support in Verse Texts

**Status:** Draft / RFC. Not yet implemented.

> Written before migration `046`: `verseID` below is the reading-order primary key, called `sort_order` since then, and the full sub-verse label `verseequiv` (`'16a'`) is now `verse` + `verse_segment` (`'a'`); see [[Database Schema#verse-identity-in-postgresql-since-migration-046]].

This page proposes a data model and API surface for storing and serving footnotes attached to Bible verses. Critical-edition footnotes are central to scholarly and pastoral use of editions like the **NABRE** (which carries an extensive footnote apparatus on translation choices, manuscript variants, cross-references, and editorial decisions like the Wisdom 12:1 / Job 10:1a placements documented on the [[NABRE Verse Anomaly Audit]] page) and the **CEI 2008** (with translator notes and cross-references). Currently, all footnotes are stripped at import time and the printed apparatus is lost.

## Requirements

1. **Lossless storage.** A round-trip from the source text into the database and back out should preserve every footnote and its anchor position.
2. **Optional retrieval.** A client should be able to ask for verse text *with* or *without* footnote markers, with a single query parameter — never two round-trips.
3. **Anchor precision.** A footnote can attach to:
   - the entire verse (anchor at end),
   - a specific word, phrase, or punctuation point inside the verse text,
   - the verse heading (e.g. NABRE's headings on `title1`/`title2`/`title3`),
   - a *cross-chapter bridge* (e.g. the NABRE note "10:1 *I loathe my life:* these words complete the thought of 9:35" — which logically belongs to the bridged row stored at `chapter=9, verse=35`).
4. **Multiple footnotes per verse.** Sirach 41 in NABRE has 4+ footnotes on a single chapter; some verses carry two.
5. **Cross-reference footnotes.** Some footnotes are "see also Mt 5:3" — the body should be queryable as structured data, not just text.
6. **Per-edition.** Each edition has its own apparatus. NABRE's notes are not the same as CEI 2008's. Schema must scale per-edition without requiring a footnote table per edition.
7. **Stable IDs.** Footnotes need stable identifiers across rebuilds (so URL fragments like `#fn-NABRE-Sir-41-16a` can survive re-imports).
8. **i18n-friendly.** Footnote text is in the edition's primary language; we don't translate footnotes.

## Existing inline markup in the data

The `text` column already carries source-edition formatting tags. As of 2026-05-09, NABRE uses:

| Tag      | Usage     | Count  |
|----------|-----------|-------:|
| `<po>`   | Poetic line                       | 7,946 |
| `<sm>`   | Small caps (typically `LORD`)     | 4,103 |
| `<pof>`  | Poetic, first line / outdented    | 1,825 |
| `<poi>`  | Poetic, indented                  |   373 |
| `<poif>` | Poetic, indented + first          |    48 |
| `<bq>`   | Block quote                       |    42 |
| `<i>`    | Italic                            |    40 |
| `<poil>` | Poetic, indented + last           |    29 |
| `<pol>`  | Poetic, last line                 |    19 |
| `<pos>`  | Poetic, "spaced"?                 |    17 |
| `<bqf>`  | Block quote, first                |     5 |
| `<bql>`  | Block quote, last                 |     4 |
| `<sup>`  | Superscript                       |     2 |
| `<po3>`  | Poetic, indented level 3          |     1 |

These are **layout/formatting** markers, not footnote anchors. Any footnote-marker scheme we add must coexist with them.

Since 2026-11, LUZZI, VGCL and CEI2008 use the same tag set, and VGCL and NABRE also use `<speaker>`. Migration `030` constrains `text` to these tags, well formed per line (see [[Database Schema#allowed-markup-in-text]]). A footnote marker stored inline would need a new tag added to `bibleget_markup_ok()` and `scripts/markup.py`.

## Data model proposal

### Two-table model

```
footnote                              -- one row per distinct footnote
  id              SERIAL PRIMARY KEY
  edition         VARCHAR(10)          -- 'NABRE', 'CEI2008', ...
  marker          VARCHAR(8)           -- 'a', 'b', 'aa', etc., as printed
  text            TEXT                 -- the footnote body, with inline tags
                                       -- and possibly nested cross-refs
  type            VARCHAR(20)          -- 'translation' | 'crossref' |
                                       -- 'manuscript' | 'editorial' | …
  UNIQUE (edition, anchor_verseID, marker)

footnote_anchor                       -- where the marker physically appears
  id              SERIAL PRIMARY KEY
  footnote_id     INT REFERENCES footnote(id) ON DELETE CASCADE
  verseID         INT                  -- the verse being annotated
  field           VARCHAR(10)          -- 'text' | 'title1' | 'title2' | 'title3'
  position        INT                  -- character offset into the field
                                       -- (0 = before first char, len = after)
  UNIQUE (footnote_id, verseID, field, position)
```

A footnote that anchors at multiple positions (rare but possible — e.g. a single note covering a verse range) gets one row per anchor.

### Why two tables, not inline tags?

| Inline tags `<fn id="x">…</fn>` in `text` | Two-table model |
|---|---|
| Single column, simple to ship. | Two columns to join. |
| Mutates existing data — every NABRE row needs a rewrite. | Existing `text` column unchanged; footnotes added alongside. |
| Footnote *body* lives mid-verse text, blowing up the average row size and the `text VARCHAR(900)` budget. | Footnote bodies in their own table, `text` column unchanged. |
| Stripping markers for "without footnotes" requires regex on every read. | "Without footnotes" = don't join. Native and fast. |
| Hard to query "show me all NABRE footnotes that contain a cross-reference to Mt 5". | Easy: query `footnote.text` directly. |

The two-table model is cleaner for our use case because most queries today ask for verse text *without* footnotes — that path stays untouched. The footnote join is only paid when the client opts in.

### Anchor positions and existing markup

`position` is a character offset into the **raw stored `text`** — so it counts the existing layout tags (`<po>`, `<sm>`, etc.) as part of the string. Two practical consequences:

1. The renderer must walk the string with both the layout tags and the anchor positions in hand, splicing in footnote markers at the right offsets without breaking tag boundaries.
2. If a footnote anchors *inside* a layout tag's content (e.g. mid-`<po>` line), the offset points to a position between two layout tokens; the renderer inserts the marker there and leaves both tokens intact.

The renderer is the one place where this complexity lives. The DB stores raw offsets; clients receive cleanly-rendered strings.

## API surface

### Query parameter

A new optional flag on the `/v3/?query=…` endpoint:

```
&footnotes=none      (default, current behavior)
&footnotes=markers   text returned with anchor markers spliced in;
                     the markers themselves are returned in a sibling array
&footnotes=full      same as 'markers' plus inline footnote bodies in a
                     parallel `footnotes` array on each result
```

### Result-row shape

Current shape (unchanged by default; abridged):

```json
{ "book": "Sirach", "chapter": 41, "verse": "16",
  "verse_segment": "a", "text": "<poi>judge of disgrace…</poi>" }
```

With `footnotes=markers`:

```json
{ "book": "Sirach", "chapter": 41, "verse": "16",
  "verse_segment": "a",
  "text": "<poi>judge of disgrace<sup>a</sup>…</poi>",
  "footnoteMarkers": [
    { "marker": "a", "field": "text", "position": 19, "id": 8421 }
  ]
}
```

With `footnotes=full`:

```json
{
  …same as markers…,
  "footnotes": [
    { "id": 8421, "marker": "a", "type": "translation",
      "text": "Lit. \"my judgment of\"…" }
  ]
}
```

The marker itself in the rendered text is whatever the printed edition uses. NABRE uses lowercase letters (a, b, c, …, aa, bb, …); CEI 2008 uses superscript numbers. The DB stores the original marker; the renderer emits it verbatim.

## Edge cases and open questions

1. **Footnotes that cross verses.** Some NABRE notes apply to a verse range (e.g. "Wis 12:1–2: …"). Today the proposal anchors a footnote to one `verseID`. For multi-verse notes, one option is to anchor to the **first** verse of the range and store the range itself (e.g. `range_to_verseID` column on `footnote`). Open: should the renderer surface the range to the client?

2. **Cross-reference structure.** "See also Mt 5:3" inside a footnote body — should we parse those into structured objects (so a client can render them as links)? Lean: yes, but as a follow-up; the first iteration ships footnote bodies as opaque text with the existing layout tags.

3. **Editorial-placement footnotes.** The NABRE note that explains why "I loathe my life" is at 9:35 (the existing audit's example) is itself a footnote. After this design lands, that note would attach to **`verseID 15154`** (the bridge row at 9:35 with `verseequiv='10:1a'`), not to a separate location. The bridge row already exists; the footnote slots in alongside. (Since migration `045` that row is Job 10:1 with `printed_chapter = 9` and `verse_label = '10:1'`.)

4. **Title fields.** NABRE's chapter/section headings live in `title1`/`title2`/`title3`. NABRE prints footnotes on heading text too. The `field` column on `footnote_anchor` covers this: `field IN ('text', 'title1', 'title2', 'title3')`.

5. **Stable IDs.** Source: `(edition, anchor_verseID, marker)` is unique by definition (NABRE never prints two `a` notes on the same verse). That triple makes a stable surrogate; clients can rely on it across rebuilds even if the numeric `id` changes. Caveat: `verseID` itself is **not** stable. Migrations `025`, `027` and `028` renumbered every edition except DIVCOM (see [[Stored Procedures#bibleget_rebuild_in_order]]), so an anchor must either be keyed on the verse identity (`<T>_identity` since migration `046`, formerly `bcv`) or be renumbered together with the table. The `verseID 15154` in point 3 predates that renumbering.

6. **Footnote ordering.** When a verse has multiple footnotes, the output order should be by `position` (ascending). For multiple footnotes at the same position (rare), tie-break by `marker` (alphabetic).

7. **Storage size.** NABRE has roughly ~5,000 footnotes (rough estimate, to be verified at import time). Footnote bodies average ~200 characters. ~1 MB total — negligible.

8. **Import pipeline.** The biggest unknown is the import side. Source files for NABRE/CEI 2008/etc. typically use USFM or USX, which already encode footnotes inline (e.g. USX `<note caller="a">…</note>`). The import script needs to:
   - Walk the source XML/USFM,
   - Strip `<note>` elements out of the verse text,
   - Record each one in the `footnote` + `footnote_anchor` tables,
   - Track the character offset where each note was removed (so the position is the location *in the post-strip text*, matching what we store).

   This is a non-trivial parser change. Scoping in a follow-up RFC.

9. **NABRE_old.** The legacy backup table is not migrated to the new model. If we ever want footnotes there, we apply the same model retroactively.

## Migration path

1. Add `footnote` and `footnote_anchor` tables to `production-schema.sql`. No data yet — empty tables alongside the existing edition tables.
2. Update the API to support `&footnotes=…` query params; default `none` keeps current behavior pixel-perfect.
3. Build the import-side parser (separate work item) and populate footnote tables one edition at a time.
4. Backfill footnotes for editions whose source we still have (NABRE, CEI 2008, NVBSE).

The first three steps are mostly mechanical and can land in one PR. The fourth is per-edition work that depends on the source files being available.

## Out of scope

- Footnote translation. We don't translate footnote bodies; each edition's apparatus stays in its own language.
- Footnote-driven search. "Find all verses with a manuscript-variant footnote" is a follow-up.
- Layout-tag normalization. The existing `<po>`, `<sm>`, etc. markup is a separate cleanup story; this design assumes it stays as-is.
