# Known Data Issues

Documented data gaps and structural inconsistencies across Bible editions. This page tracks issues that need attention when importing, validating, or maintaining edition data.

Status legend: ✅ resolved · ⚠️ open · 🔍 needs investigation. Last verified on **2026-05-09** (LUZZI, VGCL, CEI2008, NABRE and reading-order entries: **2026-11-14**, the state after migrations `015`-`030`; see [[Migrations]]) against both the legacy MariaDB database (`biblegetio`) and the migrated PostgreSQL database (`bibleget_dev`).

Unless noted otherwise, every issue below was reproduced in **both** backends — the PG migration preserved row counts exactly across all 8 editions but inherited the data quality issues. Migration-specific regressions are called out under "PostgreSQL migration regressions" at the bottom.

**Column names.** Entries written before migration `046` (2026-11-17) use the column names of their time, which the legacy v3 MariaDB tables still have: `verseequiv`, `versedescr`, `verseorigin`, `verseID`. In PostgreSQL these are now `verse_segment` (the printed letter only) / `alt_ref`, `alt_ref` / `verse_label` / `acrostic`, `text_tradition` and `sort_order`; see [[Database Schema#verse-identity-in-postgresql-since-migration-046]].

## ✅ NABRE: Greek Esther E:21 in Chapter 9; 10:3e Labelled F:4 (resolved 2026-11-17, migration `047`)

The versification snapshot regenerated after `046`, which put NABRE's printed Esther labels in `verse_label`, showed two import slips. Addition E:21 (8:12v) was stored in chapter 9, between 8:12u and 8:12x, so a Greek quote of Est 8:12 missed it and one of 9:12 returned it; CEI2008 and VGCL have it at 8:12v. And 10:3e was labelled F:4, the label of 10:3d (F:1 … F:11 run in order). Migration `047` moves E:21 to 8:12v and relabels 10:3e F:5; no text or reading order changes. Rows are found by key and label.

## ✅ VGCL Est A:13-17 at 1:2-1:6; DRB Est 4:8 Additions Labelled 13a/13b (resolved 2026-11-17, migration `046`)

Found by `046`'s guard that a lettered verse must carry its own verse number. VGCL stored the Greek 1:1n-1:1r (A:13-17, Vulgate 12:2-6) at verses 1:2-1:6, which are the Greek text's own verses; every other edition has them at 1:1, where `046` moved them. DRB labelled its 4:8 additions (Vulgate 15:2-3) `13a`/`13b`; VGCL has `8a`/`8b` for the same rows, and DRB now does too. Only the verse number and the letter change.

## ✅ NABRE: `Wis11:26` and `John7:53` Out of Bounds (resolved 2026-11-15)

`NABRE_idx` stored `12:1` as the last verse of Wis 11 (the API read it as 12, so `Wis11:26` failed with "the last possible verse is 12") and counted John 7:53 under chapter 8, where NABRE prints it (`John7:53` failed with "the last possible verse is 52"). Migration `035` recomputes NABRE's index by verse number and checks every `*_idx` table for non-integer tokens; the API logs any it finds. Other editions' verse counts that don't match their rows (BLPD, NVBSE) are [#187](https://github.com/BibleGet-I-O/endpoint/issues/187).

## ✅ NVBSE: Empty Index Table (resolved)

The `NVBSE_idx` table has been regenerated and now contains the expected 73 rows (one per book). The original regeneration call was:

```sql
CALL generate_bible_idx('NVBSE', 'NVBSE_idx', 'LATIN');
```

## ✅ NABRE: Missing Verses in Daniel Chapters 13–14 (could not reproduce)

Re-verified on 2026-05-09: NABRE Daniel chapter 13 has 64 contiguous verses (1–64) and chapter 14 has 42 contiguous verses (1–42). No gaps. The original report appears to have been incorrect or based on a stale snapshot. No action needed.

## ✅ BLPD: Greek Esther Additions (resolved 2026-11-16, migration `039`)

BLPD's Esther had only the Hebrew text (167 verses, `verseorigin = 'HEBREW'`). BLPD prints the Greek additions apart ("Ester. Suplementos griegos", 103 verses on vatican.va). Migration `039` adds a GREEK text stored like NABRE's and NVBSE's, so that a reference answers alike in every Catholic edition and a comparison view lines the verses up: the canonical verses repeat the Hebrew text and the additions sit at their places, lettered by content against VGCL and the other editions: A 1:1a-1r, B 3:13a-g, C 4:8b and 4:17a-ff, D the Greek 5:1-2 with 5:1a-1k and 5:2a-2d (NABRE/VGCL letters), E 8:12a-v (CEI 2008's division, which matches BLPD's 21 verses), F 10:3a-l. `BLPD_idx` lists Esther's ten chapters twice, as NABRE and NVBSE do.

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
- 1 bridge row (Wisdom 11 `'12:1'`) kept where NABRE prints it, at the end of chapter 11: `chapter=11, verse=26, verseequiv='12:1'`, like Job 9:35 / `'10:1a'` (see [[NABRE Verse Anomaly Audit]] and [[Versification Differences]]).
- Column ALTERed to `INT NOT NULL` in both MariaDB and PostgreSQL.

Pre-flight audit verified that all 8 anomalous rows had identical text in `NABRE_old`, and that the 2 `NABRE_old`-only anomalies (Job 9 `'10:1'`, John 8 `'7:53'`) had already been correctly relocated to canonical numeric positions in `NABRE`. See [[NABRE Verse Anomaly Audit]] for the full audit.

Live API smoke-tested post-migration: `Sir41:16` now returns both sub-verses with `verseequiv ∈ {'16a','16b'}`, and NABRE's Wis 12:1 was returned with `Wis11:26` (a request for `Wis12:1` found no row). Since 2026-11 a reference selects it by its label instead: see [[Versification Differences]]. `NABRE_old` is left as VARCHAR (legacy backup, not used by the live API).

## ✅ NVBSE: Inline Cross-Reference Numbers in Daniel 3:91–100 (resolved 2026-11-16, migration `041`)

NVBSE Daniel 3:91–100 began with the Hebrew/Aramaic verse number (24–33) inside the text (`"24 Tunc Nabuchodonosor rex obstupuit..."`). These are genuine cross-references, not noise: vatican.va prints them, and they tie the Vulgate's 91–100 to the Hebrew 3:24–33 (see [[Daniel Deuterocanonical Additions]]). Migration `041` moves them out of the text into `verseequiv`, as BLPD already stores them, so the two editions that carry this cross-reference agree. `versedescr` would be the more fitting column; the alternate-numbering column of [#184](https://github.com/BibleGet-I-O/endpoint/issues/184) (`alt_ref`) will be its home for both editions.

## ✅ NVBSE Checked Against vatican.va (2026-11-16, migration `041`)

Every NVBSE verse was compared with the Nova Vulgata on vatican.va in the private archive [BibleGet-I-O/NVBSE-vatican](https://github.com/BibleGet-I-O/NVBSE-vatican), which records each decision with its reason:

- 21 verses that the 2015 import had merged into the verse before are rows of their own again (Num 3:10, 1 Reg 14:2, 1 Par 27:18, Ez 36:3, Ez 40:31, Mt 17:22, Mt 18:12, Mt 23:15, Mc 7:17, Mc 9:45 and 47, Mc 11:27, Mc 15:29, Lc 17:37, Lc 23:18, Io 5:5, Act 3:18, Act 8:38, Act 15:35, Act 28:30, Rom 16:25). These were most of the "gaps" the versification snapshots showed; the ones left are verses the Nova Vulgata's critical text omits (Mt 17:21, Act 8:37, …, marked "(21)", "(37)" in the text).
- 314 words split by a space ("fi lias", "Do minus", mostly in a chapter's first verse), dashes rendered as "C" ("Ioseph C;", "Chic"), typos ("edentem", "lœl", "dicentcs", "cius"), Sir 9:9's "(10. 11)" and the empty Deut 32:27 repaired.
- vatican.va's spelling conventions adopted: ae/oe spelled out instead of the æ/œ ligatures, which the import had applied mechanically ("Isræl" 2,584 times, so a keyword search for "Israel" found nothing; see also [#196](https://github.com/BibleGet-I-O/endpoint/issues/196)); curly quotation marks, straight ones only for a quotation nested in another; em dashes, with 309 parenthetical dashes restored that both copies had lost (vatican.va shows them as soft hyphens).
- `NVBSE_idx` rebuilt from the rows, which also fixes the counts in [#187](https://github.com/BibleGet-I-O/endpoint/issues/187).

## ✅ Verses Printed Inline, Merged Into the Verse Before (resolved 2026-11-16, migration `042`)

vatican.va prints some verse numbers inside the line, before a lowercase word ("... ad bella procedere, 46 sescenta tria milia ..."). The 2015 import kept such a verse in the row of the one before, and the vatican.va comparisons parsed the page the same way, so 039/041 missed them. A scan of every edition for the next verse's number inside a verse found: NVBSE Num 1:46, 2 Reg 9:31, Esd 1:11, Esd 2:5, Neh 12:29, 2 Macc 14:36, Ps 130:6, Ps 140:10, Is 30:16, Ez 13:16, Act 4:30, Act 15:18, Rom 14:8 (and 1 Par 11:40, stored as verse 0 because vatican.va prints "0 Hira"); BLPD Esd 1:11, Act 28:2; DRB Mal 3:12 ("... of hosts.12 And all nations ..."). DRB Prov 28:25 had been merged with no number left in the text, and Wis 18:25 was numbered 26: found by comparing DRB with drbo.org wherever its numbering differs from VGCL's. All split or relabelled by migration `042`.

The scan missed three more NVBSE verses, each held after an omitted verse's bracketed number: Sir 1:20 after "(19)", Ez 40:15 after "(14)" and Act 24:8 after "(7)". They were found while seeding CatholicOS/cbtudr ([#230](https://github.com/BibleGet-I-O/endpoint/issues/230)) and split by migration `054` (2026-11-20), with its private data half in NVBSE-vatican. vatican.va's stray "(" in "(20 Plenitudo" is a misprint and was dropped. The same migration stores Ez 40:42-43 in printed order, 42a, 43a, 42b, 43b (case `nvbse-ez-40-42-43`). Since migration `055` (2026-11-20), the bracketed numbers themselves are no longer in the text of the verse before: each of the 33 verses the Nova Vulgata omits ("(21)", "(10. 11)", "(16 17)", "( 6 )") is a row of its own with empty text and `omitted = true`, as in the other editions since `045`.

The other items #185 listed for review are how the editions print the text, now documented in `tests/fixtures/versification/cases.json`: verses NABRE, the Nova Vulgata and BLPD leave out (`nabre-omitted-verses`, `nvbse-omitted-verses`, `blpd-omitted-verses`), unnumbered lines before verse 1 stored as verse 0 (`verse-0-superscription`), the Douay-Rheims numbering of Ps 115 and 147 (`drb-psalm-115-147`), and BLPD's reordered verses as vatican.va prints them (except Job 24, 26, 29, 31 and Is 38: [#192](https://github.com/BibleGet-I-O/endpoint/issues/192)).

## ⚠️ NVBSE: Editorial Boundary Notes Stripped from Daniel 3:90 and 12:13 (no schema home)

The Nova Vulgata source places two short Latin parenthetical notes at the boundaries between the Hebrew/Aramaic narrative and the Theodotion-derived Greek additions. Both notes were ingested into the trailing `text` of the preceding verse in NVBSE (and only NVBSE — no other edition was contaminated). On 2026-05-11 they were stripped from `text` on both backends so quote queries return clean canonical text. They are recorded here in full so the editorial content is not lost:

- **After Dan 3:90** (NVBSE `verseID = 26347` before migration `027` renumbered NVBSE):
  > *(Hucusque non habetur in Hebræo et, quæ posuimus, de Theodotionis editione translata sunt).*

  Marks the close of the Greek additions of vv.24–90 (Prayer of Azariah, Song of the Three Young Men) — i.e. "Up to this point, [the text] is not found in the Hebrew, and what we have placed [in vv.24–90] is translated from Theodotion's edition." The narrative resumes at v.91 with the Hebrew/Aramaic tradition.

- **After Dan 12:13** (NVBSE `verseID = 26611` before `027`):
  > *(Hucusque Daniel in Hebræo volumine legimus. Cetera, quæ sequuntur usque ad finem libri, de Theodotionis editione translata sunt).*

  Marks the close of the Hebrew Daniel — i.e. "Up to this point we read Daniel in the Hebrew volume. The rest, which follow up to the end of the book, are translated from Theodotion's edition." The remainder (chs. 13 Susanna and 14 Bel & the Dragon) is the Greek-only deuterocanonical material.

**Why stripped, not relocated:** the current schema has no clean home for free-form editorial annotation. `versedescr` was reserved for alternate-numbering cross-references (`alt_ref` since migration `046`); `title1/title2/title3` are intended for section headings that introduce a verse (they were `VARCHAR(100)` at the time; widened to 255 in 2026-11) — the Dan 12:13 note conceptually trails its verse rather than introducing the next. If a `notes` (or similarly purposed) column is added later, restore both notes from this entry.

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
| `020` (PG only) | Stores the formatted text, keeping the source's poetic line breaks and italics as NABRE tags. Sets `title_position` for the 4 mid-verse headings | 2,847 verses |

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

- **Lam 1:1 `Aleph` (left as is).** The source has two separate headings at two different points of the verse, with the verse text between them: `<Prologus>` at the very start, labelling a prose introduction (`Et factum est … dixit :`), and `<Aleph>` before the first stanza of the acrostic poem, at offset 206 of the stored `text` (`…dixit :⏎<pof>Quomodo sedet sola</pof>`). They are not two levels of one heading, and `title1`-`title3` share a single `title_position`, so only `title1 = 'Prologus'` (position `NULL`) is stored. It was the first verse found with two headings at different points; NABRE and CEI2008 have since added more (see "One heading position per verse" below). If more appear, store both with per-title positions (`title1_position` … `title3_position`) or a separate headings table (one row per heading, with level and position). Tracked in [#177](https://github.com/BibleGet-I-O/endpoint/issues/177).
- **Paragraph breaks.** The source's 2,085 `\` paragraph breaks are still dropped; the schema has no paragraph construct.
- **Leading spaces.** Untouched VGCL rows still start with a space (` In principio…`). `text_plain` is trimmed, so search and embeddings are unaffected.

## ✅ CEI2008: Flat Text, No Section Headings (resolved 2026-11-14, PostgreSQL)

CEI2008 was imported as flat text: no poetic line breaks and no headings. Its source, bibbiaedu.it, is the only published digital CEI 2008 (vatican.va and LaParola.net carry the 1974 translation). A byte-for-byte archive of the site is kept in the private repository `BibleGet-I-O/CEI2008-bibbiaedu`.

**Fix.** Migration `023`, generated by `scripts/format_cei2008_from_source.py` (PR [#179](https://github.com/BibleGet-I-O/endpoint/pull/179)), updates 10,906 rows:

- **Poetic layout.** Stored in the NABRE tag set: `<po>`/`<poi>` by indentation, `<pof>`/`<pol>` (and `<poif>`/`<poil>`) at stanza starts and ends, and untagged lines for lead-ins and psalm superscriptions.
- **Headings.** 552 verses get section headings and psalm acrostic letters in `title1`-`title3`. The site has headings only for Gen, Ex, Lv, Nm and Psalms.
- **Mid-verse headings.** Gen 2:4, Ps 10:8 and Ps 37:28 have a heading inside the verse and use `title_position`.
- **Wording unchanged.** Every update requires the new text to normalize to the current `text_plain`, so `023` changes no wording or embeddings. Where the site's wording differs slightly, its layout is put onto our wording. Rows that do not line up (about 290, including Esther and the damaged 1 Chr 1) were left for `025`/`026` or for review.

## ✅ CEI2008: Lost, Merged and Misnumbered Verses; Wording (resolved 2026-11-14, PostgreSQL)

The original import lost some verses, merged others into their neighbours, and appended three groups of rows after Revelation. Migrations `025` (structure) and `026` (wording) are generated by `scripts/repair_cei2008_from_source.py`. Structure was checked against the 1974 CEI text on vatican.va; wording follows bibbiaedu.it.

| Problem | Fixed in `025` |
|---------|----------------|
| **1 Chr 1** held 9 rows of fragments from later in the chapter as verses 1-9, scrambled out of their place | The chapter's 54 verses (9 rows rewritten, 45 inserted) |
| **1 Sam 2:17** had been appended to 1:17 | Split off and inserted in chapter 2 |
| **Num 25:19** ("Dopo il flagello") stored as a `[25,19 …]` prefix of 26:1 | Its own row |
| **Rev 22:21** missing | Inserted |
| CEI 2008's reordered half-verses (Is 10:17-19, Sir 28:24-25, Sir 43:16-17) glued into one row, and Job 31:35-40 numbered 35-41 with "a"/"b" in the text | Lettered rows in CEI 2008's reading order (see [[Lettered Sub-Verses]]) |
| Words attached to the neighbouring verse (Job 30:3/4, Jas 5:2/3, Rom 9:11/12); Sir 17:9/10 swapped | Verse boundaries fixed |
| The Letter of Jeremiah's superscription appended to Bar 5:9 | Moved to Bar 6:1's headings |
| Ps 119:82-176, Rev 15:4 and Esther stored after Revelation | Table rebuilt in reading order (`bibleget_rebuild_in_order()`, see [[Stored Procedures]]) |

After `025`, CEI2008 has 35,720 rows (52 inserted) with `verseID` 1-35,720, and `CEI2008_idx` is recomputed for the affected books. `026` then adopts the published wording in 373 rows: words, editorial marks (`⌈ ⌉`, `⊥`), dashes and spacing. Where a stress accent is the only difference, ours is kept.

### ⚠️ Remaining

- **Esther.** `025` only moved Esther back into place and `026` skipped it. The formatter could not line it up because bibbiaedu.it prints each chapter twice under the same labels (Greek, then Hebrew); it now splits the page and matches each block to rows of that `verseorigin`, and `032` ([#183](https://github.com/BibleGet-I-O/endpoint/pull/183)) formats the 4 rows that change. CEI 2008's variant signs `⌈ ⌉ ⊥` are restored in 31 Esther rows by `033` (see [[Bible Editions]]). **Resolved by `038`** ([#185](https://github.com/BibleGet-I-O/endpoint/issues/185), [PR #190](https://github.com/BibleGet-I-O/endpoint/pull/190)): the 11 rows truncated (mostly right before an accented letter, "Purìm") or spliced, the stray word in 1:3 GREEK ("dei Persiani e i dei Medi": ours only, bibbiaedu.it prints "e dei Medi"), and the missing 8:2 (both texts) and Hebrew 9:30; Esther's index gains 8:2 and 9:30. The formatter now matches all 421 Esther verses.
- **Unmatched rows.** The rows listed in the archive's `reports/unmatched.tsv` by `023` and not covered by `025` still need review.
- ✅ **Psalm superscription embeddings.** Since `023`, 53 CEI2008 Psalms rows start with an untagged superscription line, which `bibleget_embedding_text()` (migration `022`) leaves out, but `023` kept `text_hash` unchanged, so they were not marked stale. Migration `031` ([#183](https://github.com/BibleGet-I-O/endpoint/pull/183)) marks them stale; on staging they were re-embedded on 2026-11-15.
- **Omitted verses** (`]`, `[]`): see below.

## ✅ NABRE: Section Headings Dropped; Num 25:19 / 26:19 (resolved 2026-11-14, PostgreSQL)

The 2015 import converted the publisher's SCML files to XML and dropped every heading (and the footnotes, see [[Design Footnotes]]). The SCML files are kept in the private repository `BibleGet-I-O/NABRE-source`.

- **`028`.** While lining NABRE up with the SCML files, Numbers turned out to be misnumbered. The row "After the plague" (NAB 25:19, printed at the head of chapter 26) was stored as 26:19, and the real 26:19 was missing (chapter 26 went from 18 to 20). The row is relabelled 25:19, 26:19 is inserted, NABRE is rebuilt in reading order and `NABRE_idx` is recomputed for Numbers. NABRE now has 35,704 rows on PostgreSQL.
- **`029`.** Generated by `scripts/nabre_headings_from_scml.py`. 3,432 verses get `title1`-`title3` back: book divisions, section headings, bold run-in headings, psalm subtitles, and psalm stanza numerals and acrostic letters. 62 headings fall inside a verse and use `title_position`. Only titles change; text and embeddings do not.

PR [#181](https://github.com/BibleGet-I-O/endpoint/pull/181).

## ✅ NABRE: Line Breaks Inside Tag Pairs (resolved 2026-11-14, PostgreSQL)

Ten NABRE rows from the 2015 SCML conversion had a line break inside a tag pair, e.g. `<po>⏎Thorns …` or `… Your power ⏎</po>`. The rows were Gen 3:18, 9:27, 48:16; Ps 71:18, 81:8, 86:2, 144:10; Sg 3:10; Lk 1:74; and 2 Tm 3:9. Migration `030` moves the whitespace out of the tags (`text_plain` and the embeddings are unchanged). It then adds the `{VERSION}_markup_check` constraint to every edition, so malformed markup can no longer be stored. See [[Database Schema#allowed-markup-in-text]] and PR [#182](https://github.com/BibleGet-I-O/endpoint/pull/182).

## ✅ All Editions: Rows Out of Reading Order (resolved 2026-11-14, PostgreSQL)

Several imports had appended blocks of rows after Revelation, so these blocks sorted after the end of the Bible by `verseID`:

- CEI2008: Ps 119:82-176, Rev 15:4, Esther;
- NABRE, VGCL, DRB: Esther's Greek rows;
- NVBSE: Ezek 40:43b and Esther's Hebrew rows;
- DRB: Isaiah and Jeremiah.

Migration `024` adds `bibleget_rebuild_in_order()` (see [[Stored Procedures]]). `025` rebuilds CEI2008 with it, and `027` rebuilds the others, moving each block back into place. LUZZI and BLPD were in order but had gaps in `verseID`, so they are renumbered 1..n. DIVCOM was already contiguous. DRB keeps 1-2 Maccabees after Malachi, its own Douay order. The tables are rebuilt rather than renumbered in place, so the rows are also stored physically in reading order. Embeddings and hashes are carried over.

As a result, `verseID` values quoted on this wiki from before 2026-11-14 (e.g. the NVBSE Daniel 3:90 and 12:13 rows on this page) refer to the old numbering.

## ✅ General: Verses Omitted by Modern Editions (resolved 2026-11-16, migrations `044`/`045`, [#180](https://github.com/BibleGet-I-O/endpoint/issues/180))

About 16 New Testament verses (Mt 17:21, Mk 9:44, Jn 5:4, Acts 8:37, …) are left out by modern critical editions, which keep the number. Each edition used to store them differently: `]`, `[]`, blank or empty text (leftovers of the source's markup, which showed up as "verses" in quotes and had embeddings), bracketed text, or no row at all.

The rule since migration `045`: **wherever the edition prints the verse number**, a row with `omitted = true` and empty `text`. Text the edition prints in its body, in brackets or not, stays text.

| Edition | Omitted rows | Notes |
|---------|-----:|-------|
| CEI2008 | 16 | Acts 8:37 included: our table had bracketed text, but CEI 2008 (bibbiaedu.it) prints only the number |
| NABRE | 17 | the 16 NT verses and 1 Mac 9:34; Mt 12:47 keeps its bracketed text. Rom 16:24's placeholder held the heading "Doxology" and 16:25's opening bracket, both moved to 16:25 |
| LUZZI | 16 | |
| BLPD | 2 | 1 Kgs 15:6 and 15:32, printed as a bare number with a footnote (the import had left "6i"/"32ii" in the verse before); the NT verses BLPD prints in brackets stay text |
| VGCL, DRB | 0 | these editions print the verses |
| NVBSE | 0 | marks them "(n)" inside the verse before, with no number of their own |

Omitted rows are never embedded or searched (`/search/similar` from one answers 404). A reference that asks only for omitted verses (`Mk9:44` in CEI 2008) gets the row plus a `VERSE_OMITTED` entry in the `/quote` response's `notices`; a range that includes them (`Mk9:43-48`) gets the rows only.

## ⚠️ General: One Heading Position per Verse

`title1`-`title3` share a single `title_position`, so all of a verse's headings must go in one place. Where a source has headings both before a verse and inside it, the inner ones are moved or dropped:

| Edition | Verses | What is stored |
|---------|--------|----------------|
| VGCL | Lam 1:1 | `Prologus` only; the mid-verse `Aleph` is dropped (see the VGCL entry above) |
| NABRE | 41 psalms | The stanza numeral or acrostic letter after the superscription is stored with the headings before verse 1 |
| CEI2008 | Ps 111, 112 (several letters per verse) and verses with a letter inside and headings before | Only the headings before the verse; e.g. Ps 25:5's "Vau" is dropped |

Per-title positions (`title1_position` … `title3_position`) or a separate headings table are discussed in [#177](https://github.com/BibleGet-I-O/endpoint/issues/177).

## ✅ General: verseequiv Convention Inconsistency (resolved in PostgreSQL 2026-11-17, migration `046`; v3 unchanged)

Migration `046` resolved this in PostgreSQL: `verseequiv` is gone, the printed letter is in `verse_segment` (`'a'`), cross-numbers are in `alt_ref`, and the `''` values (an import leftover) became `NULL`. `verse_segment`, `alt_ref` and `acrostic` reject `''` (`CHECK (col <> '')`). The legacy v3 MariaDB tables still have the mixed convention below.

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

Since then, migration `025` has written `NULL` (not `''`) in the CEI2008 rows it rewrote or inserted (1 Chr 1, 1 Sam 1:17 / 2:17, Num 25:19 / 26:1, Job 31, Rev 22:21, …), so CEI2008's NULL count has grown and its lettered count changed. The table above is not updated.

Standard going forward should be `NULL` for absent sub-verses. On v3, queries should use `(verseequiv IS NULL OR verseequiv = '')` for compatibility with both conventions.

## ✅ NABRE: Sir 33:20-21 and Sir 41:14-15 Stored Out of Place (resolved 2026-11-15)

Found by the verse-structure snapshots ([[Versification Differences]]) and checked against the NABRE source: Sir 33 is printed 20a, 21, 20b but was stored 20a, 20b, 21; Sir 41 is printed 14b, 15, 14a but was stored 14a, 14b, 15. Each row had the right text for its label; only the reading order was wrong. Migration `037` hands the rows' own `"verseID"`s out in printed order (found by label, so it works on any copy of NABRE). From [#185](https://github.com/BibleGet-I-O/endpoint/issues/185).

## ✅ BLPD: Isaiah 65-66, Jeremiah 51-52 and Job 42 Missing (resolved 2026-11-16, migration `039`)

These five chapters had been missing since the original import (the 2021 database backup already lacked them). Migration `039` adds them from vatican.va (archive/ESL0506), the source BLPD was imported from, as part of a full check of BLPD against it: see "BLPD checked against vatican.va" below.

## ✅ BLPD Checked Against vatican.va (2026-11-16, migration `039`)

Every BLPD verse was compared with vatican.va in the private archive [BibleGet-I-O/BLPD-vatican](https://github.com/BibleGet-I-O/BLPD-vatican), which records each decision with its reason. The differences went both ways. 300 verses took vatican.va's wording (errors from the 2015 import: typos, gender or number agreement, dropped or duplicated words, verses cut short); 82 kept ours because vatican.va has the error (parallel-passage references and displaced-verse markers leaked into the text, Song of Songs speaker labels attached to the previous verse, doubled punctuation). 18 chapters follow vatican.va's verse division and printed displacements (lettered half-lines: Gen 47:5a, 6b, 5b; Jc 20:36b … 36a; Ps 37:14c, 34b, 40b; Si 43:16a, 17a, 16b, 17b; Za 4:6a-6b, 10a-10b; 1 Co 16:5-6 split; …). The text is licensed, not public, so the data half of `039` lives in that archive; the public `039` checks the result and rebuilds `BLPD_idx`.

Open: Mk 8:29 is cut short in both copies ([#191](https://github.com/BibleGet-I-O/endpoint/issues/191)); our order of Job 24, 26, 29, 31 and Isaiah 38 (e.g. Job 26:5-14 before 26:1-4) is not confirmed by vatican.va, which prints those chapters in numeric order ([#192](https://github.com/BibleGet-I-O/endpoint/issues/192)).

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

These are the counts at the time of the copy. Since then, migrations `025` (CEI2008, now 35,720) and `028` (NABRE, now 35,704) have added rows on PostgreSQL only.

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

Migration `046` renamed `verseorigin` to `text_tradition` and replaced these constraints with `<T>_text_tradition_check`, on every edition table (LUZZI and DIVCOM got the column, all `NULL`, then).

### ✅ LUZZI_idx anomaly carried over (resolved 2026-05-09)

The `book_consecutive` column was dropped from both MariaDB and PostgreSQL on 2026-05-09. See the "LUZZI: Non-Standard idx Schema" entry above.
