# Database Schema

Every Bible edition in the BibleGet API is stored in a pair of tables:
- **`{VERSION}`** -- the verse text table (e.g., `CEI2008`, `NABRE`, `DRB`)
- **`{VERSION}_idx`** -- the index/metadata table (e.g., `CEI2008_idx`)

All editions share the same column structure, enabling uniform query logic across languages and traditions.

## Verse Text Table

```sql
CREATE TABLE `{VERSION}` (
    testament    TINYINT(1)                    NOT NULL,
    section      INT(2)                        NOT NULL,
    book         INT(2)                        NOT NULL,
    chapter      INT(2)                        NOT NULL,
    versedescr   VARCHAR(10)                   DEFAULT NULL,
    verse        INT(3)                        NOT NULL,
    verseequiv   VARCHAR(10)                   DEFAULT NULL,
    verseorigin  ENUM('GREEK','HEBREW')        DEFAULT NULL,
    text         VARCHAR(900)                  NOT NULL DEFAULT '',
    title1       VARCHAR(100)                  DEFAULT NULL,
    title2       VARCHAR(100)                  DEFAULT NULL,
    title3       VARCHAR(100)                  DEFAULT NULL,
    verseID      INT(5)                        NOT NULL AUTO_INCREMENT,
    PRIMARY KEY (verseID),
    UNIQUE KEY `bcv` (book, chapter, verse, verseequiv, verseorigin),
    FULLTEXT KEY `versetext` (text),
    FULLTEXT KEY `title1` (title1),
    FULLTEXT KEY `title2` (title2),
    FULLTEXT KEY `title3` (title3)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### Column Descriptions

| Column | Type | Purpose |
|--------|------|---------|
| `testament` | TINYINT | 1 = Old Testament, 2 = New Testament |
| `section` | INT | Grouping within the testament (see [[Book Numbering]]) |
| `book` | INT | Canonical book number, 1-73 (see [[Book Numbering]]) |
| `chapter` | INT | Chapter number within the book |
| `verse` | INT | Verse number -- always an integer, used for **ordering** |
| `verseequiv` | VARCHAR(10) | Display label for sub-verses (e.g., `1a`, `3k`). Used for **display**, nullable |
| `versedescr` | VARCHAR(10) | Cross-reference to an alternate numbering system (e.g., Vulgate chapter:verse for Greek Esther additions). Nullable |
| `verseorigin` | ENUM | `'GREEK'`, `'HEBREW'`, or `NULL`. Distinguishes textual traditions where a book exists in both (see [[Esther Greek and Hebrew Variants]]) |
| `text` | VARCHAR(900) | The verse text |
| `title1`-`title3` | VARCHAR(100) | Section headings that appear before this verse. Nullable |
| `verseID` | INT AUTO_INCREMENT | Primary key. Defines insertion order, used for correct display sequencing |

### The Unique Key: `bcv`

The composite unique key `(book, chapter, verse, verseequiv, verseorigin)` is the foundation of cross-edition interoperability. It guarantees that every verse -- including sub-verses and Greek/Hebrew variants -- can be uniquely addressed.

See [[Unique Verse Identification]] for the rationale and edge cases.

## Versions Registry Table

The `versions_available` table is the central registry of all Bible editions:

```sql
CREATE TABLE versions_available (
    sigla            VARCHAR(10)                     NOT NULL PRIMARY KEY,
    fullname         VARCHAR(150)                    NOT NULL,
    year             INT(4)                          NOT NULL,
    language         VARCHAR(50)                     NOT NULL,
    copyright        TINYINT(1)                      NOT NULL,
    copyright_holder VARCHAR(255)                    NOT NULL,
    imprimatur       TINYINT(1)                      NOT NULL,
    canon            ENUM('CATHOLIC','PROTESTANT')   DEFAULT NULL,
    notes            VARCHAR(1500)                   NOT NULL,
    type             ENUM('BIBLE','LITERATURE')      NOT NULL DEFAULT 'BIBLE'
);
```

The `sigla` column (primary key) stores the version abbreviation (e.g., `DRB`, `CEI2008`). This abbreviation doubles as the table name for that edition's verse data.

> **Note:** The column name `sigla` is an Italian/Latin term meaning "abbreviation". A refactoring to the English term `abbreviation` is tracked in the repository issues.

## Index Metadata Table

See [[Index Tables]] for the full specification.
