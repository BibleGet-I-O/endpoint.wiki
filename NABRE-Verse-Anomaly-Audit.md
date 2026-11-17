# NABRE `verse` Column Anomaly Audit

The `NABRE.verse` column is `VARCHAR(5)` in both MariaDB and PostgreSQL, while every other edition uses `INT`. This page audits the rows that motivated that choice and verifies nothing was lost when the data went from the legacy `NABRE_old` table to the current `NABRE` table.

Audit performed: **2026-05-09** (live data on `catholicdigitalcommons.org`, MariaDB).

> **Historical.** This audit and the repairs it records use the column names and storage of 2026-05 (`verseequiv`, `versedescr`, `verseID`), which the legacy v3 MariaDB tables still have. In PostgreSQL, migration `045` moved Wis 12:1 and Job 10:1 to their identity with `printed_chapter` and `verse_label` (see [[Versification Differences]]), and migration `046` replaced the identity columns: the sub-verse letter is `verse_segment` (`'a'`), the reading order `sort_order` (see [[Database Schema]]). The `versedescr` values `12:1` and `10:1a` described below were dropped by `046` as duplicates of `verse_label`.

## Background

The PHP API (`SqlCompiler::compile()`) emits SQL of the form `… AND verse = 16` — i.e. an integer literal. MariaDB's loose typing silently coerces VARCHAR to INT (which has incidentally made the canonical numeric verses queryable for years). PostgreSQL is strict: the same query against PG raises `operator does not exist: character varying = integer`, which means **NABRE quotes do not work at all on the PG backend**. Migrating `verse` to `INT` is therefore a prerequisite for the PG cutover, not just cosmetic cleanup.

## Row counts

| Table       | Rows   |
|-------------|-------:|
| `NABRE`     | 35,703 |
| `NABRE_old` | 35,700 |

`NABRE` has 3 more rows than `NABRE_old` overall.

## Anomalous rows: present in BOTH tables (8 rows)

All 8 rows have **identical `text`** in both tables — nothing was changed during the move from `NABRE_old` to `NABRE`. Listed in canonical order:

| book | chapter | verse  | NABRE.verseID | NABRE_old.verseID | text preview |
|-----:|--------:|--------|---------------:|-------------------:|--------------|
|   27 |      11 | `12:1` | 20030          | 20133              | "for your imperishable spirit is in all things!" |
|   28 |      41 | `16a`  | 21337          | 21440              | "judge of disgrace according to my rules," |
|   28 |      41 | `16b`  | 21338          | 21441              | "Not every kind of shame is shameful," |
|   28 |      41 | `20a`  | 21343          | 21446              | "of failing to return a greeting;" |
|   28 |      41 | `20b`  | 21345          | 21448              | "of entertaining thoughts about another woman;" |
|   28 |      41 | `21c`  | 21344          | 21447              | "Of gazing at a man's wife," |
|   28 |      47 | `9b`   | 21484          | 21587              | "With string music before the altar," |
|   28 |      47 | `10b`  | 21485          | 21588              | "So that when the Holy Name was praised," |

These split into two patterns:

- **Sub-verse markers** (7 rows: `16a`, `16b`, `20a`, `20b`, `21c`, `9b`, `10b` — all in Sirach 41 and 47). NABRE editorially divides what other editions render as a single verse. The right home for these markers is the `verseequiv` column (matching how DRB/VGCL Esther 1:1 stores `'1a'`, `'1b'`, … — full label including the verse number).
- **Cross-chapter bridge** (1 row: Wisdom 11 `'12:1'`). The text "for your imperishable spirit is in all things!" is canonically **Wisdom 12:1** in BLPD, CEI2008, and NVBSE, but NABRE editorially places it at the end of chapter 11. We follow the same convention NABRE itself uses for Job 9:35-vs-10:1a: the row is stored as `chapter=11, verse=26` (the previous canonical verse), with `versedescr='12:1'` and `verseequiv='12:1'` recording the canonical citation.

## Anomalous rows: in NABRE_old only (2 rows) — verified relocated, not lost

These two NABRE_old rows have **no string-equal match** in NABRE, but the text has been correctly migrated to a canonical numeric position:

### Job 10 v `'10:1'` — "I loathe my life."

| location           | book | chapter | verse | versedescr | verseequiv | verseID | text preview |
|--------------------|-----:|--------:|-------|-----------|-----------|---------:|--------------|
| `NABRE_old` (old)  |   22 |      10 | `10:1`| `NULL`    | `NULL`    | 15258    | "I loathe my life." |
| `NABRE` (current)  |   22 |       9 | `35`  | `'10:1a'` | `'10:1a'` | 15154    | "I loathe my life." |

NABRE editorially places this content at the end of chapter 9 (matching the printed NABRE and Bible Gateway's NABRE rendering, which footnote-explains: "10:1 *I loathe my life:* these words complete the thought of 9:35"). The `verse` is set to the previous canonical verse number (35) and the canonical citation `10:1a` is recorded in `versedescr` and `verseequiv`. The pair of rows at Wis 9:35 is distinguishable by `versedescr`/`verseequiv`/`verseID`. ✅ Text preserved, canonical citation recorded.

### John 8 v `'7:53'` — "Then each went to his own house,"

| location           | book | chapter | verse  | verseID | text preview |
|--------------------|-----:|--------:|--------|---------:|--------------|
| `NABRE_old` (old)  |   50 |       8 | `7:53` | 30814    | "Then each went to his own house," |
| `NABRE` (current)  |   50 |       7 | `53`   | 30712    | "Then each went to his own house," |

This is the famous *pericope adulterae* (John 7:53–8:11). NABRE_old physically placed the opening verse at `John 8` with the cross-reference label `'7:53'`; NABRE corrects this to its canonical position `John 7:53`. ✅ Text preserved and correctly placed.

## Anomalous rows in NABRE only

**None.** No new anomalies were introduced when migrating from `NABRE_old` to `NABRE`.

## Conclusion

- All 8 anomalous rows in `NABRE` correspond to identical-text rows in `NABRE_old` — nothing changed during transition.
- Both `NABRE_old`-only anomalous rows have been correctly relocated to canonical numeric coordinates in `NABRE`. Text content is preserved.
- We can safely normalize the 8 remaining `NABRE` anomalies and convert `verse` to `INT`. `NABRE_old` is not touched (it remains VARCHAR; the live API does not query it).

## Normalization plan (executed in [PR #118](https://github.com/BibleGet-I-O/endpoint/pull/118))

Applied via `migrations/011-normalize-nabre-verse.sql`:

```sql
-- 7 sub-verse rows: '16a' → verse=16, verseequiv='16a' (etc.)
UPDATE "NABRE"
   SET verseequiv = verse,
       verse      = regexp_replace(verse, '[a-z]+$', '')
 WHERE verse ~ '^[0-9]+[a-z]+$';

-- 1 bridge row: Wisdom 11 v'12:1' — keep editorial placement in ch.11,
-- record canonical citation in versedescr + verseequiv (mirrors the
-- Job 9:35 / 10:1a convention NABRE itself uses).
UPDATE "NABRE"
   SET chapter    = 11,
       verse      = '26',
       versedescr = '12:1',
       verseequiv = '12:1'
 WHERE book = 27 AND chapter = 11 AND verse = '12:1';

-- ALTER the column type (with assertions before/after)
ALTER TABLE "NABRE" ALTER COLUMN verse TYPE INT USING verse::int;
```

Equivalent on MariaDB:

```sql
UPDATE NABRE SET verseequiv = verse, verse = REGEXP_REPLACE(verse, '[a-z]+$', '')
 WHERE verse REGEXP '^[0-9]+[a-z]+$';
UPDATE NABRE SET chapter = 11, verse = '26', versedescr = '12:1', verseequiv = '12:1'
 WHERE book = 27 AND chapter = 11 AND verse = '12:1';
ALTER TABLE NABRE MODIFY verse INT NOT NULL;
```

## Convention for editorial-vs-canonical placement

> Superseded in PostgreSQL by migration `045` (rows at their identity, placement in `printed_chapter` / `verse_label`); kept as the record of the 2026-05 convention, which v3 still follows.

When an edition keeps the canonical chapter:verse citation but moves the verse (or partial verse) to the end of the previous chapter — as NABRE does for Job 10:1a (placed at end of ch.9) and Wis 12:1 (placed at end of ch.11) — we follow the convention NABRE itself uses in the data:

- **`chapter`, `verse`** — record the *editorial* placement: the chapter and verse number under which the edition prints the content (typically the previous canonical verse number).
- **`versedescr`, `verseequiv`** — record the *canonical* citation as a chapter:verse string (`'10:1a'`, `'12:1'`).

This produces a duplicate-of-the-previous-row at `(book, chapter, verse)`, distinguished by `verseID` and the populated `versedescr`/`verseequiv`. Trade-off: a canonical query like `WHERE chapter=12 AND verse=1` will not find the Wis 12:1 row; clients wanting the canonical citation must also check `verseequiv = '12:1'` against verses in ch.11. We accept this in exchange for preserving the edition's editorial intent (which matters for printable layouts and for surfacing footnote markers like NABRE's "*these words complete the thought of 9:35*").
