# Known Data Issues

Documented data gaps and structural inconsistencies across Bible editions. This page tracks issues that need attention when importing, validating, or maintaining edition data.

Status legend: ✅ resolved · ⚠️ open · 🔍 needs investigation. Last verified on **2026-05-09** (LUZZI and VGCL entries: **2026-11-14**) against both the legacy MariaDB database (`biblegetio`) and the migrated PostgreSQL database (`bibleget_dev`).

Unless noted otherwise, every issue below was reproduced in **both** backends — the PG migration preserved row counts exactly across all 8 editions but inherited the data quality issues. Migration-specific regressions are called out under "PostgreSQL migration regressions" at the bottom.

## ✅ NVBSE: Empty Index Table (resolved)

The `NVBSE_idx` table has been regenerated and now contains the expected 73 rows (one per book). The original regeneration call was:

```sql
CALL generate_bible_idx('NVBSE', 'NVBSE_idx', 'LATIN');
```

## ✅ NABRE: Missing Verses in Daniel Chapters 13–14 (could not reproduce)

Re-verified on 2026-05-09: NABRE Daniel chapter 13 has 64 contiguous verses (1–64) and chapter 14 has 42 contiguous verses (1–42). No gaps. The original report appears to have been incorrect or based on a stale snapshot. No action needed.

## ⚠️ BLPD: Greek Esther Additions Still Missing

BLPD Esther stores 10 chapters / 167 verses, **all tagged `verseorigin = 'HEBREW'`**. The Greek additions (typically chapters A–F, ~107 additional verses in NABRE/NVBSE) are still not imported.

For comparison (verses per edition for book 19):

| Edition  | HEBREW | GREEK | Total |
|----------|-------:|------:|------:|
| BLPD     |    167 |     0 |   167 |
| CEI2008  |    165 |   253 |   418 |
| NABRE    |    167 |   270 |   437 |
| NVBSE    |    167 |   282 |   449 |

The `verseorigin` tagging itself has been applied (an improvement over the original report) — only the Greek text still needs to be imported.

## ✅ LUZZI: Non-Standard idx Schema (resolved 2026-05-09)

`LUZZI_idx` previously carried an extra `book_consecutive int(11) auto_increment` column not present in other idx tables (e.g. `CEI2008_idx`). The same anomaly had also been imported into PostgreSQL's `NVBSE_idx` even though MariaDB's `NVBSE_idx` never had it. The column was dead weight — no API or client code ever read it.

Resolved on 2026-05-09 in [PR #118](https://github.com/BibleGet-I-O/endpoint/pull/118):

- MariaDB `LUZZI_idx`: dropped `book_consecutive` and the redundant `UNIQUE KEY book`, promoted `book` to `PRIMARY KEY`.
- PostgreSQL `LUZZI_idx` and `NVBSE_idx`: same shape change via `migrations/010-drop-book-consecutive.sql` (idempotent — checks for the column before altering).
- `production-schema.sql`, `migrate-mariadb-to-pgsql.sh`, and `007-repopulate-nvbse-idx.sql` updated to use the standard idx schema (`book` as `PRIMARY KEY`, no `book_consecutive`).

## ✅ NABRE: `verse` Column Is VARCHAR (resolved 2026-05-09)

The NABRE table previously used `VARCHAR(5)` for `verse` because of 8 anomalous rows whose verse value carried a sub-verse letter (`'16a'`, `'16b'`, …) or a cross-chapter bridge marker (`'12:1'` in Wisdom 11). This worked on MariaDB by accident (implicit string→int coercion) but **completely broke NABRE on PostgreSQL**, where the API's `WHERE verse = N` query raised `operator does not exist: character varying = integer`.

Resolved on 2026-05-09 in [PR #118](https://github.com/BibleGet-I-O/endpoint/pull/118):

- 7 sub-verse rows split into `verse=N, verseequiv='Na'` (matching the convention used by DRB/VGCL Esther sub-verses).
- 1 bridge row (Wisdom 11 `'12:1'`) relocated to canonical `chapter=12, verse=1`.
- Column ALTERed to `INT NOT NULL` in both MariaDB and PostgreSQL.

Pre-flight audit verified that all 8 anomalous rows had identical text in `NABRE_old`, and that the 2 `NABRE_old`-only anomalies (Job 9 `'10:1'`, John 8 `'7:53'`) had already been correctly relocated to canonical numeric positions in `NABRE`. See [[NABRE Verse Anomaly Audit]] for the full audit.

Live API smoke-tested post-migration: `Sir41:16` now returns both sub-verses with `verseequiv ∈ {'16a','16b'}`, and `Wis12:1` is reachable for the first time. `NABRE_old` is left as VARCHAR (legacy backup, not used by the live API).

## ⚠️ NVBSE: Inline Cross-Reference Numbers in Daniel 3:91–100

NVBSE Daniel 3 verses 91–100 begin with an inline numeral (24–33) embedded in the text, e.g.:

- v.91: `"24 Tunc Nabuchodonosor rex obstupuit..."`
- v.92: `"25 Respondit et ait..."`
- v.100: `"33 Signa eius quam magna sunt..."`

**Not** import noise — these are intentional editorial markers carried over from the Nova Vulgata source itself. Both [vatican.va](https://www.vatican.va/archive/bible/nova_vulgata/documents/nova-vulgata_vt_danielis_lt.html#3) and [bibbiaedu.it (CEI)](https://www.bibbiaedu.it/NOVAVULGATA/vt/Dn/3/) print them; CEI parenthesizes them. The CEI page explains the boundary between vv.24–90 (the Greek/Theodotion-derived Prayer of Azariah and Song of the Three Young Men) and the resumed Hebrew/Aramaic narrative at v.91 with this preface:

> *(Hucusque non habetur in Hebraeo et, quae posuimus, de Theodotionis editione translata sunt.)*

So the inline numerals 24–33 are the Hebrew/Aramaic-equivalent verse numbers for what the Vulgate counts as 91–100 (Hebrew Daniel 3 ends at v.30; vv.31–33 then map to Protestant Daniel 4:1–3). They are **cross-references to an alternate numbering system**, exactly the role the schema assigns to `versedescr`.

Cleanup: lift the leading numeral out of `text` and into a structured column on every NVBSE row 91–100. Per the schema, `versedescr` is the semantically correct target. BLPD already populates this cross-reference but uses `verseequiv` — see [[Daniel Deuterocanonical Additions]] for the convention discussion. Whichever column wins for the project, the NVBSE rows should be normalized to match.

## ⚠️ NVBSE: Editorial Boundary Notes Stripped from Daniel 3:90 and 12:13 (no schema home)

The Nova Vulgata source places two short Latin parenthetical notes at the boundaries between the Hebrew/Aramaic narrative and the Theodotion-derived Greek additions. Both notes were ingested into the trailing `text` of the preceding verse in NVBSE (and only NVBSE — no other edition was contaminated). On 2026-05-11 they were stripped from `text` on both backends so quote queries return clean canonical text. They are recorded here in full so the editorial content is not lost:

- **After Dan 3:90** (NVBSE `verseID = 26347`):
  > *(Hucusque non habetur in Hebræo et, quæ posuimus, de Theodotionis editione translata sunt).*

  Marks the close of the Greek additions of vv.24–90 (Prayer of Azariah, Song of the Three Young Men) — i.e. "Up to this point, [the text] is not found in the Hebrew, and what we have placed [in vv.24–90] is translated from Theodotion's edition." The narrative resumes at v.91 with the Hebrew/Aramaic tradition.

- **After Dan 12:13** (NVBSE `verseID = 26611`):
  > *(Hucusque Daniel in Hebræo volumine legimus. Cetera, quæ sequuntur usque ad finem libri, de Theodotionis editione translata sunt).*

  Marks the close of the Hebrew Daniel — i.e. "Up to this point we read Daniel in the Hebrew volume. The rest, which follow up to the end of the book, are translated from Theodotion's edition." The remainder (chs. 13 Susanna and 14 Bel & the Dragon) is the Greek-only deuterocanonical material.

**Why stripped, not relocated:** the current schema has no clean home for free-form editorial annotation. `versedescr` is reserved for alternate-numbering cross-references; `title1/title2/title3` are intended for section headings that introduce a verse (they were `VARCHAR(100)` at the time; widened to 255 in 2026-11) — the Dan 12:13 note conceptually trails its verse rather than introducing the next. If a `notes` (or similarly purposed) column is added later, restore both notes from this entry.

Strip applied via targeted `REPLACE(text, …, '')` keyed on the leading `\n(Hucusque…sunt).` substring; MD5 of both rows now matches across MariaDB and PostgreSQL. PG `text_hash` trigger refreshed automatically; the two rows' `embedding` vectors are stale until the next regeneration pass.

## ✅ LUZZI: Truncated Verses and Section Headings Merged into the Text (resolved 2026-11-14)

The 2015 importer mishandled the source file's markup:

- **`<br />` truncation.** It cut each verse at the first `<br />`. In poetry that is every line break, so 2,453 Psalms verses and 41 others were cut short, e.g. Ps 1:1 ended after its first line.
- **Headings lost.** The source writes a heading as `heading^text` (levels separated by `<br />`). None of these reached `title1`-`title3`.

**Fix.** The damaged verses were rebuilt from the original import file, `luzzi.txt` (Latin-1, `4|book|chapter|verse|text|`). The script is `scripts/repair_luzzi_from_source.py`.

| Migration | What it does | Scope |
|---|---|---|
| `015` | Restores the text | 2,498 verses |
| `016` | Records the provenance in `versions_available.notes`: SBBF 1925 printing, Libreria Sacre Scritture ed. Roma 1990, ISBN 88-237-1051-0, text via LaParola.net | |
| `017` | Widens `title1`-`title3` to 255 | |
| `018` | Moves the headings into `title1`-`title3` | 1,651 verses |
| `020` (PG only) | Stores the formatted text, keeping the source's poetic line breaks and italics as NABRE tags. Sets `title_position` for the 4 mid-verse headings | 3,500 verses |

All 31,094 LUZZI rows now match the source. Migrations `015`-`018` were applied to both backends; `019`/`020` only to PostgreSQL. PRs [#172](https://github.com/BibleGet-I-O/endpoint/pull/172) and [#173](https://github.com/BibleGet-I-O/endpoint/pull/173).

## ✅ VGCL: Source Markup Left in the Text; Sirach 1:1 Truncated (resolved 2026-11-14, PostgreSQL)

VGCL comes from the Clementine Vulgate Project text. BibleGet's mirror is [BibleGet-I-O/Clementine-Vulgate](https://github.com/BibleGet-I-O/Clementine-Vulgate), `src/utf8/*.lat`. The importer turned `/` (poetic line break) into a newline and dropped `\` (paragraph break). It left the rest of the source markup in the verse text, where it showed up in quotes, keyword search and embeddings.

The source has no other section headings, so nothing else was lost.

Separately, the source puts Sirach's Prologue and verse 1 on one line, `1:1`, 1,701 characters long. The `VARCHAR(900)` column cut it mid-Prologue (`…Nam deficiunt verba hebraica, quando fuer`), and verse 1, `Omnis sapientia a Domino Deo est…`, was missing entirely.

**Fix.** Migration `021` is generated from the mirror by `scripts/format_vgcl_from_source.py` (PR [#176](https://github.com/BibleGet-I-O/endpoint/pull/176)). It applies to PostgreSQL only; v3 MariaDB still has the old text.

| Source markup | Count | Was | Now |
|---|---:|---|---|
| `[` … `]` poetic passage | 950 pairs | literal brackets in 943 verses | `<pof>` (first line) / `<po>` / `<pol>` (last line). Prose before `[` or after `]` stays an untagged line, e.g. `Psalmus David.⏎<pof>Dominus regit me…` |
| `<Sponsa>`, `<Sponsus>`, `<Chorus …>` | 42 | literal | `<speaker>Sponsa</speaker>` at the start of the line, like NABRE's `<speaker>W</speaker>` |
| `<Aleph>` … `<Thau>` (Ps 118, Lam 1-4) | 154 | literal | `title1`. Ps 118:1 `Alleluja.⏎<pof>Beati…` has `title_position = 10` |
| `<Prologus>` (Sir 1:1, Lam 1:1), `<Oratio Jeremiæ prophetæ>` (Lam 5:1), `<Exemplar epistolæ …>` (Bar 6:1) | 4 | literal | `title1` |

- **Sir 1:1** is restored in full. To fit it, `text`/`text_plain` were widened to `VARCHAR(2000)` in every PG edition.
- **Overall:** 10,898 rows were updated and 157 verses got a heading. The 2,002 rows whose `text_plain` changed were re-embedded.

### ⚠️ Remaining

- **Lam 1:1 `Aleph` (left as is).** The source has two separate headings at two different points of the verse, with the verse text between them: `<Prologus>` at the very start, labelling a prose introduction (`Et factum est … dixit :`), and `<Aleph>` before the first stanza of the acrostic poem, at offset 206 of the stored `text` (`…dixit :⏎<pof>Quomodo sedet sola</pof>`). They are not two levels of one heading, and `title1`-`title3` share a single `title_position`, so only `title1 = 'Prologus'` (position `NULL`) is stored. This is the only verse in any edition with two headings at different points. If more appear, store both with per-title positions (`title1_position` … `title3_position`) or a separate headings table (one row per heading, with level and position). Tracked in [#177](https://github.com/BibleGet-I-O/endpoint/issues/177).
- **Paragraph breaks.** The source's 2,085 `\` paragraph breaks are still dropped; the schema has no paragraph construct.
- **Leading spaces.** Untouched VGCL rows still start with a space (` In principio…`). `text_plain` is trimmed, so search and embeddings are unaffected.

## ⚠️ General: verseequiv Convention Inconsistency

The convention divide persists, with one new wrinkle: CEI2008 is now **mixed** (mostly empty string, but with 95 NULL rows). Counts as of 2026-05-09:

| Edition  | NULL    | empty `''` | non-empty |
|----------|--------:|-----------:|----------:|
| BLPD     |       0 |     35,280 |        22 |
| CEI2008  |      95 |     35,430 |       143 |
| NVBSE    |       0 |     35,734 |       121 |
| DRB      |  35,979 |          0 |        94 |
| NABRE    |  35,594 |          0 |       109 |
| VGCL     |  35,976 |          0 |        94 |
| LUZZI    |  31,094 |          0 |         0 |
| DIVCOM   |  14,233 |          0 |         0 |

Standard going forward should be `NULL` for absent sub-verses. Until normalization is complete, queries should use `(verseequiv IS NULL OR verseequiv = '')` for compatibility with both conventions.

## ⚠️ BLPD: Jeremiah Truncated at Chapter 50

Still 50 chapters / 1,268 verses for Jeremiah (book 30). Chapters 51 (Oracle against Babylon, 64 verses) and 52 (Historical appendix, 34 verses) remain missing. The printed BLPD includes the complete text. See [[Jeremiah Textual Traditions]].

## ✅ NVBSE: Jeremiah Verse Gaps (resolved 2026-05-11)

Specific missing verses identified on 2026-05-09:

- Chapter 25: 37 verses stored (1–15, 17–38) — verse 16 was embedded inline in v.15
- Chapter 51: 63 verses stored (1–54, 56–64) — verse 55 was embedded inline in v.54

Root cause: an import error concatenated the verse-marker text into the preceding verse rather than starting a new row. The Nova Vulgata critical text does include both verses.

Resolved on 2026-05-11 by direct edit on both backends (MariaDB `biblegetio.NVBSE` and PostgreSQL `bibleget_dev."NVBSE"`):

1. Bumped every `verseID > X` by `+100000` to free a slot immediately after the truncated verse.
2. Inserted the extracted verse at the freed slot.
3. Truncated the preceding verse text at the embedded marker.
4. Compressed the bumped range back with `-99999`, leaving the new verse with a consecutive `verseID`.

Repeated once per verse. Final state on both backends: row count `35,855 → 35,857`, max `verseID = 35857`, Jer 25 = 38 contiguous verses, Jer 51 = 64 contiguous verses. PG sequence advanced via `setval('"NVBSE_verseID_seq"', 35857)`; MariaDB `AUTO_INCREMENT` reset to 35858. MD5 of the four touched rows matches across both backends. The PG `text_hash` trigger refreshed automatically on the truncate UPDATEs and INSERTs; `embedding` for the two new rows is left `NULL` and will be regenerated out of band.

`NVBSE_idx` (book 30) was also updated on both backends: `verses_count` positions 25 and 51 went from `37→38` and `63→64`, matching the already-correct `verses_last`. Targeted UPDATE rather than a full `generate_bible_idx` rebuild, since only one book's CSV needed touching.

## ⚠️ BLPD: Job Truncated at 41 Chapters

Still 41 chapters / 1,056 verses for Job (book 22), versus 42 chapters / ~1,070 verses in other editions. See [[Other Textual Divergences]].

---

## PostgreSQL migration regressions

The PostgreSQL database (`bibleget_dev`) was populated from the MariaDB tables. Row counts match exactly for every edition:

| Edition | MariaDB | PostgreSQL |
|---------|--------:|-----------:|
| BLPD    |  35,302 |     35,302 |
| CEI2008 |  35,668 |     35,668 |
| DIVCOM  |  14,233 |     14,233 |
| DRB     |  36,073 |     36,073 |
| LUZZI   |  31,094 |     31,094 |
| NABRE   |  35,703 |     35,703 |
| NVBSE   |  35,857 |     35,857 |
| VGCL    |  36,070 |     36,070 |

However, two regressions were introduced during migration:

### ✅ DRB & VGCL: sub-verse identifiers restored (resolved 2026-05-09)

In MariaDB, `DRB` and `VGCL` each store 94 sub-verse rows whose `verseequiv` column carries the sub-verse letter (`'1a'`, `'1b'`, `'1c'`, …) — for example DRB Esther 1:1 has 19 rows distinguished by `verseequiv ∈ {NULL, '1a', '1b', …, '1r'}`. The original MariaDB→PG migration also dropped 94 DRB / 205 VGCL `versedescr` markers (e.g. `'11:2'`, `'12:6'`).

Root cause: the `migrate-mariadb-to-pgsql.sh` script used a "simple" `SELECT` for VGCL/DRB that omitted `versedescr`, `verseequiv`, and the title columns. Fixed in [PR #118](https://github.com/BibleGet-I-O/endpoint/pull/118), which also ships:

- `migrations/008-add-verseorigin-check.sql` — restores the `verseorigin` ENUM constraint as a `CHECK` (see entry above).
- `migrations/009-backfill-drb-vgcl-data-loss.sql` — 299 targeted `UPDATE`s keyed by `verseID` (preserved across migration) that repair the data already loaded in PG without re-running the full migration. Trailing assertion block fails the transaction unless final counts match `DRB(94/94)` and `VGCL(94/205)`.

After applying `009`, DRB Esther 1:1 in PG has 19 distinguishable rows with `verseequiv ∈ {1a..1r}` and matching `versedescr ∈ {11:2..12:6}` (Greek-addition versification).

### ✅ `verseorigin` ENUM constraint restored (resolved 2026-05-09)

In MariaDB, `verseorigin` is `ENUM('GREEK','HEBREW')` and invalid values are rejected at the storage layer. The migration flattened it to `varchar(10)` and lost that guarantee. Restored on 2026-05-09 by adding a `CHECK` constraint to each of the six edition tables that carry this column (the other two — `DIVCOM` and `LUZZI` — have no `verseorigin` column at all):

```sql
ALTER TABLE "BLPD"    ADD CONSTRAINT "BLPD_verseorigin_check"    CHECK (verseorigin IN ('GREEK', 'HEBREW'));
ALTER TABLE "CEI2008" ADD CONSTRAINT "CEI2008_verseorigin_check" CHECK (verseorigin IN ('GREEK', 'HEBREW'));
ALTER TABLE "DRB"     ADD CONSTRAINT "DRB_verseorigin_check"     CHECK (verseorigin IN ('GREEK', 'HEBREW'));
ALTER TABLE "NABRE"   ADD CONSTRAINT "NABRE_verseorigin_check"   CHECK (verseorigin IN ('GREEK', 'HEBREW'));
ALTER TABLE "NVBSE"   ADD CONSTRAINT "NVBSE_verseorigin_check"   CHECK (verseorigin IN ('GREEK', 'HEBREW'));
ALTER TABLE "VGCL"    ADD CONSTRAINT "VGCL_verseorigin_check"    CHECK (verseorigin IN ('GREEK', 'HEBREW'));
```

`CHECK` allows `NULL` by default, which preserves the existing semantics (the vast majority of rows have no `verseorigin`). `CHECK` was preferred over `CREATE TYPE … AS ENUM` because it's a non-destructive `ADD CONSTRAINT` (no `ALTER COLUMN TYPE` on millions of rows) and is easier to modify if the allowed value set ever changes.

`NABRE_old` was deliberately left unconstrained — it's a backup/legacy table and not used by the live endpoint.

### ✅ LUZZI_idx anomaly carried over (resolved 2026-05-09)

The `book_consecutive` column was dropped from both MariaDB and PostgreSQL on 2026-05-09. See the "LUZZI: Non-Standard idx Schema" entry above.
