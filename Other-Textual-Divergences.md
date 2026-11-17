# Other Textual Divergences (MT vs LXX)

Beyond the major cases of [[Esther|Esther Greek and Hebrew Variants]], [[Daniel|Daniel Deuterocanonical Additions]], and [[Jeremiah|Jeremiah Textual Traditions]], several other biblical books show significant divergence between their Hebrew Masoretic Text (MT) and Greek Septuagint (LXX) forms. The Dead Sea Scrolls confirmed that many LXX divergences reflect genuinely different Hebrew source texts (*Vorlage*), not just translator liberties.

This page documents the known divergences, their current representation in the BibleGet database, and the alignment implications for the API.

## Currently Observed in the Database

### Tobit (book 17) -- Major Verse Count Divergence

Tobit has the **largest observed verse count divergence** of any book in the current database (excluding Esther's variant structure):

| Edition | Tradition | Total Verses |
|---------|-----------|-------------|
| VGCL | Vulgate (longer recension) | **298** |
| DRB | Vulgate (longer recension) | **298** |
| CEI2008 | Modern critical (shorter recension) | **248** |
| NABRE | Modern critical (shorter recension) | **244** |
| NVBSE | Modern critical (shorter recension) | **244** |
| BLPD | Modern critical (shorter recension) | **244** |
| LUZZI | _(absent -- Protestant canon)_ | -- |

The 54-verse difference between the Vulgate and modern critical editions reflects the textual history of Tobit: the book exists in a short Greek recension (GI), a longer Greek recension (GII), and an Aramaic/Hebrew version from the Dead Sea Scrolls (Qumran) that aligns more closely with the longer form. The Vulgate (and therefore VGCL/DRB) follows the longer tradition; modern Catholic translations follow the shorter critical text.

**Current handling:** No `text_tradition` or `verse_segment` is used. The verse count differences are simply a consequence of different source texts. Cross-edition alignment of Tobit between VGCL/DRB and modern editions requires chapter-by-chapter verse mapping.

### Job (book 22) -- Structural Differences in Later Chapters

Job shows notable verse redistribution across chapters between editions:

| Chapter | CEI2008 | VGCL / DRB | Difference | Notes |
|---------|---------|------------|------------|-------|
| 16 | 22 | 23 | -1 | |
| 31 | 41 | 40 | +1 | |
| 39 | 30 | 35 | **-5** | Largest per-chapter divergence |
| 40 | 32 | 28 | **+4** | Compensating redistribution |
| 41 | 26 | 25 | +1 | |
| 42 | 17 | 16 | +1 | |

Total verse counts: CEI2008 = 1,071; VGCL = 1,070; NVBSE = 1,069; LUZZI = 1,069.

The chapters 39-42 divergence is significant: 5 verses move from chapter 39 to chapter 40 between the Vulgate and modern traditions. This reflects the broader scholarly observation that the LXX of Job is roughly one-sixth shorter than the MT -- Origen noted the discrepancy and marked missing sections with asterisks in his Hexapla.

**BLPD anomaly (resolved):** BLPD used to have only **41 chapters** and **1,056 verses** for Job, a data import gap. Since migration `039` (BLPD rebuilt from the private BLPD-vatican archive) it has all 42 chapters.

**Printed labels:** NABRE prints the first words of Job 10:1 at the end of chapter 9. Since migration `045` that row is 10:1 with `printed_chapter = 9` and `verse_label = '10:1'` (before, it was stored as 9:35 with `verseequiv = '10:1a'`); see [[Versification Differences]].

### Exodus (book 2) -- Chapter 40 Divergence

The LXX substantially reorganizes and condenses the tabernacle construction narrative (chapters 35-40). In the current database, this is reflected only in chapter 40:

| Edition | Ch 40 Verses |
|---------|-------------|
| CEI2008 / NABRE / LUZZI | 38 |
| VGCL / DRB | **36** |
| BLPD | _(not checked but likely 38)_ |

Chapters 35-39 are identical across all editions. The 2-verse difference in chapter 40 is a minor reflection of the larger LXX/MT divergence in the tabernacle section.

Total Exodus verses: CEI2008/NABRE/LUZZI = 1,213; VGCL/DRB = 1,211; BLPD = 1,212.

### 1 Samuel (book 9) -- Minor Versification Differences

| Chapter | CEI2008 | NABRE / VGCL | Difference |
|---------|---------|-------------|------------|
| 2 | 35 | 36 | -1 |
| 20 | 42 | 42 (NABRE) / 43 (VGCL) | varies |
| 21 | 16 | 16 (NABRE) / 15 (VGCL) | varies |

The well-known LXX omission of a large portion of the Goliath narrative in chapters 17-18 is **not reflected in any current edition**. All editions have 58 verses in chapter 17 and 30 in chapter 18, following the MT.

### Ezekiel (book 33) -- No Reordering Observed

Papyrus 967 (an early LXX manuscript) places chapters 36-39 in a different order, but **no current edition reflects this**. Chapters 36-39 have identical verse counts across CEI2008, NABRE, VGCL, and DRB (38, 28, 23, 29 respectively).

Total verse counts vary slightly: CEI2008/NABRE = 1,273; VGCL/DRB = 1,272; NVBSE = 1,268.

**`verse_segment` usage:** NVBSE has 4 sub-verse entries in Ezekiel 40:42-43 (42a/42b, 43a/43b).

## Not Yet Reflected in the Database

The following known MT/LXX divergences exist in the scholarly literature but are **not currently represented** in any BibleGet edition:

### Proverbs (book 24) -- Section Reordering

The LXX arranges the internal sections of Proverbs chapters 22-31 in a significantly different order from the MT. However, in the current database, **Proverbs is perfectly aligned** between all editions -- every chapter has identical verse counts between CEI2008 and VGCL. All editions follow the MT arrangement.

### Joshua (book 6) -- Shorter LXX

The LXX of Joshua is noticeably shorter and has different placements for some passages (particularly parts of chapter 20). Current editions show only minor differences: CEI2008/NABRE = 658 verses; NVBSE = 660; LUZZI = 657.

### 1 Samuel (book 9) -- Goliath Narrative

The LXX omits a large portion of 1 Samuel 17-18, suggesting a shorter Hebrew *Vorlage*. No current edition reflects this -- all have the full MT text.

### Numbers (book 4) -- Passage Orderings

Various passage orderings and expansions differ between MT and LXX traditions. Current editions show only minor verse count differences: most have 1,288 total; NVBSE has 1,285.

### 1 Kings (book 11) -- Solomon Narratives

The LXX (titled "3 Kingdoms") has notable differences around the Solomon narratives and the placement of Jeroboam material. Current editions are largely aligned: most have 817 total verses; NVBSE has 815.

**`verse_segment` usage:** BLPD has 4 sub-verse entries in 1 Kings (9:17a/17b, 11:25a/25b).

## Verse Count Summary Across All Editions

| Book | CEI2008 | NABRE | NVBSE | VGCL | DRB | LUZZI | BLPD |
|------|---------|-------|-------|------|-----|-------|------|
| Exodus (2) | 1213 | 1213 | 1213 | **1211** | **1211** | 1213 | 1212 |
| Numbers (4) | 1288 | 1288 | **1285** | 1288 | 1288 | 1288 | 1288 |
| Joshua (6) | 658 | 658 | **660** | 658 | 658 | **657** | 658 |
| 1 Samuel (9) | 810 | **811** | 810 | **811** | **811** | **811** | 810 |
| 1 Kings (11) | 817 | 817 | **815** | 817 | 817 | 817 | 817 |
| Tobit (17) | **248** | **244** | **244** | **298** | **298** | -- | **244** |
| Job (22) | **1071** | 1071 | **1069** | **1070** | **1070** | **1069** | **1056** |
| Proverbs (24) | 915 | 915 | 915 | 915 | **914** | 915 | 915 |
| Ezekiel (33) | 1273 | 1273 | **1268** | **1272** | **1272** | 1273 | 1273 |

Bold values indicate divergence from the CEI2008 baseline.

## Alignment Strategy

### Current Approach

For all books listed on this page, the current approach is **implicit alignment**: editions store their own verse numbering without cross-references. Minor versification differences (±1-2 verses per chapter) are handled by the fact that most verses can still be matched by `(book, chapter, verse)` across editions.

### Recommendations for Future Work

1. **Tobit** deserves the most attention. The 54-verse gap between Vulgate and modern editions may warrant:
   - An `alt_ref` cross-reference mapping between VGCL/DRB verse numbers and modern edition verse numbers
   - Or at minimum, a documented chapter-by-chapter mapping table (similar to the Psalms mapping)

2. **Job chapters 39-42** should have a documented verse mapping between the Vulgate and modern traditions, as the redistribution of 5 verses between chapters 39-40 is significant enough to break naive alignment.

3. **BLPD Job** needs investigation -- the missing chapter (41 instead of 42) is likely a data import error.

4. **If LXX-based editions are added** in the future, the same approach recommended for [[Jeremiah|Jeremiah Textual Traditions]] should apply: store them as separate edition tables rather than attempting `text_tradition` merging, since the structural differences (section reordering in Proverbs, narrative omissions in 1 Samuel, tabernacle reorganization in Exodus) are too fundamental for verse-level tracking.

5. **The `text_tradition` column (`verseorigin` before migration `046`) should remain reserved for Esther**, where the Greek and Hebrew traditions are genuinely parallel alternative texts of the same narrative. For all other books, the divergences are better described as "different editions of the text" rather than "parallel traditions within a single edition."
