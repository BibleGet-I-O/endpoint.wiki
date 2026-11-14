# Search Response Shape

The three sibling search endpoints (`/v3/search/keyword`, `/v3/search/semantic`, `/v3/search/similar`) and the legacy alias `/v3/search` return the same JSON envelope and the same per-row schema. This page is the per-row reference.

## Envelope

```jsonc
{
  "results": [ /* rows */ ],
  "errors":  [ /* error strings */ ],
  "info":    { "ENDPOINT_VERSION": "3.0" }
}
```

## Per-row fields

```jsonc
{
  "version":         "NABRE",
  "testament":       1,
  "section":         1,
  "book":            "Genesis",
  "bookabbrev":      "Gn",
  "booknum":         0,
  "univbooknum":     "1",
  "chapter":         1,
  "verse":           3,
  "text":            "Then God said: Let there be light, and there was light.",
  "text_plain":      "Then God said: Let there be light, and there was light.",
  "score":           0.0913,
  "canonical_order": 3
}
```

| Field | Type | Notes |
|---|---|---|
| `version` | string | Bible version sigla (e.g. `NABRE`). When `version=` is comma-separated, this identifies which version each row came from. |
| `testament` | int | `1` = Old Testament, `2` = New Testament. |
| `section` | int | `1`-`9`, see [[Book Numbering]]. |
| `book` | string | Full book name in the version's language. |
| `bookabbrev` | string | Abbreviated book name in the version's language. |
| `booknum` | int | 0-based index of the book within the version (different versions may order books differently; see [[Book Numbering]]). |
| `univbooknum` | string | Catholic-canon universal book number (1-73), as a string. |
| `chapter` | int | Chapter number. |
| `verse` | int | Verse number. Always an integer; sub-verse labels are not currently surfaced on search results (see [[Lettered Sub-Verses]]). |
| `text` | string | The verse text as the edition formats it: may contain newlines and layout tags (`<pof>`, `<po>`, `<sm>`, `<i>`, …; NABRE and LUZZI). Use this for rendering. |
| `text_plain` | string | The same text with the layout tags removed and whitespace collapsed (see [[Database Schema#postgresql-only-columns]]). This is the text that keyword search matched. The embeddings were computed from it too, except that psalm superscriptions are left out. |
| `score` | float \| null | Relevance signal. Per-endpoint semantics below. |
| `canonical_order` | int | Per-response 1-based rank in canonical order, partitioned per `version`. |

## `score`

The `score` field carries a relevance signal whose precise meaning depends on the endpoint and (for keyword) the match mode.

| Endpoint / mode | `score` source | Range | Notes |
|---|---|---|---|
| `/v3/search/keyword` `match=fulltext` | `ts_rank_cd` cover-density | unbounded float, typically small positives | higher = more relevant |
| `/v3/search/keyword` `match=boolean` | `ts_rank_cd` cover-density | unbounded float, typically small positives | higher = more relevant |
| `/v3/search/keyword` `match=exact` | -- | always `null` | regex word-boundary match has no relevance signal |
| `/v3/search/semantic` | `1 - cosine_distance` | `[-1, 1]`, typically `[0, 1]` for normalized text embeddings | higher = more similar |
| `/v3/search/hybrid` | weighted Reciprocal Rank Fusion, `Σ wᵢ / (k + rankᵢ)`; per-leg rank/score in `components` | small positives, e.g. `~0.03` at `k=60` | higher = more relevant |
| `/v3/search/similar` | `1 - cosine_distance` | `[-1, 1]`, typically `[0, 1]` for normalized text embeddings | higher = more similar |

**Scores are query-relative.** Two scores from different queries are not directly comparable, even within the same endpoint. They are intended for ordering rows *within one response*, not across responses.

`null` indicates either "no relevance signal applies" (e.g. `match=exact`) or "the score could not be computed" (degenerate inputs producing NaN). A genuine `0.0` is distinguishable from `null`.

## `canonical_order`

The `canonical_order` field is a per-response 1-based integer rank, derived server-side from the subverse-aware canonical-order key the server has always used internally (see [[Unique Verse Identification]]).

Two properties guaranteed:

1. **Monotonic in canonical order, per version.** Within each version's subset of the response, sorting rows by `canonical_order` recovers the correct canonical (Genesis -> Exodus -> ... and chapter/verse within each book, including sub-verses).
2. **Independent of array position.** When the server returns rows in similarity-desc order (`/search/semantic`, `/search/similar`) or in any other order, the array order may not be canonical, but `canonical_order` always tracks the canonical-order rank.

A typical client-side sort:

```js
// Render in canonical order:
results.sort((a, b) => a.canonical_order - b.canonical_order);

// Render by relevance:
results.sort((a, b) => (b.score ?? -Infinity) - (a.score ?? -Infinity));
```

### Per-version partitioning

When `version=A,B,C` is comma-separated, each version restarts at `canonical_order = 1`. So in a response with rows from both `NABRE` and `CEI2008`, both will have a row with `canonical_order = 1` (the canonically-first row from each version).

This makes per-version client-side rendering straightforward (group by `version`, sort by `canonical_order` within each group) without losing the ability to interleave across versions if desired.

## What the response does *not* contain

A few internal fields are deliberately omitted from every search response:

| Field | Why it's hidden |
|---|---|
| `verseID` | Internal SERIAL primary key; surfacing it would commit the API to that column. `canonical_order` exposes the same ordering information without leaking the database key. |
| `embedding` | Per-verse 384-dim float vector. Large; not useful to clients. |
| `text_hash`, `embedded_text_hash` | Internal staleness-tracking columns for the embedding pipeline. |

## See also

- [[Search Endpoints]] -- overview of which endpoint to use when
- [[Keyword Search Match Modes]] -- syntax reference for `/v3/search/keyword`
- [[Unique Verse Identification]] -- the canonical-order key behind `canonical_order`
- [[Lettered Sub-Verses]] -- why a simple `(book, chapter, verse)` tuple is not enough
