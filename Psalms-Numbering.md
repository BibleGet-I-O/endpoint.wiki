# Psalms Numbering

There are two Psalm numbering systems. Both have 150 Psalms, but between Psalm 9 and Psalm 147 the same psalm has a different number in each, and where one system splits a psalm that the other keeps whole, the verse numbers differ as well.

## The Two Systems

| System | Editions | Tradition |
|--------|----------|-----------|
| **Hebrew / Masoretic** | CEI2008, NABRE, NVBSE, BLPD, LUZZI | The modern translations, and the Nova Vulgata |
| **Vulgate / Septuagint** | VGCL, DRB | The Clementine Vulgate and the Douay-Rheims |

The Nova Vulgata (NVBSE) is Hebrew-numbered: vatican.va heads each psalm with the Hebrew number first and the Vulgate number in parentheses (`PSALMUS 51 (50)`), and its verse numbers are the Hebrew ones. Liturgical books differ: the Italian (CEI), French (AELF) and Latin lectionaries print the Vulgate number first (`Sal 50 (51)`), the Dutch lectionary and the Nova Vulgata the Hebrew number first, and the English (USCCB) lectionary only the Hebrew number.

## How a Psalm reference is read

1. **A Psalm number is a Hebrew number**, the Nova Vulgata's convention. `Psalm 51,3` is the *Miserere* in every edition.
2. **When a reference gives two numbers, the larger is the Hebrew one**, whichever is written inside the parentheses. The Vulgate number is never larger than the Hebrew one, so `Psalm 51(50),3` and `Salmo 50(51),3` are the same reference, and a citation can be copied from either kind of liturgical book. Equal numbers are the Hebrew number: `147 (147), 12-20` is Hebrew 147:12-20.
3. **Each edition returns the psalm under its own numbering.** A Hebrew-numbered edition is queried by the Hebrew number. VGCL and DRB are queried by its Vulgate chapter and verse (see the mapping below), and their results carry the Vulgate numbers they store.

A verse after a dot belongs to the same psalm as the verses before it: in `Salmo 88 (89), 2-3.4`, verse 4 is Hebrew 89:4.

`PsalmNumbering` (`src/Pipeline/Transform/PsalmNumbering.php`) applies these rules, both when a query is validated (each edition's chapter and verse bounds are checked against the reference as that edition stores it) and when its SQL is built. Until [#210](https://github.com/BibleGet-I-O/endpoint/issues/210) a reference was read Hebrew-first only (`PsalmChapterSwapper`): `Salmo 88 (89)` fetched Hebrew 88, and a bare number meant the Vulgate psalm on VGCL and DRB.

## Mapping Table

| Hebrew (Masoretic) | VGCL (Clementine) | DRB (Douay-Rheims) | Notes |
|--------------------|-------------------|--------------------|-------|
| 1-8 | 1-8 | 1-8 | Identical |
| 9:1-21 | 9:1-21 | 9:1-21 | The Vulgate joins Hebrew 9 and 10 |
| 10:1-18 | 9:22-39 | 9:22-39 | |
| 11-113 | 10-112 | 10-112 | Vulgate number −1, same verses |
| 114:1-8 | 113:1-8 | 113:1-8 | The Vulgate joins Hebrew 114 and 115 |
| 115:1-18 | 113:9-26 | 113:9-26 | |
| 116:1-9 | 114:1-9 | 114:1-9 | The Vulgate splits Hebrew 116 |
| 116:10-19 | 115:1-10 | 115:10-19 | DRB keeps the Hebrew verse numbers |
| 117-146 | 116-145 | 116-145 | Vulgate number −1, same verses |
| 147:1-11 | 146:1-11 | 146:1-11 | The Vulgate splits Hebrew 147 |
| 147:12-20 | 147:1-9 | 147:12-20 | DRB keeps the Hebrew verse numbers |
| 148-150 | 148-150 | 148-150 | Identical |

A verse past the end of one of these Hebrew psalms is rejected for every edition (`Psalm 9,22`: there is no verse 22 in Hebrew 9, which ends at 21), rather than mapped onto the next psalm's verses. A whole psalm in one of the split zones becomes the verse span it occupies: Hebrew 10 is VGCL 9:22-39, Hebrew 116 is VGCL 114:1-115:10. A range is mapped end by end, so Hebrew 116:8-12 is VGCL 114:8-115:3.

The table agrees with vatican.va's headings (`PSALMUS 10 (Vg 9, 22-39)`, `PSALMUS 116 (114, 1-9; 115)`, `PSALMUS 147 (146, 1-11; 147)`) and with each edition's verse snapshot in `tests/fixtures/versification` (case `drb-psalm-115-147` records DRB's verse numbers).

### Verse numbers outside the split zones

Elsewhere the verse number is kept as it is. The Clementine and Douay-Rheims verse divisions differ from the Hebrew ones in a few places, and those are not mapped. Resolving all 2,523 Hebrew verses of the NVBSE snapshot for each edition, the ones that land on a verse the edition does not have are:

| Edition | Hebrew → edition | Why |
|---------|------------------|-----|
| VGCL | 16:11 → 15:11 | VGCL 15:10 holds Hebrew 16:10-11 (*Notas mihi fecisti vias vitae*) |
| VGCL, DRB | 56:14 → 55:14, 94:24 → 93:24 | Vulgate 55 and 93 have one verse fewer |
| DRB | 20:10 → 19:10, 29:11 → 28:11 | DRB 19 and 28 have one verse fewer |

Such a reference gets the usual out-of-bounds error, naming the edition and its own chapter (`there is no verse <11> at chapter <15> in the requested version VGCL, the last possible verse is <10>`). `PsalmNumberingSnapshotTest` lists them, so a change to the mapping or to the data shows up.

The Hebrew-numbered editions also divide a few psalms differently among themselves, as printed (checked in [#217](https://github.com/BibleGet-I-O/endpoint/issues/217)):

| Edition | Psalm | Stored as printed | Hebrew verse → edition |
|---------|-------|-------------------|------------------------|
| NABRE | 2 | 1-11: the emended "Accept correction … Blessed are all who take refuge in him!" is one verse 11 | 2:12 → 2:11 |
| NVBSE | 12, 44, 150 | the Hebrew last verse is printed inside the one before | 12:9 → 12:8, 44:27 → 44:26, 150:6 → 150:5 |
| NVBSE | 60 | *Da nobis auxilium* (Hebrew 13) closes v. 12 | 60:13 → 60:12, 60:14 → 60:13 |
| NVBSE | 94 | Hebrew 23 is printed as 23-24 | 94:23 → 94:23-24 |
| NVBSE | 72 | ends at 19: vatican.va has no *Defecerunt* (Hebrew 20) | 72:20 → none |

The NVBSE rows follow vatican.va, the only digital Nova Vulgata; the printed edition has not been checked (its Ps 108:13-14, the same lines as Ps 60:12-13, are two verses). Cases `nabre-psalm-2-11` and `nvbse-psalm-verse-division` in `tests/fixtures/versification/cases.json` record them. A client that maps Hebrew-numbered citations (a lectionary) can clamp a range to the chapter's last verse: NABRE `Ps 2:10-12a` becomes `Ps2:10-11`, the same text.

## Schema Impact

### Storage

Each edition stores the Psalms under its own numbering, chapter and verse:

- CEI2008 Psalm 23 → `chapter = 23` (Hebrew numbering)
- VGCL Psalm 22 → `chapter = 22` (Vulgate numbering, same psalm)
- CEI2008 records the Vulgate position of its psalm verses in `alt_ref` (e.g. `(9,22)`)

### Verse Counts

Because the two systems join and split psalms, the verse counts for a given psalm number differ between systems: Hebrew Psalm 9 has 21 verses, Vulgate Psalm 9 has 39 (it includes Hebrew 10). The idx tables reflect each edition's own counts, so `verses_last` for book 23 differs between Hebrew-numbered and Vulgate-numbered editions; validation uses each edition's own counts.

## Reading an edition in its own numbering

By default `/quote` reads a psalm reference as a Hebrew number (`numbering=hebrew`). With `numbering=edition`, chapter and verse are read in the edition's own numbering, so a Vulgate-numbered edition (VGCL, DRB) is addressed by its Vulgate numbers.

`/quote?query=Ps22&version=VGCL&numbering=edition` returns VGCL Psalm 22, which is Hebrew Psalm 23.

Every Psalms row of `/quote` and `/search*` results, in every edition, carries `psalm_hebrew`: the Hebrew position as `"chapter:verse"`. For the VGCL request above, the rows carry `"23:1"`, `"23:2"` and so on. The conversion is `toHebrew()` in `src/Pipeline/Transform/PsalmNumbering.php`.

## Citations copied from liturgical books

### Lettered psalms are read as written

Lectionaries that number the Psalter by the Vulgate cite the halves of a psalm that one numbering splits and the other
joins by a letter. `/quote` reads the letter as written ([#303](https://github.com/BibleGet-I-O/endpoint/issues/303)),
with or without a space, in either case, and on either number of a two-number citation:

| printed | by | read as (Hebrew) | VGCL / DRB |
|---------|----|------------------|------------|
| `Sal 113A (114), 1-2`, `Ps 113 A, 1-2` | CEI, *Ordo Lectionum Missae* | 114:1-2 | 113:1-2 |
| `Sal 113B (115), 3-4`, `Ps 113 B, 3-4. 5-6` | CEI, *Ordo Lectionum Missae* | 115:3-4, 5-6 | 113:11-12, 13-14 |
| `Psalm 115 (113B)` | Hebrew-first books (Dutch lectionary) | 115 | 113:9-26 |
| `Ps 147 (147B), 12-13` | AELF (French lectionary) | 147:12-13 | 147:1-2 (VGCL), 147:12-13 (DRB) |
| `Ps 147B` | | 147:12-20 | 147:1-9 (VGCL), 147:12-20 (DRB) |
| `Ps 147A` | | 147:1-11 | 146:1-11 |
| `Ps 9A`, `Ps 9B` | | 9, 10 | 9:1-21, 9:22-39 |

- **The verses of a half are the Hebrew psalm's**: the *Ordo*'s `Ps 113 B, 3-4` is the USCCB's `Ps 115:3-4`. A whole
  half of 147 is its span of verses.
- **The same with `numbering=edition`**: a lettered number names one psalm in both numberings. In a range, only the
  lettered end is read this way, and an unlettered end keeps the edition's own number (`Ps9B,3-22,1` in VGCL runs to
  VGCL 22:1). A range may run from one half to the other (`Ps113A,1-113B,3`).
- **Errors name the reference**: a letter on a psalm other than 9, 113 and 147 or on another book (`Ps21B`), a letter
  other than A or B (`Ps9C`), a letter on both numbers (`9A (9C)`), a second number that is neither the half's Hebrew
  nor its Vulgate number (`113B (114)`), and a verse outside the half (`9A,25`, `147A,15`).

Deployments from before #303 do not read the letter: in `Sal113B(115),3-4` the tokenizer takes `B` for the start of a
book name, and the query fails. A client that must also work with such a deployment can drop the letter and send the
Hebrew number with the same verses (`Sal114,1-2`, `Sal115,3-4`, `Ps147,12-13`).

### Bare Vulgate numbers still need a transform

| printed | by | what it means | send |
|---------|----|---------------|------|
| `Ps 114, 1-2` (no Hebrew number) | *Ordo Lectionum Missae*, Latin lectionaries | a bare Vulgate number, which `/quote` reads as Hebrew | the Hebrew number from the mapping table, or both numbers (`Ps114(116),1-2`) |
| `Sal 147` (no verses, no letter) | CEI | Vulgate 147, which is Hebrew 147:12-20 only | `Sal147B` or `Sal147,12-20`; a bare `147` with no verses fetches all of Hebrew 147 |

A Vulgate number where it equals the Hebrew one (1-8, 9 for Hebrew 9, 147 for Hebrew 147:12-20, 148-150) needs no
transform.

The [Liturgical Calendar API](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI) records lectionary
citations in each language's own convention (bare Hebrew in English, `Salmo 113B (115)` in Italian, `Psalm 115 (113B)`
in Dutch); its lectionary README lists them, with the number to send for each Bible edition.

## Impact on Client Applications

Clients should:

1. Send the psalm number as their source prints it: a Hebrew number, or both numbers in either order. A bare Vulgate number is read as a Hebrew number, so a citation from a Vulgate-numbered book needs its Hebrew number too (`Psalmo 88 (89)`).
2. Display the chapter and verse returned with each result, which are the edition's own, rather than the numbers requested, when the edition is Vulgate-numbered.
3. Note that psalm superscriptions ("A Psalm of David") are stored as verse text, typically in verse 1 or 2, not in the `title` columns.
