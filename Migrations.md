# Migrations

The numbered SQL files in `migrations/` of the endpoint repository change the PostgreSQL database (`bibleget_dev`) served by the v4 codebase. This page explains how they are applied and summarizes migrations `019`-`047`, `050` and `052`. Earlier migrations are described on the pages that document their effects (mainly [[Known Data Issues]] and [[Database Schema]]).

The migrations are PostgreSQL SQL and do not run on the legacy v3 MariaDB database. Their data repairs were ported to it separately, by building a copy of each edition table from the repaired PostgreSQL table and swapping it in with one `RENAME TABLE` (the previous table is kept as `<T>_pre_YYYYMMDD`):

| Edition | Ported to v3 | What v3 got |
|---|---|---|
| LUZZI | `015`-`018` | text, provenance, wider title columns, headings (applied to both backends). The formatted text of `020` was deliberately not ported. |
| CEI2008 | `025`, `026` (2026-11-15) | restored verses, wording corrections and headings, as plain text (`text_plain`); `CEI2008_idx` |
| NABRE | `028`, `029` (2026-11-15) | Num 25:19/26:19, section headings, reading order; `NABRE_idx` |
| VGCL | `021` (2026-11-15) | source markup (`<pof>`, `<po>`, `<pol>`, `<speaker>`) replacing the `[ ]` brackets and pseudo-tags; acrostic letters and other headings; `text` widened to `VARCHAR(2000)` |

MariaDB has no `title_position` column, so a mid-verse heading is shown before its verse there. v3 returns the text unchanged; the clients render only the line and inline tags of [[Database Schema]], so a ported text must not introduce other tags. NVBSE and DRB (reading order, `027`) were not ported.

## Applying migrations

### From `052` on: Doctrine Migrations, on deploy

Since `052`, migrations are run by [Doctrine Migrations](https://www.doctrine-project.org/projects/migrations.html), as in the Liturgical Calendar API. Each migration is still a plain SQL file in `migrations/`, named by a class in `src/Migrations/` (`Version052NvbseCopyright` → `052-nvbse-copyright.sql`). Doctrine records the applied ones in the table `doctrine_migration_versions` and runs the pending ones in a single transaction, so a failure applies none of them. The SQL file therefore has no `BEGIN`/`COMMIT` (one that controls a transaction is refused before anything runs); it may hold several statements. A statement that cannot run inside a transaction (`CREATE INDEX CONCURRENTLY`) still has to be applied by hand.

The deploy workflow applies the pending migrations after copying the code: it calls `POST /_ops/migrate` on the deployed API with the `X-Deploy-Token` header, the `DEPLOY_TOKEN` of the server's `.env.staging` / `.env.production` (a secret of the GitHub environment too). The API runs Doctrine and answers with its output; anything but HTTP 200 fails the deploy. `GET /_ops/migrate/status` lists applied and pending migrations. Locally, `composer db:migrate` and `composer db:migrations:status`.

The data half of a migration generated in a private archive (copyrighted text) cannot be run by Doctrine, which has only this repository: apply it by hand before deploying, as for `039`. The public migration that checks it then succeeds on deploy, or fails it with its guard's message.

### `001`-`051`: by hand

`migrations/production-schema.sql` is the **MariaDB-era baseline**: the schema of the tables as they were copied from MariaDB. `migrations/migrate-mariadb-to-pgsql.sh` creates that schema and copies the data.

Migrations `001`-`051` predate Doctrine and are not recorded in `doctrine_migration_versions`. The numbered migrations are **not** part of the baseline. They add the embedding columns, `text_plain` and `title_position`, the markup validator and its per-edition constraints, and the edition data repairs. Apply them in numeric order once the copy script has finished, because several of them change or check the copied data:

```sh
for f in migrations/0[0-9][0-9]-*.sql; do psql -v ON_ERROR_STOP=1 ... -f "$f"; done
```

Ordering matters. For example, `019` creates `bibleget_plain_text()`, which the guards of `020`-`030` use. `025` expects the 1 Chr 1 rows as the import left them, and `030` validates the markup that `020`, `021` and `023` write.

Gaps in the numbering:

- `007`, `009` and `011` were one-time data fills that had already been applied live. They were removed from the repository (endpoint commit `2b0ec41`). What they did is recorded in [[Known Data Issues]] and [[NABRE Verse Anomaly Audit]].
- `014` (dropping the MiniLM column for LaBSE) is a deferred destructive migration. It lives in `docs/future-migrations/` so that applying `migrations/*.sql` cannot run it by accident.
- `049` (stripping personal data from the request logs) is deferred the same way, in `docs/future-migrations/`.

### Guards and idempotency

Every migration from `019` on can be run twice. The data migrations are generated, and every statement is guarded:

- **Rows are found by identity.** An `UPDATE` is keyed on `"verseID"` or on the `bcv` identity (`book, chapter, verse, verseequiv, verseorigin`); since `046` these are `sort_order` and the `<T>_identity` key (`book, chapter, verse, verse_segment, text_tradition, printed_chapter`). It is also guarded on the row's current `text` or `text_plain`, so once the migration has been applied nothing matches.
- **Wording is checked.** Formatting-only migrations (`020`, `023`) also require `bibleget_plain_text(new text)` to equal the current plain text, so they cannot change the wording.
- **Structural migrations check row counts.** `025`, `027` and `028` check the expected row counts and raise an exception (or skip with a `NOTICE`) when the data is not what they were generated from.

Do not edit a generated migration by hand. Regenerate it with the script named in its header. The CEI2008 and NABRE source archives (`BibleGet-I-O/CEI2008-bibbiaedu`, `BibleGet-I-O/NABRE-source`) are private because the texts are copyrighted. The LUZZI and VGCL sources are public mirrors ([Luzzi-Riveduta](https://github.com/BibleGet-I-O/Luzzi-Riveduta), [Clementine-Vulgate](https://github.com/BibleGet-I-O/Clementine-Vulgate)).

### Re-embedding afterwards

Only `embedding_labse`, the default column, tracks `text_hash`. A row is stale when `embedded_text_hash` differs from `text_hash`. The MiniLM `embedding` column is only filled where it is `NULL`. After a migration that changes `text_plain` or adds rows, re-embed in this order:

1. Run `UPDATE "<T>" SET embedding = NULL WHERE text_hash IS DISTINCT FROM embedded_text_hash`.
2. Run `scripts/compute_embeddings.py`, which fills LaBSE for the stale rows.
3. Run `scripts/compute_embeddings.py --column embedding`, which fills MiniLM for the rows nulled in step 1.

Migrations that need this step are marked "yes" in the table below. The others change only layout, headings, `verseID` (`sort_order`), verse-identity columns or constraints, and they carry embeddings and hashes over unchanged.

## Overview: 019-047, 050 and 052

Entries for migrations before `046` use the column names of their time (`verseequiv`, `versedescr`, `verseorigin`, `verseID`), which `046` replaced; see [046](#046-verse-identity-columns).

| # | File | Editions | What it does | Re-embed | PR |
|---|------|----------|--------------|----------|----|
| `019` | `019-add-text-plain-and-title-position.sql` | all | Adds `text_plain` (derived) and `title_position`; adds the plain-text normalizer and the title-position guard | yes (rows whose markup changes the words) | [#173](https://github.com/BibleGet-I-O/endpoint/pull/173) |
| `020` | `020-luzzi-formatted-text.sql` | LUZZI | Formatted text (poetic lines, italics); 4 mid-verse headings | no | [#173](https://github.com/BibleGet-I-O/endpoint/pull/173) |
| `021` | `021-vgcl-source-markup.sql` | VGCL (+ all: `text` widened) | Source markup stored as tags and headings; Sir 1:1 restored; `text`/`text_plain` widened to 2000 | yes | [#176](https://github.com/BibleGet-I-O/endpoint/pull/176) |
| `022` | `022-embedding-text-without-psalm-superscriptions.sql` | NABRE, LUZZI, VGCL | `bibleget_embedding_text()`: psalms embedded without their superscription | yes (rows marked stale) | [#176](https://github.com/BibleGet-I-O/endpoint/pull/176) |
| `023` | `023-cei2008-formatted-text.sql` | CEI2008 | Poetic layout and section headings from bibbiaedu.it | no | [#179](https://github.com/BibleGet-I-O/endpoint/pull/179) |
| `024` | `024-rebuild-in-order-function.sql` | (function) | `bibleget_rebuild_in_order()` | no | [#179](https://github.com/BibleGet-I-O/endpoint/pull/179) |
| `025` | `025-cei2008-restore-verses.sql` | CEI2008 | 52 verses restored, merged/misnumbered verses split; table rebuilt in reading order | yes | [#179](https://github.com/BibleGet-I-O/endpoint/pull/179) |
| `026` | `026-cei2008-wording-corrections.sql` | CEI2008 | 373 rows corrected to the published wording | yes | [#179](https://github.com/BibleGet-I-O/endpoint/pull/179) |
| `027` | `027-rebuild-editions-in-reading-order.sql` | NABRE, VGCL, NVBSE, DRB, LUZZI, BLPD | Blocks appended after Revelation moved back; `verseID` renumbered 1..n | no | [#179](https://github.com/BibleGet-I-O/endpoint/pull/179) |
| `028` | `028-nabre-numbers-25-19-26-19.sql` | NABRE | Num 25:19 relabelled, missing 26:19 restored | yes (one new row) | [#181](https://github.com/BibleGet-I-O/endpoint/pull/181) |
| `029` | `029-nabre-section-headings.sql` | NABRE | 3,432 verses get their section headings back (62 mid-verse) | no | [#181](https://github.com/BibleGet-I-O/endpoint/pull/181) |
| `030` | `030-markup-validator.sql` | all | `bibleget_markup_ok()` and a `<T>_markup_check` constraint on every edition | no | [#182](https://github.com/BibleGet-I-O/endpoint/pull/182) |
| `031` | `031-idx-verses-count-and-cei-psalm-embeddings.sql` | VGCL, DRB, CEI2008 | Recomputes `verses_count` in `VGCL_idx`/`DRB_idx`; marks 53 CEI2008 psalm rows stale | yes (53 CEI2008 rows) | [#183](https://github.com/BibleGet-I-O/endpoint/pull/183) |
| `032` | `032-cei2008-esther-formatted-text.sql` | CEI2008 | Esther layout, now that the formatter splits each page into its Greek and Hebrew halves (4 rows) | no | [#183](https://github.com/BibleGet-I-O/endpoint/pull/183) |
| `033` | `033-cei2008-esther-variant-signs.sql` | CEI2008 | Restores the variant signs `⌈ ⌉ ⊥` in 31 Esther rows | yes (31 rows) | [#183](https://github.com/BibleGet-I-O/endpoint/pull/183) |
| `034` | `034-variant-signs-out-of-text-plain.sql` | all (CEI2008) | `bibleget_plain_text()` drops `⌈ ⌉ ⊥`; the 207 affected rows' `text_plain` is re-derived | yes (207 CEI2008 rows) | [#183](https://github.com/BibleGet-I-O/endpoint/pull/183) |
| `035` | `035-nabre-idx-by-verse-number.sql` | NABRE | `NABRE_idx` counts and last verses by verse number (fixes `Wis11:26`, `John7:53`); aborts on any non-integer `*_idx` token | no | (printed-label PR) |
| `036` | `036-requests-log-query-text.sql` | (request log) | `requests_log*."QUERY"` and `create_yearly_log_table()` become `TEXT`: the compiled SQL is now longer than 255 characters | no | [#188](https://github.com/BibleGet-I-O/endpoint/pull/188) |
| `037` | `037-nabre-sirach-printed-order.sql` | NABRE | Sir 33:20a, 21, 20b and 41:14b, 15, 14a in printed order (`"verseID"` permuted within each passage) | no | (#185 PR) |
| `038` | `038-cei2008-esther-repairs.sql` | CEI2008 | Esther: 12 damaged rows get bibbiaedu.it's text, 8:2 (both texts) and Hebrew 9:30 inserted, table rebuilt in reading order, Esther index fixed | yes (15 rows, both columns) | [#190](https://github.com/BibleGet-I-O/endpoint/pull/190) |
| `039` | `039-blpd-text-from-archive.sql` (+ private data half) | BLPD | Text checked against vatican.va: 300 wording fixes, 18 chapters realigned, Job 42 / Is 65-66 / Jr 51-52 added, Greek Esther; `BLPD_idx` rebuilt | yes (864 rows) | (BLPD PR) |
| `040` | `040-blpd-headings.sql` (+ private data half) | BLPD | Section headings (1,296) and Psalm 119's stanza letters (22) from vatican.va into `title1`-`title3`, 23 mid-verse | no | (BLPD headings PR) |
| `041` | `041-nvbse-text-from-archive.sql` (+ private data half) | NVBSE | Checked against vatican.va: 21 merged verses restored, import damage repaired, vatican.va's conventions (ae/oe, curly quotes, em dashes), Dn 3:91-100 numbers to `verseequiv`; `NVBSE_idx` rebuilt | yes (~20,500 rows) | (NVBSE PR) |
| `042` | `042-inline-verses.sql` (+ private data halves for NVBSE, BLPD) | NVBSE, BLPD, DRB | Verses merged into the verse before split into rows of their own (NVBSE 13, BLPD 2, DRB 2), NVBSE 1 Par 11:40 (stored as 0) and DRB Wis 18:25 (numbered 26) relabelled; in place, indexes updated | yes (~34 rows) | (042 PR) |
| `043` | `043-keyword-search-unaccent.sql` | all | `unaccent` and `bibleget_<cfg>` text search configurations; `*_text_plain_fts` rebuilt on them (keyword search ignores accents and ligatures, #196) | no | #199 |
| `044` | `044-placement-columns.sql` | all | `printed_chapter`, `verse_label`, `omitted` on every edition table | no | (step 2 PR) |
| `045` | `045-placement-data.sql` (+ private data half for BLPD) | NABRE, CEI2008, LUZZI, BLPD | NABRE's four rows at their identity with placement; omitted verses normalized (CEI2008 16, NABRE 17, LUZZI 16, BLPD 2 new rows) | omitted rows lose theirs; a few changed rows | (step 2 PR) |
| `046` | `046-verse-identity-columns.sql` | all (+ `biblebooks_codes`, function) | `verseequiv`/`versedescr` sorted into `verse_segment`, `alt_ref`, `acrostic`, `verse_label`; `verseorigin` → `text_tradition`, `"verseID"` → `sort_order`; `<T>_identity` key; `biblebooks_codes`; VGCL/DRB Esther slips (#184) | no | [#202](https://github.com/BibleGet-I-O/endpoint/pull/202) |
| `047` | `047-nabre-esther-slips.sql` | NABRE | Greek Esther E:21 moved to 8:12v; 10:3e relabelled F:5 | no | [#203](https://github.com/BibleGet-I-O/endpoint/pull/203) |
| `050` | `050-latin-psalms-book-names.sql` | `biblebooks_fullname` | Latin names of the Psalms: `Psalmi`, `Psalmus`, `Psalmo` beside `Psalmorum` (#212) | no | [#213](https://github.com/BibleGet-I-O/endpoint/pull/213) |
| `052` | `052-nvbse-copyright.sql` | `versions_available` | NVBSE: copyrighted by the Libreria Editrice Vaticana, year 1986 (the vatican.va text is the *editio typica altera*; 1979 was the first typical edition) | no | [#225](https://github.com/BibleGet-I-O/endpoint/pull/225) |

Dependencies beyond plain numeric order: `020` needs `015`; `025` needs `023` and `024`; `026` keys its rows on identity because `025` renumbers `verseID`; `027` and `028` need `024`; `029` needs `028`.

## 019: `text_plain` and `title_position`

Splits the two jobs of `text` ([#123](https://github.com/BibleGet-I-O/endpoint/issues/123)). `text` stays the formatted text, for rendering. `text_plain` is derived from it by `bibleget_plain_text()`, and keyword search and embeddings read it. The `update_text_hash` trigger sets `text_plain` and hashes it on every write, including a direct write to `text_plain` or `text_hash`, so the two columns cannot drift.

The migration also adds `title_position`, an offset into `text` for a heading that falls inside a verse. The `<T>_title_position_check` constraint (`bibleget_title_position_ok()`) keeps the offset on a token boundary.

Embedding freshness is carried over where `text` and `text_plain` differ only in whitespace. Both models give bit-identical vectors for those. The migration rewrites every row, so run `VACUUM ANALYZE` afterwards. See [[Database Schema#postgresql-only-columns]].

## 020: LUZZI formatted text

Generated by `scripts/repair_luzzi_from_source.py --emit formatted` from `luzzi.txt`. It restores the poetic lines (Psalms only, the only book the source lays out line by line) and the italics into `text` for 2,847 verses, using the NABRE tag set. It also sets `title_position` for the four mid-verse headings. Every update asserts that the new text normalizes back to the current plain text, so `text_plain` and the embeddings do not change. See [[Known Data Issues]] (LUZZI entry).

## 021: VGCL source markup

Generated by `scripts/format_vgcl_from_source.py` from the Clementine Vulgate mirror. It stores the source's `[`…`]` poetry as `<pof>`/`<po>`/`<pol>` and the Song of Songs speakers as `<speaker>`. Acrostic letters and the few headings go into `title1`. In all, 10,898 rows change and 157 get a heading.

The migration also restores the truncated Sir 1:1 (Prologue + verse 1). To fit it, `text` and `text_plain` are widened to `VARCHAR(2000)` in every edition. See [[Known Data Issues]] (VGCL entry).

## 022: Psalms embedded without their superscription

Adds `bibleget_embedding_text(book, text)`, which `compute_embeddings.py` embeds. It is `bibleget_plain_text(text)`, except for a Psalms verse whose superscription stands on its own untagged line before the first poetic line: there the superscription is left out. Quotes and keyword search are unchanged. The affected rows (NABRE 60, LUZZI 114, VGCL 82 per the CHANGELOG) get `embedded_text_hash = NULL` so they are re-embedded. See [[Database Schema#postgresql-only-columns]].

## 023: CEI2008 formatted text and headings

Generated by `scripts/format_cei2008_from_source.py` from the private archive of bibbiaedu.it, the publisher's site and the only digital CEI 2008. CEI2008 had been imported as flat text.

- **Poetic layout.** The site's line breaks are stored in the NABRE tag set: `<po>`/`<poi>` by indentation, with `f`/`l` variants at stanza starts and ends. Lead-ins ending in `:` and psalm superscriptions stay untagged lines.
- **Headings.** 552 verses get section headings in `title1`-`title3`. The site has headings only for Gen, Ex, Lv, Nm and Psalms; psalm acrostic letters are included.
- **Mid-verse headings.** Three of them use `title_position`: Gen 2:4, and the acrostic letters in Ps 10:8 and Ps 37:28.
- **Wording is left alone.** Like `020`, the migration may not change the wording. Where the site's wording differs only slightly (spacing, stress accents, Sirach's `⊥`), the site's layout is put onto our characters. Larger differences, and rows missing on either side, are left for review in the archive's reports. Those include Esther and the damaged 1 Chr 1, which `025` then repairs.

## 024: `bibleget_rebuild_in_order()`

A PL/pgSQL function that rebuilds an edition table with `"verseID"` renumbered 1..n in a given order and the rows physically written in that order. Columns, constraints, indexes (including HNSW), triggers and the `verseID` sequence are carried over. It is used by `025`, `027` and `028`. See [[Stored Procedures#bibleget_rebuild_in_order]].

## 025: CEI2008 verses restored

Generated by `scripts/repair_cei2008_from_source.py --emit structure`. Structure (which verses exist and what each contains) was checked against the 1974 CEI text on vatican.va; the wording follows bibbiaedu.it. The migration fixes verses that the original import lost, merged or misnumbered, inserting 52 rows:

| Case | Fix |
|------|-----|
| 1 Chr 1 | The import had kept 9 rows of fragments from later in the chapter as verses 1-9. They are replaced by the chapter's 54 verses (9 rows rewritten, 45 inserted) |
| 1 Sam 1:17 / 2:17 | 2:17 had been appended to 1:17. It is split off and inserted in chapter 2 |
| Num 25:19 | "Dopo il flagello" had been stored as a `[25,19 …]` prefix of 26:1. It becomes its own row 25:19 |
| Rev 22:21 | Missing; inserted |
| Is 10:17-19, Sir 28:24-25, Sir 43:16-17 | CEI 2008 reorders half-verses here (Is 10:17, 18a, 19, 18b; Sir 28:24a, 25b, 24b, 25a; Sir 43:17a, 16, 17b). The halves are stored as lettered rows in reading order (see [[Lettered Sub-Verses]]) |
| Job 31:35-40 | CEI 2008 reads 38, 39, 40a, 35, 36, 37, 40b. The import had numbered these rows 35-41, with "a"/"b" glued into the text. They are renumbered and identified by content |
| Job 30:3/4, Jas 5:2/3, Rom 9:11/12 | Words attached to the neighbouring verse are moved back |
| Sir 17:9/10 | The texts of the two rows were swapped |
| Bar 5:9 / 6:1 | The superscription of the Letter of Jeremiah had been appended to 5:9. It becomes 6:1's heading, as in VGCL |

The table is then rebuilt in reading order with `bibleget_rebuild_in_order()`. This also moves back the rows the import had appended after Revelation: Ps 119:82-176, Rev 15:4 and all of Esther (its internal order is unchanged). The table ends with 35,720 rows, `verseID` 1-35,720. `CEI2008_idx` is recomputed for the affected books, except Esther.

## 026: CEI2008 wording corrections

Generated by `scripts/repair_cei2008_from_source.py --emit wording`. In 373 rows, the site's words, editorial marks (`⌈ ⌉`, `⊥`), dashes and spacing are adopted, e.g. a name corrected from Bersabea to Betsabea. Where a stress accent is the only difference, ours is kept.

Rows changed by `025` are not touched, and neither is Esther, which is left for a separate review. Rows are keyed on the verse's identity rather than `verseID`, which `025` renumbers. Ps 25:5's acrostic letter "Vau", typed by the site as a word of the verse, is dropped, because the verse already has a heading and a verse can hold only one heading position ([#177](https://github.com/BibleGet-I-O/endpoint/issues/177)).

## 027: Other editions rebuilt in reading order

A scan of every edition found blocks of rows that the imports had appended after Revelation. These blocks sorted after the end of the Bible in `verseID` and sat at the end of the heap. `027` moves each block back with `bibleget_rebuild_in_order()`:

| Edition | Block | Moved to |
|---------|-------|----------|
| NABRE | Esther, 270 Greek sub-verse rows | after the rest of Esther |
| VGCL | Esther, 261 Greek rows | after the rest of Esther |
| NVBSE | Ezek 40:43b; Esther, 167 Hebrew rows | after 40:43a; after the rest of Esther |
| DRB | Isaiah + Jeremiah, 2,655 rows; Esther, 174 Greek rows | after Sirach (the Douay order); after the rest of Esther |

DRB keeps 1-2 Maccabees after Malachi, which is that edition's own order. LUZZI and BLPD were in order but had gaps in `verseID`, so they are renumbered 1..n. DIVCOM was already contiguous. Each block is checked first (expected book and row count). If the check fails, the edition is skipped with a `NOTICE`. Each moved block keeps its internal order; the interleaving of Esther's Hebrew and Greek rows is a separate question (see [[Esther Greek and Hebrew Variants]]).

## 028: NABRE Num 25:19 / 26:19

Found while lining NABRE up with the publisher's SCML files. The row "After the plague" (NAB 25:19, which the NABRE prints at the head of chapter 26) was stored as 26:19, and the real 26:19 ("The sons of Judah…") was missing. The row is relabelled 25:19, 26:19 is inserted, NABRE is rebuilt in reading order, and `NABRE_idx` is recomputed for Numbers. The new row has no embedding until `compute_embeddings.py` runs.

## 029: NABRE section headings

Generated by `scripts/nabre_headings_from_scml.py` from the publisher's SCML files (private archive `BibleGet-I-O/NABRE-source`). The 2015 import had dropped every heading. 3,432 verses now carry them in `title1`-`title3`. They include book divisions, section headings, bold run-in headings, psalm subtitles, and psalm stanza numerals and acrostic letters.

- **Mid-verse headings.** 62 headings fall inside a verse and get a `title_position`, e.g. Tob 3:11. These updates are also guarded on `md5(text)`.
- **Psalm stanza numerals.** In 41 psalms the numeral that follows the superscription is stored with the headings before verse 1, because a verse has only one `title_position` ([#177](https://github.com/BibleGet-I-O/endpoint/issues/177)).
- **Esther.** Esther's Greek additions are matched to NABRE's lettered sub-verses.

Only titles change; `text` and the embeddings do not.

## 030: Markup validator

Adds `bibleget_markup_ok(text)` and a `<T>_markup_check` constraint, `CHECK (bibleget_markup_ok(text))`, on every edition. A verse whose markup is malformed is now rejected on `INSERT`/`UPDATE`. The constraint is added `NOT VALID` and then validated table by table, so no table is scanned while `ACCESS EXCLUSIVE` locks are held. `bibleget_rebuild_in_order()` copies it like every other `CHECK` constraint.

Before adding the constraint, the migration fixes 10 NABRE rows that had a stray line break inside a tag pair, left over from the 2015 SCML conversion: Gen 3:18, 9:27, 48:16; Ps 71:18, 81:8, 86:2, 144:10; Sg 3:10; Lk 1:74; 2 Tm 3:9. Only whitespace moves, so their embeddings are unchanged.

`scripts/markup.py` is the Python mirror of the check, used by the data generators to refuse malformed output. The rules are on [[Database Schema#allowed-markup-in-text]].

## 031: VGCL/DRB `verses_count`; stale CEI2008 psalm embeddings

`VGCL_idx` and `DRB_idx` had `verses_count` NULL for every book on staging, because `migrate-mariadb-to-pgsql.sh` copied these two idx tables without the column (the script is fixed). 031 recomputes it from the verse rows (distinct verse numbers per chapter, as `025`/`028` do); the result is identical to MariaDB for all 146 books.

It also marks 53 CEI2008 psalm rows for re-embedding: `023` put their superscriptions on their own line, which `022`'s rule leaves out of the embedding, but `text_hash` didn't change, so they had never been re-embedded.

## 032: CEI2008 Esther layout

bibbiaedu.it prints each Esther chapter twice under the same verse labels: the Greek text (with the lettered additions) first, then the Hebrew. `scripts/format_cei2008_from_source.py` kept only the last block, so `023` skipped Esther. It now splits each page where the numbering starts over and matches each half only to rows of that `verseorigin`; `--books Est` generated 032. Esther is prose, so only 4 rows change. 11 rows still don't line up, all damaged by the 2015 import ([#185](https://github.com/BibleGet-I-O/endpoint/issues/185)).

## 033: CEI2008 Esther variant signs

Restores CEI 2008's signs for Nova Vulgata variants (`⌈ ⌉ ⊥`, explained in [Bible Editions](Bible-Editions#cei-2008s-variant-signs)) in 31 Esther rows, generated with `--books Est --adopt-signs`: the rows whose wording differs from the site only in those signs, the `[ ]` or `*` the import wrote for them, `« »` for the site's straight quotes, and spacing. Each row gets the site's text, guarded on its current `text_plain`. Est 1:3, which differs by a word, is left for review.

## 034: Variant signs out of `text_plain`

`bibleget_plain_text()` now drops `⌈`, `⌉` and `⊥` (before collapsing whitespace), and the Python mirrors in the generators do the same. `text` keeps the signs. Keyword search, `text_hash` and the embeddings work on `text_plain`, where the signs only got in the way: they shifted short verses' vectors (cosine 0.96-0.98 under LaBSE, 0.84-0.93 under MiniLM between a verse with and without them) and broke exact phrases across a sign. The 207 CEI2008 rows that have them are re-derived (`SET text = text` fires the trigger), so their `text_hash` changes and their LaBSE embeddings become stale; `embedding` (MiniLM) is cleared. Re-run `compute_embeddings.py` for both columns afterwards.

The CEI2008 generators now compare wording on the visible text with the signs (`visible()`), so a difference in the signs alone is still detected; 032 and 033 regenerate byte for byte.

**v3 note:** CEI2008 was ported to the v3 MariaDB from `text_plain`. A future port would lose the signs; port `text` with its tags removed instead.

## 035: NABRE index by verse number

A reference selects a verse by the number the edition prints, so the index has to count NABRE's Wis 12:1 (stored after 11:26, `verseequiv = '12:1'`) and Job 10:1a (stored after 9:35) in their own chapters, and John 7:53 in chapter 7. 035 recomputes `verses_count` (distinct verse numbers per chapter, as in 031) and `verses_last` for every NABRE book except Esther, whose index has its own layout. On staging it changed books 17 (Tob 6 count), 22 (Job 9-10 counts), 27 (Wis 11 last `12:1` → 26; counts), 28 (Sir 33/41/47 counts, where lettered rows had been counted) and 50 (John 7 last 52 → 53; counts). It then aborts if any `*_idx` table has a token in `verses_last` or `verses_count` that is not a whole number. Stored rows don't change: the versification snapshots still match.

## 036: Request log `QUERY` as `TEXT`

The request log stores each quote's compiled SQL in `"QUERY"`, and the rate limiter counts identical values. Since references select verses by their printed label (`src/Util/PrintedLabel.php`), the SQL of a single verse is longer than 255 characters, the width of the yearly tables' column (the legacy `requests_log` had 150), so the INSERT would fail every request that isn't whitelisted. 036 widens the column on every `requests_log*` table and recreates `create_yearly_log_table()` so new years get `TEXT`. Apply it before deploying #188. The test schema creates the log table in the old shape and CI applies 036 after it, so the integration test reproduces the failure without the migration.

## 037: NABRE Sirach in printed order

NABRE prints Sir 33:20a, 21, 20b and 41:14b, 15, 14a; the rows were stored in numeric order. The text of each row was already right for its label (checked against the SCML), so 037 only reorders: within each passage it takes the rows' own `"verseID"`s, sorted, and hands them out in printed order, through negative values so the primary key never holds a duplicate. Rows are found by label, so the same SQL works on the v3 MariaDB copy (adapted syntax) and re-running it changes nothing. Text, hashes and embeddings are untouched; the heading on 41:14b stays with its row, which now comes first.

## 038: CEI 2008 Esther repairs

Generated by `scripts/repair_cei2008_esther.py` from the bibbiaedu.it archive (it reuses `format_cei2008_from_source.py`'s parser, which splits each Esther page into its Greek and Hebrew blocks). Eleven rows had been damaged by the 2015 import: cut short, mostly right before an accented letter ("pur", "Purìm"), or with the next verse's text appended or spliced in (1:5 HEBREW, 7:4 GREEK, 8:1 GREEK); 1:3 GREEK had a stray word, and 8:2 (both texts) and Hebrew 9:30 had no row. 038 sets the 12 rows to the site's formatted text (guarded on their current text, MiniLM embedding cleared), inserts the 3 verses next to their neighbours of the same `verseorigin`, rebuilds CEI2008 in reading order (35,720 → 35,723 rows) and updates Esther's `verses_count`, whose first half lacked 8:2 and 9:30. It does nothing once Hebrew 8:2 exists. Re-embed CEI2008 afterwards with both columns.

## 039: BLPD from the BLPD-vatican archive

BLPD was checked verse by verse against vatican.va (archive/ESL0506) in the private archive [BibleGet-I-O/BLPD-vatican](https://github.com/BibleGet-I-O/BLPD-vatican): wording corrections, chapters realigned to vatican.va's verse division, the five chapters missing since the import, and a Greek text of Esther (see [[Known Data Issues]]). The text is licensed, not public, so 039 has two halves: the data half, generated in that archive (`scripts/migration.py` → `migrations/039-blpd-from-archive.sql`), replaces BLPD's rows in reading order and keeps each row's embeddings when its text is unchanged; the public half (`migrations/039-blpd-text-from-archive.sql` here) refuses to run unless the table holds exactly that content (row count 35,735 and an md5 over the rows in order), then rebuilds `BLPD_idx` (Esther listed twice, as for NABRE and NVBSE). Apply the private half first, then the public one, then re-embed BLPD (both columns).

## 040: BLPD section headings and Psalm 119's stanza letters

vatican.va prints BLPD's headings: higher-level ones (`Enunciado`) and section headings (`Titulointerior`), plus Psalm 119's stanza letters as paragraphs of their own. The archive's `scripts/headings.py` places them on the verse they introduce, in printed order in `title1`-`title3`, or with a `title_position` where a heading interrupts a verse (23 verses; positions checked like `bibleget_title_position_ok()`). A heading printed at the end of a page belongs to the next chapter's first verse; "SALMO n" and book/chapter titles are left out; the letters are stored without brackets ("Bet"), as NABRE and CEI 2008 store theirs. vatican.va's misprints in headings are corrected (listed in the archive's `reports/heading-fixes.tsv`). As for 039, the data half is private and the public half checks the result (1,245 rows, md5). No re-embedding: headings aren't part of the embedded text.

## 041: NVBSE from the NVBSE-vatican archive

As 039 for BLPD: NVBSE was checked verse by verse against the Nova Vulgata on vatican.va in the private archive [BibleGet-I-O/NVBSE-vatican](https://github.com/BibleGet-I-O/NVBSE-vatican) (see [[Known Data Issues]]). The data half, generated there (`scripts/migration.py` → `migrations/041-nvbse-from-archive.sql`), replaces NVBSE's rows in reading order (35,857 → 35,878) and keeps a row's embeddings when its text is unchanged; the public half refuses to run unless the table holds exactly that content (row count and md5), then rebuilds `NVBSE_idx`. About 20,500 rows change text (mostly the spelling conventions), so re-embed NVBSE with both columns afterwards.

## 042: verses printed inline

Reviewing [#185](https://github.com/BibleGet-I-O/endpoint/issues/185)'s remaining items turned up verses stored inside the previous verse's row. vatican.va prints some verse numbers inline, before a lowercase word ("... ad bella procedere, 46 sescenta ..."); the 2015 import kept the two verses in one row, and the archive comparisons of 039/041 parsed the page the same way, so they saw no difference. Scanning every edition for the next verse's number inside a verse found them; DRB, where a merge can leave no number, was compared with drbo.org in every chapter whose numbering differs from VGCL's. Unlike 039/041, 042 changes only the rows concerned (a split row keeps its first part; a new row right after it gets the rest, and the later verseIDs shift once), so BLPD's headings (040) and the other rows' embeddings stay. The NVBSE and BLPD data halves are in their private archives (`migrations/042-*-inline-verses.sql`, generated by `scripts/migration_inline.py`); the public half checks their md5, fixes DRB and updates the three indexes. Shifting the verseIDs rewrites most of a table's rows and their vector-index entries: the NVBSE and BLPD data halves took about 15 minutes on staging.

## 044/045: placement columns and omitted verses

Step 2 of the plan in [[Design Verse Rendering Modes]]. `044` adds `printed_chapter`, `verse_label` and `omitted` to every edition table (idempotent; CI and docker-compose apply it to the test database). `045` moves NABRE's Wis 12:1 and the first part of Job 10:1 to their identity (12:1 and 10:1) with where NABRE prints them recorded, labels the rest of Job 10:1 `''` and John 7:53 as printed under chapter 8, and turns the omitted-verse placeholders into rows with empty text and `omitted = true` (see [[Known Data Issues]]). Rows are selected by key and guarded by `md5(text)` or the placeholder pattern; the counts are checked. BLPD's two new rows (1 Kgs 15:6, 15:32) come from the private BLPD-vatican archive (`migrations/045-blpd-omitted-verses.sql`, applied first; `045` checks its md5). On staging the three files ran in one transaction in about six minutes (the BLPD verseID shift). The legacy v3 MariaDB gets only the text cleanup of the placeholders (no schema change).

## 046: verse-identity columns

[#184](https://github.com/BibleGet-I-O/endpoint/issues/184). `verseequiv`, `versedescr` and `verseorigin` each held two or three kinds of value (a survey of staging, 2026-11-16). On every edition table in `versions_available`, `046` sorts each value by its shape into a column named for what it holds, counting every move and raising on any value no rule claims:

| Old value | New column |
|---|---|
| `verseequiv` `'4a'`, `'17aa'` | `verse_segment` `'a'`, `'aa'` (the printed letter only; its number must equal `verse`) |
| `verseequiv` `'(9,22)'` (CEI2008 Psalms), bare numbers (Dan 3:91-100 in NVBSE and BLPD, NABRE Sir 41:15) | `alt_ref` |
| `versedescr` `'11:2'` (DRB, VGCL Greek Esther: the Vulgate position) | `alt_ref` |
| `versedescr` `'A:1'` … (NABRE Esther) | `verse_label` |
| `versedescr` letter names (`Alef`, BLPD's `[Alef] `) | `acrostic` (brackets and spaces stripped) |
| a heading that is only a letter name in the edition's spelling (LUZZI Ps 119, NABRE Ps 37 and 119, VGCL Ps 118 and Lam 1-4; CEI2008, BLPD) | `acrostic` as well; the heading stays. Counted per chapter (22; 66 for Lam 3; VGCL Lam 1 has 21; CEI2008 Ps 9 has 10 and Ps 10 has 7, the two halves of one alphabet) |
| `''` | `NULL` (an import leftover) |
| `verseorigin` | `text_tradition` (added, all `NULL`, to LUZZI and DIVCOM) |
| `"verseID"` | `sort_order` (still the primary key) |

Dropped: NABRE's `versedescr` `12:1` (Wis 12:1) and `10:1a` (Job 10:1), duplicates of `verse_label`; CEI2008's `[16]` on Mk 7:16 (an omitted verse since `045`) and `Ain` on Ps 10:9 and 37:29 (copies of the letter printed mid-verse in 10:8 and 37:28); BLPD's `[He] ` on Ps 119:32, one verse before its stanza and heading at 119:33.

First it corrects two Greek Esther import slips that the guards caught: VGCL's A:13-17 (`1n`-`1r`, Vulgate 12:2-6), stored at 1:2-1:6, move to 1:1; DRB's 4:8 additions (Vulgate 15:2-3), labelled `13a`/`13b`, become `8a`/`8b` (see [[Known Data Issues]]).

Then: `verseequiv` and `versedescr` are dropped; `<T>_text_tradition_check` replaces the `verseorigin` check, and `verse_segment`, `alt_ref`, `acrostic` get `CHECK (col <> '')`; the unique index `<T>_identity` on `(book, chapter, verse, verse_segment, text_tradition, printed_chapter)` `NULLS NOT DISTINCT` replaces `<T>_bcv` (a unique index rather than a constraint, because `bibleget_rebuild_in_order()` recreates indexes); `bibleget_rebuild_in_order()` is recreated on `sort_order`; and the new table `biblebooks_codes` gets the USFM and OSIS code of the 73 books (see [[Database Schema]]).

Nothing printed changes: an md5 digest of (order, book, chapter, verse, text, headings, `title_position`) per table, taken after the two corrections, is compared before and after the conversion, so embeddings stay fresh. One transaction; a table without `"verseID"` is skipped, so it can be run twice. Code and migration ship together: the API's responses carry `verse_segment`, `alt_ref`, `acrostic`, `text_tradition`, and the quote parameter `preferorigin` is `text_tradition` on v4. The v3 MariaDB tables are unchanged (they keep the old columns, and v3 keeps `preferorigin`).

## 047: NABRE Esther slips

Two import slips in NABRE's Greek Esther, shown by the versification snapshot regenerated after `046` (which put NABRE's printed labels in `verse_label`): Addition E:21 (8:12v) was stored in chapter 9, between 8:12u and 8:12x, so a Greek quote of Est 8:12 missed it and one of 9:12 returned it; and 10:3e was labelled F:4, the label of 10:3d. `047` moves E:21 to 8:12v and relabels 10:3e F:5. Rows are found by key and label and each result is checked; no text or reading order changes; idempotent. Snapshots updated.

## 050: Latin names of the Psalms

[#212](https://github.com/BibleGet-I-O/endpoint/issues/212). Book names are matched exactly (accents folded), and the Latin name of book 23 was only `Psalmorum`, so a Latin lectionary citation such as `Psalmo 15 (16), 1-2a` (the ablative, "ex Psalmo") was rejected as an unknown book. `050` sets the Latin cell of `biblebooks_fullname` to `Psalmorum | Psalmi | Psalmus | Psalmo`; `Psalmus` is the Nova Vulgata's heading (`PSALMUS 51 (50)`). `Psalmi` is already the Croatian and Romanian name of the same book, so nothing is shadowed. Guarded on the current value, so a second run, or a cell edited by hand since, changes nothing. `tests/fixtures/biblebooks.sql` matches the table after it, so `BibleBooksIntegrityTest` checks the new names. The v3 MariaDB table is unchanged.
