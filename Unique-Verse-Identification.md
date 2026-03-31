# Unique Verse Identification

The smallest quotable unit in the BibleGet API is a single verse. Every verse must be uniquely identifiable across all editions so that cross-edition comparisons and parallel displays are possible.

## The Composite Key

```
(book, chapter, verse, verseequiv, verseorigin)
```

This 5-column composite uniquely identifies any verse in any edition.

### Why 5 columns?

A naive `(book, chapter, verse)` key fails in two scenarios:

1. **Lettered sub-verses** -- Some editions split a single verse number into sub-verses. For example, CEI2008 Esther chapter 1 has verse 1 (the Hebrew base) and verses 1a through 1r (Greek additions). All have `verse = 1` but differ in `verseequiv`.

2. **Greek/Hebrew variants** -- Some books (currently only Esther) exist in both a Hebrew and a Greek textual tradition. The same `(book, chapter, verse)` may appear once as `verseorigin = 'HEBREW'` and once as `verseorigin = 'GREEK'`.

Adding `verseequiv` solves (1). Adding `verseorigin` solves (2). Together, they make the key fully unique.

### Column Roles

| Column | Used for | Type |
|--------|----------|------|
| `verse` | **Ordering** results | INT -- always numeric for correct sort |
| `verseequiv` | **Displaying** the verse label to the user | VARCHAR -- `NULL` for normal verses, `'1a'`, `'3k'` etc. for sub-verses |
| `verseorigin` | **Filtering** by textual tradition | ENUM -- `NULL` for books without variants |

### Nullable Columns in Unique Keys

Both `verseequiv` and `verseorigin` are nullable. In MySQL/MariaDB, `NULL` values in a unique index are treated as distinct from each other (i.e., multiple rows with `NULL` in these columns are allowed as long as the non-null columns differ). This means:
- A verse with `verseequiv = NULL, verseorigin = NULL` is the "standard" verse
- A verse with `verseequiv = '1a', verseorigin = 'GREEK'` is a distinct sub-verse

### Client Application Expectations

Client programs should:
- Use `verse` (INT) for ordering results
- Display `verseequiv` (STRING) when present, falling back to `verse` when `verseequiv` is null
- Expect `verseorigin` to be null for most verses, non-null only for books with textual variants (currently only Esther across all editions)

## Cross-Edition Alignment

When displaying the same passage from multiple editions side by side, the API aligns on `(book, chapter, verse)`. The `verseequiv` and `verseorigin` columns allow:
- Filtering out Greek additions when only the Hebrew base is desired
- Including Greek additions when the full Catholic canon text is requested
- Matching sub-verses across editions that use different lettering conventions

See [[Esther Greek and Hebrew Variants]] for the most complex alignment scenario.
