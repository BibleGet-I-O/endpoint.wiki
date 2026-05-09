# NABRE `verse` Column Anomaly Audit

The `NABRE.verse` column is `VARCHAR(5)` in both MariaDB and PostgreSQL, while every other edition uses `INT`. This page audits the rows that motivated that choice and verifies nothing was lost when the data went from the legacy `NABRE_old` table to the current `NABRE` table.

Audit performed: **2026-05-09** (live data on `catholicdigitalcommons.org`, MariaDB).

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
- **Cross-chapter bridge** (1 row: Wisdom 11 `'12:1'`). The text "for your imperishable spirit is in all things!" is **Wisdom 12:1** in BLPD, CEI2008, and NVBSE. NABRE stored it at `chapter=11` with the verse field literally `'12:1'` — looks like an import mishap that preserved the cross-reference label as a string. There is currently no `Wis 12:1` row in NABRE chapter 12 (which jumps from a missing v.1 to v.2), so this row should be relocated to `chapter=12, verse=1`.

## Anomalous rows: in NABRE_old only (2 rows) — verified relocated, not lost

These two NABRE_old rows have **no string-equal match** in NABRE, but the text has been correctly migrated to a canonical numeric position:

### Job 10 v `'10:1'` — "I loathe my life."

| location           | book | chapter | verse | verseID | text preview |
|--------------------|-----:|--------:|-------|---------:|--------------|
| `NABRE_old` (old)  |   22 |      10 | `10:1`| 15258    | "I loathe my life." |
| `NABRE` (current)  |   22 |       9 | `35`  | 15154    | "I loathe my life." |

In NABRE, this text is stored as `Job 9:35` — appearing **as a second row alongside the canonical `Job 9:35`**:

```
verseID 15153 | chapter=9 | verse=35 | "that I might speak without being afraid of him."
verseID 15154 | chapter=9 | verse=35 | " I loathe my life."
```

The pair is unique-keyed only by `verseID`, so the canonical query `WHERE chapter=9 AND verse=35` returns both rows in chapter order. ✅ Text preserved. (Note: the duplicate `verse=35` without a `verseequiv` discriminator is a separate small inconsistency that probably warrants a follow-up, but is out of scope for this normalization.)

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

-- 1 bridge row: Wisdom 11 v'12:1' → Wisdom 12:1
UPDATE "NABRE" SET chapter = 12, verse = '1'
 WHERE book = 27 AND chapter = 11 AND verse = '12:1';

-- ALTER the column type (with assertions before/after)
ALTER TABLE "NABRE" ALTER COLUMN verse TYPE INT USING verse::int;
```

Equivalent on MariaDB:

```sql
UPDATE NABRE SET verseequiv = verse, verse = REGEXP_REPLACE(verse, '[a-z]+$', '')
 WHERE verse REGEXP '^[0-9]+[a-z]+$';
UPDATE NABRE SET chapter = 12, verse = '1'
 WHERE book = 27 AND chapter = 11 AND verse = '12:1';
ALTER TABLE NABRE MODIFY verse INT NOT NULL;
```
