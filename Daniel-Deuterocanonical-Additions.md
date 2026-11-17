# Daniel: Deuterocanonical Additions

The Book of Daniel presents a significant cross-edition alignment challenge. Unlike Esther (which uses `text_tradition`, `verseorigin` before migration `046`, to distinguish textual traditions), Daniel's deuterocanonical additions are stored as **unified text** with no variant tracking -- yet the verse numbering diverges dramatically between Catholic and Protestant editions, and even among Catholic editions themselves.

## Overview

The Hebrew/Aramaic Book of Daniel has 12 chapters. The Greek Septuagint adds three blocks of material:

| Addition | Catholic Location | Content |
|----------|-------------------|---------|
| Prayer of Azariah + Song of the Three Young Men | Inserted into **chapter 3** (between v23 and the narrative resumption) | ~67 verses of prayer and canticle |
| Susanna | **Chapter 13** | 64-65 verses |
| Bel and the Dragon | **Chapter 14** | 42 verses |

These additions are present in all Catholic editions and absent from Protestant editions. No edition uses `text_tradition` for Daniel -- the additions are simply part of the canonical text.

## Chapter 3: The Major Alignment Problem

Chapter 3 is where the most complex divergence occurs. The deuterocanonical Prayer of Azariah and Song of the Three Young Men are inserted into the middle of the furnace narrative.

### Catholic Editions (100 verses)

```
v1-23:   Narrative — Nebuchadnezzar's golden statue, three youths thrown into furnace
v24:     "They walked about in the flames, singing to God" — transition verse
v25-45:  Prayer of Azariah (deuterocanonical)
v46-50:  Angel descends into the furnace, protects the three
v51:     The three sing together
v52-90:  Song of the Three Young Men / Benedicite (deuterocanonical)
v91-100: Narrative resumes — king's astonishment, decree
```

### Protestant Editions (30 verses)

```
v1-23:   Same narrative as Catholic v1-23
v24-30:  Narrative resumes — king's astonishment, decree (= Catholic v91-97)
```

No Prayer of Azariah. No Song of the Three Young Men. The story jumps directly from the youths being thrown into the furnace to the king's reaction.

### Verse Number Mapping (Chapter 3)

| Catholic | Protestant | Content |
|----------|-----------|---------|
| v1-23 | v1-23 | Identical narrative |
| v24-90 | _(absent)_ | Deuterocanonical additions |
| v91 | v24 | "Then King Nebuchadnezzar was astonished..." |
| v92 | v25 | "I see four men walking in the fire..." |
| v93 | v26 | Nebuchadnezzar approaches the furnace |
| v94 | v27 | Officials witness the miracle |
| v95 | v28 | Nebuchadnezzar praises God |
| v96 | v29 | Royal decree |
| v97 | v30 | The three youths prosper |
| v98-100 | _(overflow to ch4)_ | See below |

### The Chapter 3/4 Boundary Shift

Catholic chapter 3 has 100 verses, but Protestant chapter 3 has only 30. The last 3 Catholic verses of chapter 3 (v98-100) are absorbed into the **beginning** of Protestant chapter 4:

| Catholic | Protestant |
|----------|-----------|
| Ch 3, v98 | Ch 4, v1 |
| Ch 3, v99 | Ch 4, v2 |
| Ch 3, v100 | Ch 4, v3 |
| Ch 4, v1 | Ch 4, v4 |
| Ch 4, v2 | Ch 4, v5 |
| ... | ... |
| Ch 4, v34 | Ch 4, v37 |

This is why the verse counts differ:
- Catholic ch4: 34 verses
- Protestant ch4: 37 verses (3 overflow + 34)

## Verse Count Comparison Across All Chapters

There are three distinct "numbering families" for Daniel:

| Chapter | CEI2008 / NABRE / BLPD | VGCL / DRB | LUZZI (Protestant) |
|---------|------------------------|------------|---------------------|
| 1 | 21 | 21 | 21 |
| 2 | 49 | 49 | 49 |
| **3** | **100** | **100** | **30** |
| **4** | **34** | **34** | **37** |
| **5** | **30** | **31** | **31** |
| **6** | **29** | **28** | **28** |
| 7 | 28 | 28 | 28 |
| 8 | 27 | 27 | 27 |
| 9 | 27 | 27 | 27 |
| 10 | 21 | 21 | 21 |
| 11 | 45 | 45 | 45 |
| 12 | 13 | 13 | 13 |
| **13** | **64** | **65** | _(absent)_ |
| **14** | **42** | **42** | _(absent)_ |

### Differences Between Catholic Families

Even among Catholic editions, verse divisions differ in three places:

- **Chapter 5**: CEI2008/NABRE/BLPD have 30 verses; VGCL/DRB have 31. The Vulgate tradition splits one verse differently.
- **Chapter 6**: CEI2008/NABRE/BLPD have 29 verses; VGCL/DRB have 28. (Compensating split.)
- **Chapter 13** (Susanna): CEI2008/NABRE/BLPD have 64 verses; VGCL/DRB have 65.

## How Each Edition Handles the Cross-Reference

### BLPD, NVBSE: Explicit `alt_ref` Mapping

BLPD and, since migration `041`, NVBSE (whose text used to begin with the number) cross-reference the Hebrew/Protestant verse numbers within the Catholic 100-verse chapter 3 in `alt_ref` (in `verseequiv` before migration `046`, and still on v3):

```
verse=91,  alt_ref='24'   →  Protestant v24
verse=92,  alt_ref='25'   →  Protestant v25
...
verse=100, alt_ref='33'   →  Protestant v33
```

This makes BLPD and NVBSE the most explicit about the alignment. Verses 1-90 have no `alt_ref` (no Protestant equivalent for the deuterocanonical portion).

### NVBSE: Embedded Protestant Numbers in Text (fixed by migration `041`)

Until migration `041`, the Nova Vulgata embedded the Protestant verse numbers directly in the verse text content rather than using `verseequiv`:

```
verse=91:  text="24 Tunc Nabuchodonosor rex obstupuit..."
verse=92:  text="25 Respondit et ait..."
```

This was a data quality issue: `041` moved the numbers out of the text into `verseequiv`, and `046` moved them to `alt_ref`.

### CEI2008, NABRE, VGCL, DRB: No Cross-Reference

These editions store the 100-verse chapter 3 without any explicit mapping to the Protestant numbering. The alignment must be inferred from the content.

## Chapters 13-14: Susanna, Bel and the Dragon

### Susanna (Chapter 13)

Present in all Catholic editions. Absent in LUZZI (Protestant).

The NABRE has a notable structural quirk: chapter 13 verse numbering appears to start at 1, then jump to 10 (verses 2-9 may be stored differently or absent). This needs investigation.

### Bel and the Dragon (Chapter 14)

Present in all Catholic editions (42 verses). Absent in LUZZI.

The NABRE shows the same verse gap pattern as chapter 13.

The Vulgate tradition (VGCL, DRB) starts chapter 14 differently from modern translations. The opening verse about King Astyages is absent; the chapter begins with "And Daniel was the king's guest" rather than the modern critical text's historical introduction.

## Why `text_tradition` Is Not Used

Unlike Esther, where the Greek and Hebrew texts are genuinely different versions of the same narrative, Daniel's deuterocanonical additions are **insertions** -- new material that doesn't replace or parallel existing Hebrew text. There is no "Hebrew version of the Prayer of Azariah" to compare against. The additions either exist (Catholic) or don't (Protestant).

This is why the `text_tradition` column (v3: `verseorigin`) is `NULL` for Daniel in every edition. The distinction is handled at the **edition level** (Catholic editions include the material; Protestant editions don't) rather than at the verse level.

## Alignment Strategy

When aligning Daniel across editions:

1. **Chapters 1-2, 7-12**: Direct alignment. Same verse numbers, same content.

2. **Chapter 3**: Requires the verse mapping described above.
   - Catholic v1-23 = Protestant v1-23
   - Catholic v24-90 has no Protestant equivalent
   - Catholic v91-100 = Protestant v24-33
   - Catholic v98-100 may overflow to Protestant ch4:1-3

3. **Chapters 4-6**: Offset alignment may be needed due to the ch3/4 boundary shift and minor verse count differences between Catholic families.

4. **Chapters 13-14**: Only present in Catholic editions. No alignment needed with Protestant.

## Recommendations

1. **Adopt the BLPD approach**: All editions should populate `alt_ref` for Daniel ch3 v91-100 with the corresponding Protestant verse numbers (24-33). This makes the cross-reference explicit and queryable.

2. ~~**Fix NVBSE**: Extract the embedded Protestant verse numbers from the text content into the `verseequiv` column.~~ Done by migration `041` (now `alt_ref`).

3. **Document the ch3/4 boundary shift**: Client applications need to know that Protestant Daniel 4:1-3 corresponds to Catholic Daniel 3:98-100.

4. **Investigate NABRE verse gaps**: The apparent missing verses 2-9 in chapters 13-14 need investigation -- this may be a data import issue or a different verse numbering convention.
