# Lettered Sub-Verses

Some verses in certain Bible editions are subdivided into lettered parts (e.g., verse 1a, 1b, 1c). The letter is stored in the `verse_segment` column, apart from the integer `verse` column used for ordering: 1a is `verse = 1, verse_segment = 'a'`. Before migration `046` the whole label was in `verseequiv` (`'1a'`), as it still is in the legacy v3 MariaDB tables.

## How Sub-Verses Work

```
verse = 1,  verse_segment = NULL  →  display as "verse 1"      (base verse)
verse = 1,  verse_segment = 'a'   →  display as "verse 1a"     (sub-verse)
verse = 1,  verse_segment = 'b'   →  display as "verse 1b"     (sub-verse)
verse = 3,  verse_segment = NULL  →  display as "verse 3"      (next base verse)
```

- `verse` (INT) is used for **ordering** -- sub-verses share their parent's verse number
- `verse_segment` (VARCHAR) is used for **display** -- clients should show `verse` followed by it when present (an edition's own `verse_label`, such as NABRE's `A:1` in Esther, takes precedence)
- `verse_segment` holds only the printed letter(s), `a` … `kk`; it never holds a number (a number in another numbering scheme is in `alt_ref`)
- Sub-verses are part of the `<T>_identity` unique key, so `(book, chapter, verse=1, verse_segment='a')` is a distinct row

## Letters in a query

Liturgical books cite parts of a verse with letters, and a query may carry them: one part (`Gen 2,4a`), several consecutive parts (`Ps 16,10-11ab`), or a span of parts within one verse (`Ps 110,1b-e`, verse 1 from part b to part e). The letters must run in alphabetical order without a gap (`ab`, `bcd`), and a span must end on a later letter; anything else (`3ex`) is a notation error. A hyphen followed by a number is a verse range as usual (`3ab-4`, `1b-2a`).

The letters do not select a `verse_segment`: the whole verse is returned, with all its sub-verses where the edition has them. Multi-letter parts and spans are accepted since [#211](https://github.com/BibleGet-I-O/endpoint/issues/211); before that only a single letter was.

## Lettering Conventions

All editions skip the letter **j** in their sequences:
```
a, b, c, d, e, f, g, h, i, k, l, m, n, o, p, q, r, s, t, u, v, x, y, z
```

When the single-letter alphabet is exhausted (rare), double letters are used:
```
... x, y, z, aa, bb, cc, dd, ee, ff
```

This occurs in Esther chapter 4, verse 17, which has additions from 17a through 17ff (covering the prayers of Mordecai and Esther).

## Editions Using Sub-Verses

### Esther (book 19) -- All Catholic editions with Greek additions

This is by far the most common use of sub-verses. See [[Esther Greek and Hebrew Variants]] for full details.

| Edition | Sub-verse usage in Esther |
|---------|--------------------------|
| CEI2008 | Chapters 1-10 GREEK: lettered additions (1a-1r, 13a-13g, 17a-17ff, etc.) |
| NABRE | Same pattern as CEI2008 |
| NVBSE | Chapters 1-10 GREEK: fewer additions than CEI2008 (1a-1k for ch1) |
| VGCL | Chapters 1-10 GREEK: same additions, with the Vulgate position in `alt_ref` (`versedescr` before migration `046`) |
| DRB | Same pattern as VGCL |
| BLPD | Chapters 1-10 GREEK since migration `039`: same pattern as CEI2008 |

### Non-Esther Sub-Verses

A few editions have occasional sub-verses in other books:

| Edition | Book | Location | Sub-verses |
|---------|------|----------|------------|
| **CEI2008** | Job (22) | 31:40 | 40a/40b (reading order 38, 39, 40a, 35, 36, 37, 40b) |
| **CEI2008** | Sirach (28) | 28:24, 28:25, 43:17 | 24a/24b, 25a/25b (order 24a, 25b, 24b, 25a); 17a/17b (order 17a, 16, 17b) |
| **CEI2008** | Isaiah (29) | 10:18 | 18a/18b (order 17, 18a, 19, 18b) |
| **NABRE** | Sirach (28) | 33:20, 41:14, 41:16, 41:20, 41:21, 47:9, 47:10 | 20a/20b, 14a/14b, 16a/16b, 20a/20b, 21c, 9b, 10b (printed order 33:20a, 21, 20b; 41:14b, 15, 14a; 41:21, 20a, 21c, 20b; 47:10, 9b, 10b) |
| **NVBSE** | 1 Chronicles (13) | 4:18 | 18a/18b |
| **NVBSE** | Ezekiel (33) | 40:42, 40:43 | 42a/42b, 43a/43b |
| **BLPD** | 1 Kings (11) | 9:17, 11:25 | 17a/17b, 25a/25b |
| **BLPD** | Job (22) | 14:14, 24:16 | 14a, 16a/16b |
| **BLPD** | Isaiah (29) | 7:8, 7:9 | 8a/8b, 9a/9b |
| **BLPD** | Obadiah (38) | 1:1 | 1b/1c |

The BLPD rows above are examples: since migration `039` BLPD has lettered verses in many more places (Gen 47, Josh 7, 2 Kgs 7, Ezra 3, Job 31:40c, several Psalms, Isaiah, Jeremiah, Baruch, Micah, Nahum). The complete, current list is the BLPD snapshot in the endpoint repo, `tests/fixtures/versification/BLPD.txt`.

These are rare but must be handled correctly by the unique key and by client applications.

The CEI2008 rows reproduce passages that CEI 2008 itself prints out of numerical order. They were restored by migration `025` (see [[Known Data Issues]]); before that, the halves were glued into a single row, or, in Job 31, numbered 35-41.

## Impact on Index Tables

Lettered sub-verses are **not counted separately** in the `{VERSION}_idx` table. The `verses_count` and `verses_last` columns reflect only base verse numbers. A chapter with verses 1 (including 1a-1r), 2, 3 has `verses_count = 3` and `verses_last = 3`.

## Impact on Verse Ordering

When displaying verses, the correct order is determined by:
1. `sort_order` (primary key; `verseID` before migration `046`, and still on v3) -- the definitive reading order. On PostgreSQL every edition table is numbered 1..n in reading order since migrations `025`, `027` and `028` (see [[Migrations]]). The API does not return it; responses carry `canonical_order`
2. Usually, but not always, equivalent: `verse` ASC, then `verse_segment` ASC (with NULL sorting before lettered values)

The second rule breaks where an edition prints verses out of numerical order. In CEI2008 Is 10, the reading order is 17, 18a, 19, 18b, and sorting by `verse` would put 18b before 19. The same applies to Sir 28:24-25, Sir 43:16-17 and Job 31:35-40. Sort by `canonical_order` (`sort_order` in the database).

Client applications should never sort by the full label (`'10a'`, as v3's `verseequiv` gives it) alphabetically as a primary sort, since `'10a'` would sort before `'2a'` in string comparison but after it numerically.
