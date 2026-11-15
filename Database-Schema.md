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
    title1       VARCHAR(255)                  DEFAULT NULL,
    title2       VARCHAR(255)                  DEFAULT NULL,
    title3       VARCHAR(255)                  DEFAULT NULL,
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
| `text` | VARCHAR(900) | The verse text, **formatted**: may carry the edition's layout tags (`<pof>`, `<po>`, `<sm>`, `<i>`, …, see [[Design Footnotes#existing-inline-markup-in-the-data]]) and newlines between poetic lines |
| `title1`-`title3` | VARCHAR(255) | Section headings that introduce this verse (`title1` = highest level). Widened from 100 by migration `017` (LUZZI has headings up to 182 chars). Nullable / empty |
| `verseID` | INT AUTO_INCREMENT | Primary key, used for display sequencing. In PostgreSQL every edition is numbered 1..n in reading order since migrations `025`, `027` and `028` (see [[Migrations]]). It is **not stable**: a rebuild renumbers it, so never use it as a persistent external key |

### PostgreSQL-only columns

The PostgreSQL schema (`bibleget_dev`, served by the v4 codebase) has `text` as `VARCHAR(2000)` (widened by migration `021` for VGCL's Sir 1:1, Prologue + verse 1) and adds these columns to every `{VERSION}` table. The legacy v3 MariaDB database deliberately does **not** have them (v3 is frozen); it does have the widened `title1`-`title3`.

| Column | Type | Purpose |
|--------|------|---------|
| `text_plain` | VARCHAR(2000) NOT NULL | `text` with the layout tags and CEI 2008's variant signs `⌈ ⌉ ⊥` (migration `034`, see [[Bible Editions]]) stripped and whitespace collapsed. **Derived, never written directly**: the `update_text_hash` trigger sets it to `bibleget_plain_text(text)` on every INSERT/UPDATE, so it cannot drift from `text`. Keyword search and both embedding models read this column. Added by migration `019` ([#123](https://github.com/BibleGet-I-O/endpoint/issues/123)) |
| `title_position` | SMALLINT | Where the headings in `title1`-`title3` go. `NULL` = before the verse (the normal case). A number = 0-based character offset into **`text`** (tags included, code points), for a heading that falls *inside* a verse. Added by migration `019` |
| `text_hash` | BYTEA | `md5(text_plain)`, set by the same trigger |
| `embedded_text_hash` | BYTEA | The `text_hash` the stored embeddings were computed from; a row is stale when it differs from `text_hash` |
| `embedding`, `embedding_labse` | VECTOR(384), VECTOR(768) | MiniLM and LaBSE embeddings of `bibleget_embedding_text(book, text)` (see below) |

**`bibleget_plain_text(text)`** is an `IMMUTABLE` SQL function. It removes `<sm>`, `<i>`, `<sup>` (inline: no space), turns the line/block tags (`po`, `pof`, `pol`, `poi`, `poil`, `poif`, `pos`, `po3`, `po3l`, `pr`, `bq`, `bqf`, `bql`, `speaker`) and `<br>` into spaces, collapses whitespace and trims. So `L<sm>ORD</sm>` becomes `LORD`, and a search for `LORD` or a phrase split across two poetic lines matches. Anything else in angle brackets is left alone on purpose. When `019` was written, VGCL's `<Aleph>`, `<Sponsa>` … were still in the text as content. Migration `021` moved them into `title1` and `<speaker>`, and since `030` the markup constraint rejects unknown tags and `<br>` in `text` (see [Allowed markup](#allowed-markup-in-text) below).

**`bibleget_embedding_text(book, text)`** (migration `022`) is what `scripts/compute_embeddings.py` embeds. It is `bibleget_plain_text(text)`, except for a Psalms verse (book 23) whose superscription stands on its own untagged line before the first poetic line, e.g. NABRE Ps 23:1 `A psalm of David.⏎<pof>The L<sm>ORD</sm> is my shepherd;</pof>…`. Everything before that line is left out of the embedding.

Embedding the superscription made short queries miss the verse: "the LORD is my shepherd" ranked Ps 23:1 11th (LaBSE), and 1st without it. The superscription stays in `text`/`text_plain` and in keyword search. When `022` was written the rule applied to NABRE, LUZZI and VGCL; editions without poetic markup can't be split reliably. Since migration `023`, CEI2008's Psalms also have untagged superscription lines (53 rows in 023), so the rule now changes their embedding text too. 023 did not change `text_plain`, so these rows were not marked stale until migration `031` did.

If the rule changes, set `embedded_text_hash = NULL` on the rows whose result changes, as 022 does; `text_hash` only tracks `text_plain`.

Each table also has a `{VERSION}_text_plain_fts` GIN index on `to_tsvector(ts_language, text_plain)`.

#### Mid-verse headings: `title_position`

A client rebuilds the verse as `text[:title_position]` + headings + `text[title_position:]`. This is the same offset convention as `footnote_anchor.position` in [[Design Footnotes]]. The heading starts a new line at that point: in prose the text before the offset ends with a space (`…luce. ` ▶ `Queste…`), in poetry the offset falls between two line tags (`</pol>` ▶ `<pof>`).

The `{VERSION}_title_position_check` constraint rejects an offset that

- is `0` (use `NULL`) or not strictly inside `text`;
- splits a word (alphanumeric characters on both sides, judged on the visible text, so `L<sm>|ORD</sm>` is rejected);
- falls inside a tag (an unclosed `<` before it).

The character *before* the offset is deliberately not required to be a space: it may be `.`, `>` or a space depending on how the edition's text is laid out.

After migrations `020`-`029` it is used by:

| Edition | Mid-verse headings | Migration |
|---------|--------------------|-----------|
| LUZZI | 2 Kgs 25:21, Neh 7:73, John 12:36, Acts 9:19 | `020` |
| VGCL | Ps 118:1 (`Alleluja.` ▶ `Aleph`) | `021` |
| CEI2008 | Gen 2:4; acrostic letters in Ps 10:8, Ps 37:28 | `023` |
| NABRE | 62 verses, e.g. Tob 3:11 | `029` |

A verse has a single `title_position`, so all of its headings go in one place. Where a source has headings both before a verse and inside it, the generators keep the ones before it: NABRE's stanza numeral after a psalm superscription joins the headings before verse 1 (41 psalms), and CEI2008 keeps only the headings of a verse that also has an acrostic letter inside it, or several letters (Ps 111, 112). Per-title positions are tracked in [#177](https://github.com/BibleGet-I-O/endpoint/issues/177).

### Allowed markup in `text`

Migration `030` adds `bibleget_markup_ok(text)` and a `{VERSION}_markup_check` constraint, `CHECK (bibleget_markup_ok(text))`, to every PostgreSQL edition table, so malformed markup is rejected on `INSERT`/`UPDATE`. `text` is checked line by line (lines are separated by `\n`):

| Kind | Tags | Rule |
|------|------|------|
| Line tags | `po` `pof` `pol` `poi` `poil` `poif` `pos` `po3` `po3l` `pr` `bq` `bqf` `bql` | Wrap one line. A line tag may not contain another line tag |
| Inline tags | `sm` `i` `sup` `speaker` | Anywhere within a line, including inside a line tag |

On every line:

- only the tags above, written as `<tag>` and `</tag>`: no attributes, no self-closing tags (`<br/>` is rejected);
- every opening tag is closed on the same line, in the right nesting order, so no pair spans a line break;
- a `<` that does not start a tag name, as in `a < b`, is plain text.

Untagged lines are allowed: a psalm superscription or a prose lead-in before a poem stays an untagged line. Examples from the integration tests (`tests/Integration/Database/MarkupTest.php`):

| Text | Accepted |
|------|:--------:|
| `<pof>The L<sm>ORD</sm> is my shepherd;</pof>⏎<poi>…</poi>` | yes |
| `A psalm of David.⏎<pof>…</pof>` | yes |
| `<pof><speaker>W</speaker> Let him <i>kiss</i> me</pof>` | yes |
| `<po>⏎Thorns and thistles</po>` (line break inside a pair) | no |
| `<po>a</poi>`, `<pof>a`, `a</po>` (mismatched, unclosed, stray) | no |
| `<po><poi>a</poi></po>` (line tag inside a line tag) | no |
| `<b>bold</b>`, `<po class="x">a</po>`, `a<br/>b` | no |

`scripts/markup.py` is the Python mirror, used by the data generators to refuse malformed output before any SQL is written. Clients (WordPress, Google Docs, MediaWiki) and the HTML quote output (`FormattedText::toHtml()`) rely on this markup being well formed.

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

The `sigla` column (primary key) stores the version acronym (e.g., `DRB`, `CEI2008`). This acronym doubles as the table name for that edition's verse data.

> **Note:** The column name `sigla` is an Italian/Latin term meaning "acronym". A refactoring to the English term `acronym` is tracked in the repository issues.

## Index Metadata Table

See [[Index Tables]] for the full specification.
