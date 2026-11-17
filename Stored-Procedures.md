# Stored Procedures

Reusable database routines for maintaining the BibleGet schema.

| Routine | Backend | Defined in | Purpose |
|---------|---------|------------|---------|
| [`generate_bible_idx`](#generate_bible_idx) | procedure (`CALL`) | see below | Build a `{VERSION}_idx` table |
| [`bibleget_rebuild_in_order`](#bibleget_rebuild_in_order) | PostgreSQL (PL/pgSQL) | migration `024` | Rebuild an edition table in reading order |
| `bibleget_plain_text(text)` | PostgreSQL (SQL) | migration `019` | Derive `text_plain` (see [[Database Schema#postgresql-only-columns]]) |
| `bibleget_title_position_ok(text, pos)` | PostgreSQL (SQL) | migration `019` | The `{VERSION}_title_position_check` guard |
| `update_text_hash()` | PostgreSQL (trigger) | migrations `005`, `019` | Sets `text_plain` and `text_hash` on every write |
| `bibleget_embedding_text(book, text)` | PostgreSQL (SQL) | migration `022` | The text that `compute_embeddings.py` embeds |
| `bibleget_markup_ok(text)` | PostgreSQL (PL/pgSQL) | migration `030` | The `{VERSION}_markup_check` guard (see [[Database Schema#allowed-markup-in-text]]) |

## generate_bible_idx

Generates a `{VERSION}_idx` table from a `{VERSION}` Bible text table.

The procedure works on the MariaDB-era column names (`verseorigin`, `verseequiv`), which the legacy v3 tables still have. On the PostgreSQL tables since migration `046` the same roles are played by `text_tradition` and `verse_segment` (see [[Database Schema]]); the migrations there recompute `verses_count` / `verses_last` directly (e.g. `031`, `035`).

### Signature

```sql
CALL generate_bible_idx(
    'SOURCE_TABLE',   -- e.g., 'DRB', 'CEI2008'
    'IDX_TABLE',      -- e.g., 'DRB_idx', 'CEI2008_idx'
    'LANGUAGE'         -- e.g., 'ENGLISH', 'ITALIAN', 'LATIN'
);
```

### Behavior

1. **Drops and recreates** the target idx table
2. For each book in the source table:
   - Detects whether the book uses `verseorigin` (Greek/Hebrew variants)
   - Chooses the appropriate counting strategy (see below)
   - Counts base verses per chapter (`verseequiv IS NULL` or empty)
   - Looks up `fullname` and `abbrev` from `biblebooks_fullname` / `biblebooks_abbr`
3. Inserts one row per book into the idx table

### Pattern Detection

The procedure automatically detects how to handle books with `verseorigin`:

| Condition | Pattern | Action |
|-----------|---------|--------|
| No rows with `verseorigin IS NOT NULL` | Standard | Group by chapter |
| Some chapters have only one origin | Supplementary (VGCL/DRB) | Group by chapter, COUNT DISTINCT across origins |
| All origin-chapters have both GREEK and HEBREW | Parallel (CEI2008/NABRE) | Split by verseorigin: HEBREW chapters first, then GREEK |

This detection is based on examining whether any chapter in the book is exclusive to a single origin. If yes (e.g., Esther chapters 11-16 are GREEK-only), the supplementary pattern is used. If all chapters with origins have both, the parallel pattern is used.

### Examples

```sql
-- Generate idx for the English DRB (supplementary Esther pattern → 16 chapters)
CALL generate_bible_idx('DRB', 'DRB_idx', 'ENGLISH');

-- Generate idx for the Italian CEI2008 (parallel Esther pattern → 20 chapters)
CALL generate_bible_idx('CEI2008', 'CEI2008_idx', 'ITALIAN');

-- Generate idx for the Latin NVBSE (currently empty idx)
CALL generate_bible_idx('NVBSE', 'NVBSE_idx', 'LATIN');

-- Generate idx for the Latin Vulgata Clementina
CALL generate_bible_idx('VGCL', 'VGCL_idx', 'LATIN');
```

### Source

The procedure is defined in `scripts/drb_fix_and_idx.sql` in the endpoint repository.

## bibleget_rebuild_in_order

Rebuilds a PostgreSQL edition table with `sort_order` renumbered 1..n in a given order, and with the rows physically written in that order, so ordered lookups scan contiguous pages. Added by migration `024`; used by `025` (CEI2008), `027` (NABRE, VGCL, NVBSE, DRB, LUZZI, BLPD) and `028` (NABRE), and later by `038` (CEI2008). Migration `046` recreated it on `sort_order`, the name of the primary key since then (it was `"verseID"`). See [[Migrations]].

### Signature

```sql
SELECT bibleget_rebuild_in_order(
    'TABLE',          -- e.g. 'CEI2008'
    'ORD_TABLE'       -- a table (vid INT PRIMARY KEY, ord NUMERIC NOT NULL)
);                    -- returns the number of rows copied
```

`ORD_TABLE` maps every current `sort_order` (`vid`) to a sort key (`ord`). Rows are numbered in `ord` order, ties broken by the old `sort_order`. A fractional key places a row between two others: `028` gives the new Num 26:19 the key `<verseID of 26:18> + 0.5` (`verseID` was the column's name then).

### Behavior

1. Takes a `SHARE` lock on the table: reads continue, and writes wait until the transaction ends. A write waiting on the lock must be rerun afterwards.
2. Refuses to run unless `ORD_TABLE` covers every row exactly once.
3. Creates `"<T>_reordered"` with `LIKE … INCLUDING DEFAULTS INCLUDING CONSTRAINTS INCLUDING STORAGE INCLUDING COMMENTS`, so `NOT NULL` and `CHECK` constraints come along (`text_tradition`, `title_position`, the `verse_segment`/`alt_ref`/`acrostic` non-empty checks, and since `030` the markup check).
4. Copies the rows in order, assigning `sort_order` 1..n, and checks the row count.
5. Builds the primary key and every index of the old table, including the HNSW vector indexes and the `<T>_identity` unique index, after the load. Then it recreates the triggers, so the copied `text_plain` and `text_hash` are kept as they are.
6. Hands the `sort_order` sequence over to the new column (`OWNED BY`) and restarts it at n + 1.
7. Drops the old table, renames the new table, its primary key and its indexes back, and runs `ANALYZE`.

All column values, including the embeddings and `embedded_text_hash`, are copied unchanged, so embeddings stay fresh. The function works on any table with an integer `sort_order` primary key. It does not open its own transaction; callers run it inside theirs (`CREATE`/`DROP TABLE` are transactional in PostgreSQL, and the sequence change uses `ALTER SEQUENCE … RESTART`, which is too, unlike `setval`).

### Example

```sql
BEGIN;
CREATE TEMP TABLE ord (vid INT PRIMARY KEY, ord NUMERIC NOT NULL) ON COMMIT DROP;
INSERT INTO ord SELECT sort_order, sort_order FROM "NABRE";  -- keep the current order ...
UPDATE ord SET ord = 13456 + 0.5 WHERE vid = 35434;          -- ... except for moved rows
SELECT bibleget_rebuild_in_order('NABRE', 'ord');
COMMIT;
```

Because the function renumbers `sort_order`, any `sort_order` (or older `verseID`) recorded outside the table (in a report, a footnote anchor, or a wiki page) is out of date after a rebuild. Key external references on the verse identity instead, `(book, chapter, verse, verse_segment, text_tradition, printed_chapter)` (see [[Unique Verse Identification]]).
