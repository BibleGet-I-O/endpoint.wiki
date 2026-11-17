# Unique Verse Identification

The smallest quotable unit in the BibleGet API is a single verse. Every verse must be uniquely identifiable across all editions so that cross-edition comparisons and parallel displays are possible.

## The Composite Key

```
(book, chapter, verse, verse_segment, text_tradition, printed_chapter)
```

This 6-column composite uniquely identifies any verse in any edition. In PostgreSQL it is the unique index `<T>_identity`, `NULLS NOT DISTINCT`, on every edition table (migration `046`, [#184](https://github.com/BibleGet-I-O/endpoint/issues/184); it replaced the `<T>_bcv` index).

The legacy v3 MariaDB tables keep the older 5-column key `bcv`, `(book, chapter, verse, verseequiv, verseorigin)`; `verseequiv` held the letter together with the number (`'1a'`) and `verseorigin` the tradition (see [[Database Schema]]).

### Why 6 columns?

A naive `(book, chapter, verse)` key fails in three scenarios:

1. **Lettered sub-verses** -- Some editions split a single verse number into sub-verses. For example, CEI2008 Esther chapter 1 has verse 1 (the Hebrew base) and verses 1a through 1r (Greek additions). All have `verse = 1` but differ in `verse_segment` (`NULL`, `'a'` … `'r'`).

2. **Greek/Hebrew variants** -- Some books (currently only Esther) exist in both a Hebrew and a Greek textual tradition. The same `(book, chapter, verse)` may appear once as `text_tradition = 'HEBREW'` and once as `text_tradition = 'GREEK'`.

3. **One verse printed in two places** -- NABRE prints the first words of Job 10:1 at the end of chapter 9 and the rest at the start of chapter 10. Both rows are Job 10:1; `printed_chapter` (9 for the first, `NULL` for the second) tells them apart.

Adding `verse_segment` solves (1), `text_tradition` solves (2), `printed_chapter` solves (3). Together, they make the key fully unique.

### Column Roles

| Column | Used for | Type |
|--------|----------|------|
| `verse` | **Ordering** results | INT -- always numeric for correct sort |
| `verse_segment` | **Displaying** the verse label to the user, with `verse` | VARCHAR -- `NULL` for normal verses, `'a'`, `'k'` etc. for sub-verses (the letter only: 1a is `verse = 1, verse_segment = 'a'`) |
| `text_tradition` | **Filtering** by textual tradition | VARCHAR, `'GREEK'` / `'HEBREW'` -- `NULL` for books without variants |
| `printed_chapter` | Where the edition prints the row, when not under `chapter` | INT -- `NULL` in the normal case |

`verse_label`, `alt_ref` and `acrostic` are not part of the identity: they describe how a verse is printed or numbered elsewhere (see [[Database Schema]]).

### Nullable Columns in the Unique Key

`verse_segment`, `text_tradition` and `printed_chapter` are nullable. The index is `NULLS NOT DISTINCT`, so two rows that agree on every column, `NULL`s included, are a duplicate and rejected. This means:
- A verse with `verse_segment = NULL, text_tradition = NULL` is the "standard" verse, and there can be only one per `(book, chapter, verse)` with `printed_chapter` also `NULL`
- A verse with `verse_segment = 'a', text_tradition = 'GREEK'` is a distinct sub-verse

(In the v3 MariaDB `bcv` key, `NULL`s are distinct from each other, so the key does not catch a duplicate standard verse.)

### Client Application Expectations

Client programs should:
- Use `verse` (INT) for ordering results
- Display `verse_label` when present (an edition's own label, e.g. NABRE's `A:1` in Esther), else `verse` followed by `verse_segment` when present (`1a`), else `verse`
- Expect `text_tradition` to be null for most verses, non-null only for books with textual variants (currently only Esther across all editions)

v3 clients read `verseequiv` (the full label, `'1a'`) and `verseorigin` instead.

## Cross-Edition Alignment

When displaying the same passage from multiple editions side by side, the API aligns on `(book, chapter, verse)`. The `verse_segment` and `text_tradition` columns allow:
- Filtering out Greek additions when only the Hebrew base is desired
- Including Greek additions when the full Catholic canon text is requested
- Matching sub-verses across editions that use different lettering conventions

See [[Esther Greek and Hebrew Variants]] for the most complex alignment scenario.
