# Index Tables

Each Bible edition has a corresponding `{VERSION}_idx` table that summarizes the shape of the edition: how many chapters each book has, how many verses each chapter contains, and the display names for books in the edition's language.

## Table Structure

```sql
CREATE TABLE `{VERSION}_idx` (
    book         INT         NOT NULL PRIMARY KEY,
    chapters     INT         NOT NULL DEFAULT 0,
    verses_count TEXT        DEFAULT NULL,
    verses_last  TEXT        DEFAULT NULL,
    fullname     VARCHAR(30) DEFAULT NULL,
    abbrev       VARCHAR(10) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Column Descriptions

| Column | Purpose |
|--------|---------|
| `book` | Book number (1-73), primary key |
| `chapters` | Total number of chapters in this book for this edition |
| `verses_count` | Comma-separated list of verse counts per chapter (one value per chapter) |
| `verses_last` | Comma-separated list of the highest verse number per chapter |
| `fullname` | Book name in the edition's language (e.g., "Genesis", "Genesi", "Genesis") |
| `abbrev` | Standard abbreviation in the edition's language (e.g., "Gen", "Gn", "Est") |

### verses_count vs verses_last

These two columns differ when a chapter has gaps in its verse numbering (i.e., a verse number is skipped):

- `verses_count` = the **actual number of verses** stored for that chapter
- `verses_last` = the **highest verse number** in that chapter

For most chapters they are identical. They diverge when a verse number is missing from the source text (e.g., if a chapter has verses 1-16 but verse 2 is absent, `verses_count` = 15 while `verses_last` = 16).

### Counting Rules

Verse counts include only **base verses** (distinct verse numbers). Lettered sub-verses (e.g., `1a`, `1b`: `verse_segment` set, `verseequiv` before migration `046`) are not counted separately; they are considered part of their parent verse.

## Handling Esther Variants in the Index

Editions handle the Esther Greek/Hebrew variants differently in their idx tables:

### Supplementary Pattern (VGCL, DRB)

These editions store Greek additions as separate chapters (11-16) with distinct chapter numbers. The idx has **16 entries** for Esther, one per chapter:

```
chapters = 16
verses_count = 22,23,15,17,14,14,10,17,32,13,12,6,18,19,19,24
                |--- ch 1-10 (base) ---| |--- ch 11-16 (Greek additions) ---|
```

For chapters 1-10 (which have both HEBREW and GREEK base verses), the count reflects the verse count across both origins (they share the same verse numbers, so `COUNT(DISTINCT verse)` yields the same result regardless of which origin is counted).

### Parallel Pattern (CEI2008, NABRE, NVBSE, BLPD)

These editions store Greek and Hebrew as parallel versions of the same chapters (1-10). The idx has **20 entries** for Esther: 10 HEBREW chapters listed first, then 10 GREEK chapters:

```
chapters = 20
verses_count = 22,23,15,17,14,14,10,16,31,3,22,23,15,17,14,14,10,17,32,3
                |--- HEBREW ch 1-10 ---| |--- GREEK ch 1-10 ---|
```

### Hebrew-Only Pattern (LUZZI)

LUZZI includes only the Hebrew text of Esther (no Greek additions); BLPD did too until migration `039` added its Greek text. The idx has **10 entries**:

```
chapters = 10
verses_count = 22,23,15,17,14,14,10,17,32,3
```

## Generation

The stored procedure `generate_bible_idx` automatically detects which pattern applies and generates the idx accordingly. See [[Stored Procedures]].

## Name Resolution

The `fullname` and `abbrev` columns are populated from the `biblebooks_fullname` and `biblebooks_abbr` lookup tables, using the language column that matches the edition's language (e.g., `ENGLISH` for DRB/NABRE, `ITALIAN` for CEI2008, `LATIN` for VGCL/NVBSE).

When multiple names or abbreviations exist (separated by ` | ` in the lookup tables), the first value is used.
