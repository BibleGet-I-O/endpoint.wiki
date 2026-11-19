# Esther Greek and Hebrew Variants

The Book of Esther is the most structurally complex book in the BibleGet schema. It is the **only book across all editions** that uses the `text_tradition` column (`'GREEK'` / `'HEBREW'`) to distinguish between Greek (Septuagint) and Hebrew (Masoretic) textual traditions. The column was `verseorigin` before migration `046` and still is on the v3 API, whose quote parameter is likewise `preferorigin`; on v4 the parameter is `text_tradition` (default `GREEK`).

## Background

The Hebrew Book of Esther has 10 chapters. The Greek Septuagint includes substantial additional material -- prayers, letters, and dream narratives -- that do not appear in the Hebrew text. Catholic Bibles include this material; how they organize it varies by edition and language tradition.

## The Three Patterns

### 1. Parallel Pattern (CEI2008, NABRE, NVBSE, BLPD)

These editions present Greek and Hebrew as **two parallel versions of the same 10 chapters**. Each chapter exists twice: once with `text_tradition = 'HEBREW'` and once with `text_tradition = 'GREEK'`. BLPD has followed this pattern since migration `039` added its Greek text.

```
Chapter 1, HEBREW:  v1, v2, v3, ... v22       (base Hebrew text)
Chapter 1, GREEK:   v1(1a, 1b, ..., 1r),      (Greek additions before ch 1)
                    v1, v2, v3, ... v22        (Greek base text, often identical or near-identical)
```

The Greek chapters include:
- **Lettered sub-verses** (e.g., `verse = 1`, `verse_segment = 'a'` through `'r'`, printed 1a-1r) -- the Septuagint additions
- **Base verses** (`verse_segment = NULL`, `verse = 1` through `22`) -- the Greek version of the standard text

The **index table** reports 20 chapters: 10 HEBREW followed by 10 GREEK.

CEI 2008's Greek text carries the signs `⌈ ⌉` and `⊥`, which mark where the Nova Vulgata differs from the Greek text translated; see [CEI 2008's variant signs](Bible-Editions#cei-2008s-variant-signs).

**Printed labels and cross-references** (before migration `046`, both in `versedescr`):

| Edition | Column | Example |
|---------|--------|---------|
| CEI2008 | -- | -- |
| NABRE | `verse_label`: NABRE prints the additions as lettered sections | `A:1`, `A:17`, `B:1`, `C:1` … `F:11` |
| NVBSE, BLPD | -- | -- |

NABRE's rows also carry the lettered identity (`verse_segment`) of the other editions: E:21 is 8:12v, for instance. Migration `047` corrected two NABRE slips: E:21 had been stored in chapter 9 (between 8:12u and 8:12x, so a Greek quote of Est 8:12 missed it), and 10:3e had been labelled F:4, the label of 10:3d (it is F:5).

### 2. Supplementary Pattern (VGCL, DRB)

These editions follow the Vulgate tradition, where the Greek additions are placed as **additional chapters 11-16** at the end of the book. The base chapters 1-10 also store both origins:

```
Chapter 1, HEBREW:   v1, v2, ... v22     (Hebrew base text)
Chapter 1, GREEK:    v1(1a, 1b, ..., 1r) (Greek additions, cross-referenced to ch 11-12)
                     v1, v2, ... v22     (Greek base -- same text as Hebrew for DRB/VGCL)
...
Chapter 10, HEBREW:  v1, v2, v3          (VGCL: Hebrew base only)
                     v1, v2, ... v13     (DRB: 1-13, the continuation included)
Chapter 10, GREEK:   v1, v2, v3          (Greek base, same text)
                     v4, v5, ... v13     (Greek continuation)
Chapter 11, GREEK:   v1, v2, ... v12     (Mordecai's dream)
Chapter 12, GREEK:   v1, v2, ... v6      (The conspiracy)
Chapter 13, GREEK:   v1, v2, ... v18     (Haman's edict + Mordecai's prayer)
Chapter 14, GREEK:   v1, v2, ... v19     (Esther's prayer)
Chapter 15, GREEK:   v1, v2, ... v19     (Esther before the king)
Chapter 16, GREEK:   v1, v2, ... v24     (The royal decree)
```

The **index table** reports 16 chapters (DRB and VGCL alike: chapter 10 has 13 verses).

**Storage order is not reading order** in these two tables: DRB stores HEBREW 1-10, then GREEK 11-16, then the lettered sub-verses, then GREEK 1-9, then GREEK 10; VGCL stores GREEK 10:4-13 before GREEK 10:1-3. A query that reads them in printed order must sort by chapter and verse, not by `sort_order` alone (see below).

**Cross-references (`alt_ref`; `versedescr` before migration `046`, and on v3):** The lettered sub-verses in chapters 1-10 carry `alt_ref` values that reference the corresponding chapter:verse in the supplementary chapters (e.g., `11:2`, `12:1`, `16:24`).

Two import slips were corrected by migration `046`: VGCL had stored the Greek 1:1n-1:1r (A:13-17, Vulgate 12:2-6) at verses 1:2-1:6, which are the Greek text's own verses; they are now at 1:1 as in every other edition. DRB had labelled its 4:8 additions (Vulgate 15:2-3) `13a`/`13b`; they are now `8a`/`8b`, as in VGCL.

### 3. Hebrew-Only Pattern (LUZZI)

These editions store only the Hebrew base text. (BLPD was in this group until migration `039` added its Greek text.)

```
Chapter 1:  v1, v2, ... v22    (text_tradition = NULL)
...
Chapter 10: v1, v2, v3
```

The **index table** reports 10 chapters. No `text_tradition` distinction in the data.

## Cross-Reference Mapping

The Greek additions in chapters 11-16 (supplementary pattern) correspond to the lettered sub-verses in chapters 1-10:

| Inline Location | Lettered verses (`verse` + `verse_segment`) | `alt_ref` (VGCL/DRB) | Supplementary Chapter | Content |
|----------------|------------|------------|----------------------|---------|
| Ch 1, v1 | 1a - 1r | 11:2 - 12:6 | Ch 11-12 | Mordecai's dream and the conspiracy |
| Ch 3, v13 | 13a - 13g | 13:1 - 13:7 | Ch 13:1-7 | Text of Haman's edict |
| Ch 4, v8 | 8a - 8b | 15:2 - 15:3 | Ch 15:1-3 | Introduction to Esther's audience |
| Ch 4, v17 | 17a - 17ff | 13:8 - 14:19 | Ch 13:8-18, Ch 14 | Prayers of Mordecai and Esther |
| Ch 5, v1 | 1a - 1k | 15:5 - 15:14 | Ch 15:4-19 | Esther before the king (expanded) |
| Ch 5, v2 | 2a - 2d | 15:16 - 15:19 | Ch 15:16-19 | King's response (expanded) |
| Ch 8, v12 | 12a - 12z | 16:1 - 16:24 | Ch 16 | Text of the royal decree |
| Ch 10, v3 | 3a - 3l | 10:4 - 10:13 | (inline in ch 10) | Mordecai's interpretation of his dream |

**Note:** The letter `j` is skipped in all lettering sequences (a, b, c, ... i, k, l, ...) across all editions. Double letters (aa, bb, ...) are used when the single-letter alphabet is exhausted.

## Alignment Strategy

When comparing the same Esther passage across editions:

1. **Hebrew base text** aligns directly: `(book=19, chapter=N, verse=V, text_tradition='HEBREW')` is comparable across all editions for chapters 1-10.

2. **Greek additions** require mapping between the two storage patterns:
   - Parallel editions (CEI2008, NABRE, NVBSE, BLPD): Greek additions are lettered sub-verses within chapters 1-10
   - Supplementary editions (VGCL, DRB): Greek additions are also lettered sub-verses within chapters 1-10, AND are duplicated as full text in chapters 11-16

3. **Chapter 10 overlap**: In the supplementary pattern, chapter 10 verses 4-13 are GREEK-only continuations. In the parallel pattern, the same content appears as lettered sub-verses of chapter 10, verse 3 (3a through 3l).

## Impact on Client Applications

Clients requesting Esther text should:
- Specify whether they want HEBREW or GREEK via the API (`text_tradition` parameter on v4, `preferorigin` on v3; default GREEK)
- Be prepared for different chapter counts depending on the edition
- Display `verse_label` when present (NABRE's `A:1` …), else `verse` followed by `verse_segment` (`1a`); v3 gives `verseequiv` (`'1a'`), and NABRE's labels in `versedescr`
- Understand that `alt_ref` (v3: `versedescr`) provides the cross-reference to the supplementary chapter numbering (VGCL/DRB tradition)

## Chapter and verse numbers on the v4 quote endpoint

The `numbering` parameter decides how a reference into Esther is read in the supplementary-pattern editions (VGCL, DRB):

- **`hebrew`** (default): the Vulgate chapters 11-16 are mapped onto the Greek lettered verses (`Est16` reads the Greek 8:12 with its lettered verses 8:12a ff., `Est11,2` the Greek 1:1 with 1:1a ff.), and a chapter 1-10 in the default `GREEK` tradition includes its lettered sub-verses (`Est1` gives 1:1a-1r, then 1:1-22).
- **`edition`**: Esther as the edition prints it. Chapters 11-16 are read as stored (`Est16` is DRB's own chapter 16, 24 verses), and unless the client passes `text_tradition`, the lettered sub-verses (`verse_segment` set) are left out of chapters 1-10, so `Est1` gives 1:1-22 once each and `Est10` gives 10:1-13 (10:4-13 are GREEK continuation verses, not lettered). An explicit `text_tradition` (`HEBREW` or `GREEK`) is applied as with `hebrew`, without the remapping. Rows come in chapter and verse order (then `sort_order`, which orders a verse's lettered rows), since the storage order is not the reading order. In VGCL, whose HEBREW chapter 10 has only 1-3, `Est10,4-13&version=VGCL&numbering=edition&text_tradition=HEBREW` passes validation (the index has 13 verses) but returns no rows.

The parallel-pattern editions (CEI2008, NABRE, NVBSE, BLPD) and LUZZI read the same either way.
