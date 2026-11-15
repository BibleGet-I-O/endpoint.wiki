# Esther Greek and Hebrew Variants

The Book of Esther is the most structurally complex book in the BibleGet schema. It is the **only book across all editions** that uses the `verseorigin` column to distinguish between Greek (Septuagint) and Hebrew (Masoretic) textual traditions.

## Background

The Hebrew Book of Esther has 10 chapters. The Greek Septuagint includes substantial additional material -- prayers, letters, and dream narratives -- that do not appear in the Hebrew text. Catholic Bibles include this material; how they organize it varies by edition and language tradition.

## The Three Patterns

### 1. Parallel Pattern (CEI2008, NABRE, NVBSE)

These editions present Greek and Hebrew as **two parallel versions of the same 10 chapters**. Each chapter exists twice: once with `verseorigin = 'HEBREW'` and once with `verseorigin = 'GREEK'`.

```
Chapter 1, HEBREW:  v1, v2, v3, ... v22       (base Hebrew text)
Chapter 1, GREEK:   v1(1a, 1b, ..., 1r),      (Greek additions before ch 1)
                    v1, v2, v3, ... v22        (Greek base text, often identical or near-identical)
```

The Greek chapters include:
- **Lettered sub-verses** (e.g., `verseequiv = '1a'` through `'1r'`) -- the Septuagint additions
- **Base verses** (e.g., `verseequiv = NULL` or `''`, `verse = 1` through `22`) -- the Greek version of the standard text

The **index table** reports 20 chapters: 10 HEBREW followed by 10 GREEK.

CEI 2008's Greek text carries the signs `⌈ ⌉` and `⊥`, which mark where the Nova Vulgata differs from the Greek text translated; see [CEI 2008's variant signs](Bible-Editions#cei-2008s-variant-signs).

**Cross-references (`versedescr`):**
| Edition | Format | Example |
|---------|--------|---------|
| CEI2008 | Empty | -- |
| NABRE | Lettered sections | `A:1`, `A:17`, `B:1`, `C:1` |
| NVBSE | Empty | -- |

### 2. Supplementary Pattern (VGCL, DRB)

These editions follow the Vulgate tradition, where the Greek additions are placed as **additional chapters 11-16** at the end of the book. The base chapters 1-10 also store both origins:

```
Chapter 1, HEBREW:   v1, v2, ... v22     (Hebrew base text)
Chapter 1, GREEK:    v1(1a, 1b, ..., 1r) (Greek additions, cross-referenced to ch 11-12)
                     v1, v2, ... v22     (Greek base -- same text as Hebrew for DRB/VGCL)
...
Chapter 10, HEBREW:  v1, v2, v3          (Hebrew base)
Chapter 10, GREEK:   v1, v2, v3          (Greek base, same text)
                     v4, v5, ... v13     (Greek continuation)
Chapter 11, GREEK:   v1, v2, ... v12     (Mordecai's dream)
Chapter 12, GREEK:   v1, v2, ... v6      (The conspiracy)
Chapter 13, GREEK:   v1, v2, ... v18     (Haman's edict + Mordecai's prayer)
Chapter 14, GREEK:   v1, v2, ... v19     (Esther's prayer)
Chapter 15, GREEK:   v1, v2, ... v19     (Esther before the king)
Chapter 16, GREEK:   v1, v2, ... v24     (The royal decree)
```

The **index table** reports 16 chapters.

**Cross-references (`versedescr`):** The lettered sub-verses in chapters 1-10 carry `versedescr` values that reference the corresponding chapter:verse in the supplementary chapters (e.g., `11:2`, `12:1`, `16:24`).

### 3. Hebrew-Only Pattern (BLPD, LUZZI)

These editions store only the Hebrew base text (or have not yet had Greek additions imported):

```
Chapter 1:  v1, v2, ... v22    (verseorigin = 'HEBREW' or NULL)
...
Chapter 10: v1, v2, v3
```

The **index table** reports 10 chapters. No `verseorigin` distinction in the data.

## Cross-Reference Mapping

The Greek additions in chapters 11-16 (supplementary pattern) correspond to the lettered sub-verses in chapters 1-10:

| Inline Location | verseequiv | versedescr | Supplementary Chapter | Content |
|----------------|------------|------------|----------------------|---------|
| Ch 1, v1 | 1a - 1r | 11:2 - 12:6 | Ch 11-12 | Mordecai's dream and the conspiracy |
| Ch 3, v13 | 13a - 13g | 13:1 - 13:7 | Ch 13:1-7 | Text of Haman's edict |
| Ch 4, v8 | 13a - 13b | 15:2 - 15:3 | Ch 15:1-3 | Introduction to Esther's audience |
| Ch 4, v17 | 17a - 17ff | 13:8 - 14:19 | Ch 13:8-18, Ch 14 | Prayers of Mordecai and Esther |
| Ch 5, v1 | 1a - 1k | 15:5 - 15:14 | Ch 15:4-19 | Esther before the king (expanded) |
| Ch 5, v2 | 2a - 2d | 15:16 - 15:19 | Ch 15:16-19 | King's response (expanded) |
| Ch 8, v12 | 12a - 12z | 16:1 - 16:24 | Ch 16 | Text of the royal decree |
| Ch 10, v3 | 3a - 3l | 10:4 - 10:13 | (inline in ch 10) | Mordecai's interpretation of his dream |

**Note:** The letter `j` is skipped in all lettering sequences (a, b, c, ... i, k, l, ...) across all editions. Double letters (aa, bb, ...) are used when the single-letter alphabet is exhausted.

## Alignment Strategy

When comparing the same Esther passage across editions:

1. **Hebrew base text** aligns directly: `(book=19, chapter=N, verse=V, verseorigin='HEBREW')` is comparable across all editions for chapters 1-10.

2. **Greek additions** require mapping between the two storage patterns:
   - Parallel editions (CEI2008, NABRE): Greek additions are lettered sub-verses within chapters 1-10
   - Supplementary editions (VGCL, DRB): Greek additions are also lettered sub-verses within chapters 1-10, AND are duplicated as full text in chapters 11-16

3. **Chapter 10 overlap**: In the supplementary pattern, chapter 10 verses 4-13 are GREEK-only continuations. In the parallel pattern, the same content appears as lettered sub-verses of chapter 10, verse 3 (3a through 3l).

## Impact on Client Applications

Clients requesting Esther text should:
- Specify whether they want HEBREW, GREEK, or both via the API
- Be prepared for different chapter counts depending on the edition
- Use `verseequiv` for display when present
- Understand that `versedescr` provides the cross-reference to the supplementary chapter numbering (VGCL/DRB tradition)
