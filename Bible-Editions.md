# Bible Editions

The BibleGet API currently serves the following Bible editions. Each edition is stored in its own table pair (`{SIGLA}` + `{SIGLA}_idx`) following the [[Database Schema]].

## Edition Inventory

| Acronym | Full Name | Year | Language | Canon | Copyright | Total Verses |
|-------|-----------|------|----------|-------|-----------|-------------|
| CEI2008 | Conferenza Episcopale Italiana | 2008 | Italian (`it`) | Catholic | Yes | 35,668 (PG: 35,720)† |
| NABRE | New American Bible - Revised Edition | 2011 | English (`en`) | Catholic | Yes | 35,703 (PG: 35,704)† |
| DRB | Douay-Rheims Challoner Revision | 1752 | English (`en`) | Catholic | No | 35,119* |
| NVBSE | Nova Vulgata - Bibliorum Sacrorum Editio | 1986‡ | Latin (`la`) | Catholic | Yes (Libreria Editrice Vaticana) | 35,857 |
| VGCL | Vulgata Clementina | 1592 | Latin (`la`) | Catholic | No | 36,070 |
| BLPD | Libro del Pueblo de Dios | 2015 | Spanish (`es`) | Catholic | Yes | 35,302 |
| LUZZI | Riveduta - Luzzi | 1924 | Italian (`it`) | Protestant | No | 31,094 |

\* DRB total as of the original import; see notes below.

‡ The text is the second typical edition (*editio typica altera*, 1986); the first was promulgated in 1979. Recorded as 1979 and as public domain until migration `052`.

† Rows restored on PostgreSQL by migrations `025` (CEI2008: 52 rows) and `028` (NABRE: Num 26:19); both were ported to the v3 MariaDB on 2026-11-15. See [[Migrations]].

## Structural Traits per Edition

### Book Count

| Canon | Books | Missing BibleGet Numbers |
|-------|-------|------------------------|
| Catholic | 73 | (none) |
| Protestant | 66 | 17, 18, 20, 21, 27, 28, 32 (Tobit, Judith, 1-2 Maccabees, Wisdom, Sirach, Baruch) |

### Esther Pattern

How each edition handles the Greek additions to Esther:

| Pattern | Editions | Esther Chapters | idx Chapters | Description |
|---------|----------|-----------------|--------------|-------------|
| **Parallel** | CEI2008, NABRE, NVBSE, BLPD (since migration `039`) | 1-10 (each with GREEK + HEBREW) | 20 | Greek and Hebrew are parallel versions of the same 10 chapters |
| **Supplementary** | VGCL, DRB | 1-10 (GREEK + HEBREW) + 11-16 (GREEK only) | 16 | Greek additions stored as additional chapters 11-16 |
| **Hebrew only** | LUZZI | 1-10 (no `text_tradition`) | 10 | No Greek additions |

See [[Esther Greek and Hebrew Variants]] for full details.

### Daniel Chapters

| Editions | Chapters | Notes |
|----------|----------|-------|
| All Catholic editions | 14 | Includes deuterocanonical additions: Prayer of Azariah (within ch 3), Susanna (ch 13), Bel and the Dragon (ch 14) |
| LUZZI (Protestant) | 12 | No deuterocanonical additions |

Daniel does NOT use `text_tradition` (`verseorigin` before migration `046`, and on v3) in any edition -- the deuterocanonical additions are stored as part of the unified text, not as Greek/Hebrew variants.

### Baruch Chapters

| Editions | Chapters | Notes |
|----------|----------|-------|
| CEI2008, NABRE, NVBSE, VGCL, BLPD | 6 | Chapter 6 = Letter of Jeremiah |
| DRB (original) | 5 | Letter of Jeremiah was missing |
| LUZZI | (absent) | Protestant canon excludes Baruch entirely |

### Psalms Numbering

| Editions | Numbering System | Psalm Count |
|----------|-----------------|-------------|
| CEI2008, NABRE, NVBSE, BLPD, LUZZI | Hebrew / Masoretic | 150 |
| VGCL, DRB | Vulgate / Septuagint | 150 |

Both systems have 150 Psalms, but the numbering differs between Psalm 9 and Psalm 147. A Psalm number in a query is read as a Hebrew number (of two numbers, the larger), and each edition returns the psalm under its own numbering. See [[Psalms Numbering]] for the rules and the mapping.

## Per-Edition Notes

### CEI2008 (Italian)
- The reference "good" edition for schema validation
- Esther uses the **parallel** pattern with full Greek/Hebrew coverage
- Has 20 Esther chapters in its idx (10 Hebrew + 10 Greek)
- Its psalms carry the Greek/Vulgate number as a cross-number in `alt_ref` (`(9,22)`), and its acrostic verses the letter in `acrostic` (`Alef`…) as well as in the heading. Until migration `046`, `verseequiv` was the empty string `''` (not NULL) in most rows where no sub-verse applies (an import leftover, as it still is on v3); `046` made these `NULL`
- **Source:** bibbiaedu.it, the publisher's site and the only published digital CEI 2008 (vatican.va and LaParola.net have the 1974 translation). A byte-for-byte archive of the site is kept in the private repository `BibleGet-I-O/CEI2008-bibbiaedu`
- **Formatting (PostgreSQL):** poetic lines use `<pof>` / `<po>` / `<poi>` / `<pol>` …; lead-ins and psalm superscriptions stay untagged lines (migration `023`)
- **Section headings** in `title1`-`title3` for Gen, Ex, Lv, Nm and Psalms only (552 verses), the only books for which the site has them. Psalm acrostic letters are included. Gen 2:4, Ps 10:8 and Ps 37:28 use `title_position`
- Verses lost or merged on import (1 Chr 1, 1 Sam 2:17, Num 25:19, Rev 22:21, …) were restored by migration `025` and 373 rows' wording corrected by `026`. CEI 2008's own reordered half-verses (Is 10, Sir 28, Sir 43, Job 31) are lettered rows in reading order (see [[Lettered Sub-Verses]]). Esther was formatted by `032` and its variant signs restored by `033`; the rows still damaged are listed in [[Known Data Issues]]
- **Variant signs `⌈ ⌉ ⊥`** (Esther, Tobit, Judith, Sirach): see [Variant signs](#cei-2008s-variant-signs) below

#### CEI 2008's variant signs

In the books whose Greek text has a long history of variants (Esther's Greek text, Tobit, Judith, Sirach), CEI 2008 translates a critical Greek text and records, in a separate apparatus of notes, where the **Nova Vulgata** (the Church's official Latin text) differs from it. Two signs in the text tie each note to its place. The edition's own explanation, printed at the start of the apparatus (Est 1:1a, Sir 1:1):

> Le parole comprese tra i due segni ⌈.....⌉ sono variate o omesse come indicato in nota; il segno ⊥ indica invece il luogo dell'inserimento delle parole trascritte in nota.

That is:

| Sign | Meaning | Example (Est 1:1b) |
|---|---|---|
| `⌈` … `⌉` | the words between the signs are different in the Nova Vulgata, or missing from it; the note gives its reading | Egli era ⌈un Giudeo che abitava nella città di Susa⌉, un uomo ragguardevole… |
| `⊥` | the Nova Vulgata adds words at this point; the note gives them | …un governo stabile e tranquillo⊥. (Est 3:13g) |

The signs belong to the printed text, so `text` keeps them as bibbiaedu.it prints them (a sign may sit against a word or be followed by a space, as on the site), and quotes show them. The apparatus notes themselves are not stored yet (see [[Design Footnotes]]), so for now the signs mark a variant without saying what it is.

- The 2015 import had dropped the signs, written `[ ]` or `*` for them, or left a `[ ]` pair where the site prints nothing. `026` restored them outside Esther; `033` restored them in Esther (31 rows, from `scripts/format_cei2008_from_source.py --adopt-signs`).
- They are **not in `text_plain`**: `bibleget_plain_text()` drops them (migration `034`), so keyword search, `text_hash` and the embeddings see only the words. Before, they shifted short verses' vectors (cosine 0.84-0.93 under MiniLM) and an exact phrase across a sign ("Susa, un uomo" against "Susa⌉, un uomo") did not match. The `text_plain` field in search results is therefore without them; `text` has them.
- Clients show them as ordinary characters. A client that wants to hide them can remove `⌈`, `⌉` and `⊥`; nothing else in the text uses those characters.

### NABRE (English)
- Follows the same parallel Esther pattern as CEI2008
- Esther Greek additions are printed with lettered section references (A:1 through F:11), stored in `verse_label` (in `versedescr` before migration `046`, and on v3)
- Sirach has lettered sub-verses (33:20a/20b, 41:14a/14b, 41:16a/16b, 41:20a/20b, 41:21c, 47:9b, 47:10b) -- one of the few non-Esther uses of `verse_segment`
- Acrostic letters (Ps 37, Ps 119) are in `acrostic` as well as in the headings (since `046`)
- **Source:** the publisher's SCML files (one per book), converted to XML for the 2015 import. They are kept in the private repository `BibleGet-I-O/NABRE-source`
- **Section headings** (book divisions, section headings, psalm subtitles, stanza numerals, acrostic letters) are in `title1`-`title3` for 3,432 verses, 62 of them mid-verse with `title_position` (migration `029`)
- Num 25:19 ("After the plague", printed at the head of chapter 26) and 26:19 were fixed by migration `028`

### NVBSE (Latin)
- Nova Vulgata, the modern critical edition of the Latin Bible
- Hebrew Psalm numbering, chapter and verse, as vatican.va prints it (`PSALMUS 51 (50)`); see [[Psalms Numbering]]
- Parallel Esther pattern (same as CEI2008)
- Has lettered sub-verses in 1 Samuel (4:18a/18b) and Ezekiel (40:42a/42b, 40:43a/43b)
- idx table regenerated with `generate_bible_idx('NVBSE', 'NVBSE_idx', 'LATIN')` (see [[Known Data Issues]])

### VGCL (Latin)
- Vulgata Clementina, the traditional Latin Vulgate
- Supplementary Esther pattern: ch 1-10 (Hebrew + Greek base) plus ch 11-16 (Greek additions)
- Cross-references in `alt_ref` (`versedescr` before migration `046`, and on v3) use Vulgate chapter:verse numbering (e.g., `11:2`, `16:24`)
- **Source:** the Clementine Vulgate Project text (vulsearch.sourceforge.net), mirrored at [BibleGet-I-O/Clementine-Vulgate](https://github.com/BibleGet-I-O/Clementine-Vulgate). Its markup is stored as in the other editions: poetry as `<pof>`/`<po>`/`<pol>`, Song of Songs speakers as `<speaker>`, and acrostic letters and the few headings in `title1`. See [[Known Data Issues]].
- Uses Vulgate Psalm numbering, chapter and verse (Hebrew 116:10-19 is 115:1-10, Hebrew 147:12-20 is 147:1-9); a Hebrew Psalm reference is mapped to it ([[Psalms Numbering]])

### DRB (English)
- Douay-Rheims with Challoner's revision, based on the Latin Vulgate
- Same supplementary Esther pattern as VGCL
- Same Vulgate Psalm numbering as VGCL, except that it keeps the Hebrew verse numbers in the second halves of Hebrew 116 and 147 (115:10-19, 147:12-20)
- Cross-reference pattern in `alt_ref` (v3: `versedescr`) matches VGCL

### BLPD (Spanish)
- Libro del Pueblo de Dios
- Hebrew-only Esther (no Greek additions in the data)
- Has lettered sub-verses scattered across Judges, Proverbs, Hosea, and Matthew
- Note: The original publication includes Greek Esther additions as supplemental sections; these have not yet been imported

### LUZZI (Italian, Protestant)
- Only Protestant edition in the API
- 66 books (no deuterocanonical books)
- Daniel has 12 chapters (no Susanna, no Bel and the Dragon)
- No `text_tradition` or `verse_segment` usage (`text_tradition` was added, all `NULL`, by migration `046`); Ps 119's acrostic letters are in `acrostic` as well as in the headings
- **Source:** the 1925 printing of Giovanni Luzzi's *Riveduta* by the Società Biblica Britannica e Forestiera, following the Libreria Sacre Scritture edition (Rome 1990, ISBN 88-237-1051-0). The digital text came from LaParola.net ("Luzzi/Riveduta") and was imported in 2015. This is recorded in `versions_available.notes`. The original import file is mirrored at [BibleGet-I-O/Luzzi-Riveduta](https://github.com/BibleGet-I-O/Luzzi-Riveduta); its README documents the file format.
- **Section headings** are in `title1`-`title3` (1,651 verses). Four of them fall inside a verse and use `title_position` (see [[Database Schema#mid-verse-headings-title_position]]).
- **Formatting (PostgreSQL):** poetic lines use `<pof>` / `<po>` / `<pol>`; the source's italics (words supplied by the translator) are kept as `<i>`.
