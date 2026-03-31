# Deuterocanonical Books

The BibleGet API uses a 73-book numbering system based on the Catholic biblical canon. Protestant editions that exclude the deuterocanonical books simply omit those book numbers; the numbering of the remaining books stays consistent.

## Catholic vs Protestant Canon

The Catholic canon includes 7 books (and additions to 2 others) that are not in the Protestant canon:

| BG Book # | Book Name | Catholic | Protestant |
|-----------|-----------|----------|------------|
| 17 | Tobit | Yes | No |
| 18 | Judith | Yes | No |
| 20 | 1 Maccabees | Yes | No |
| 21 | 2 Maccabees | Yes | No |
| 27 | Wisdom | Yes | No |
| 28 | Sirach (Ecclesiasticus) | Yes | No |
| 32 | Baruch (incl. Letter of Jeremiah) | Yes | No |

Additionally:
- **Daniel** (book 34): Catholic editions have 14 chapters (including Susanna, Bel and the Dragon); Protestant editions have 12
- **Esther** (book 19): Catholic editions may include Greek additions; Protestant editions have Hebrew text only

## Schema Impact

### Book Numbering Is Stable

The book number assignment (1-73) never changes between editions. A Protestant edition like LUZZI simply has no rows for books 17, 18, 20, 21, 27, 28, and 32. This means:
- `WHERE book = 23` always means Psalms, regardless of edition
- Cross-edition joins on `book` are always valid
- The idx table for a Protestant edition has 66 rows; Catholic has 73

### Chapter Count Differences

| Book | Catholic Chapters | Protestant Chapters |
|------|-------------------|---------------------|
| Daniel (34) | 14 | 12 |
| Esther (19) | 10-16 (varies by edition) | 10 |
| Baruch (32) | 5-6 (varies) | (absent) |

### The `canon` Column

The `versions_available` table records each edition's canon type:
```sql
canon ENUM('CATHOLIC', 'PROTESTANT')
```

This allows client applications to filter or adapt their behavior based on the edition's canon.

## Baruch and the Letter of Jeremiah

Baruch (book 32) has a variable chapter count across Catholic editions:

| Chapters | Editions | Notes |
|----------|----------|-------|
| 6 | CEI2008, NABRE, NVBSE, VGCL, BLPD | Chapter 6 = Letter of Jeremiah |
| 5 | (legacy DRB) | Letter of Jeremiah was not included |

The standard going forward is 6 chapters, with chapter 6 being the Letter of Jeremiah. Some older sources separate the Letter of Jeremiah as a standalone book, but the BibleGet schema treats it as Baruch chapter 6.

## Daniel's Deuterocanonical Additions

Daniel's extra material in Catholic editions is stored as part of the unified chapter structure, not as Greek/Hebrew variants. The additions create the most complex verse-numbering divergence in the API after Esther:

| Content | Catholic Location | Impact |
|---------|-------------------|--------|
| Prayer of Azariah + Song of the Three Young Men | Chapter 3, v24-90 | Chapter 3 has 100 verses (Catholic) vs 30 (Protestant); causes a ch3/ch4 boundary shift |
| Susanna | Chapter 13 | Entire chapter absent in Protestant editions |
| Bel and the Dragon | Chapter 14 | Entire chapter absent in Protestant editions |

No `verseorigin` distinction is used -- the additions are simply part of the text. This differs from Esther, where Greek additions are explicitly tagged.

See [[Daniel Deuterocanonical Additions]] for the full verse mapping, cross-edition differences, and alignment strategy.
