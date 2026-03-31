# Stored Procedures

Reusable database routines for maintaining the BibleGet schema.

## generate_bible_idx

Generates a `{VERSION}_idx` table from a `{VERSION}` Bible text table.

### Signature

```sql
CALL generate_bible_idx(
    'SOURCE_TABLE',   -- e.g., 'DRB', 'CEI2008'
    'IDX_TABLE',      -- e.g., 'DRB_idx', 'CEI2008_idx'
    'LANGUAGE'         -- e.g., 'ENGLISH', 'ITALIAN', 'LATIN'
);
```

### Behavior

1. **Drops and recreates** the target idx table
2. For each book in the source table:
   - Detects whether the book uses `verseorigin` (Greek/Hebrew variants)
   - Chooses the appropriate counting strategy (see below)
   - Counts base verses per chapter (`verseequiv IS NULL` or empty)
   - Looks up `fullname` and `abbrev` from `biblebooks_fullname` / `biblebooks_abbr`
3. Inserts one row per book into the idx table

### Pattern Detection

The procedure automatically detects how to handle books with `verseorigin`:

| Condition | Pattern | Action |
|-----------|---------|--------|
| No rows with `verseorigin IS NOT NULL` | Standard | Group by chapter |
| Some chapters have only one origin | Supplementary (VGCL/DRB) | Group by chapter, COUNT DISTINCT across origins |
| All origin-chapters have both GREEK and HEBREW | Parallel (CEI2008/NABRE) | Split by verseorigin: HEBREW chapters first, then GREEK |

This detection is based on examining whether any chapter in the book is exclusive to a single origin. If yes (e.g., Esther chapters 11-16 are GREEK-only), the supplementary pattern is used. If all chapters with origins have both, the parallel pattern is used.

### Examples

```sql
-- Generate idx for the English DRB (supplementary Esther pattern → 16 chapters)
CALL generate_bible_idx('DRB', 'DRB_idx', 'ENGLISH');

-- Generate idx for the Italian CEI2008 (parallel Esther pattern → 20 chapters)
CALL generate_bible_idx('CEI2008', 'CEI2008_idx', 'ITALIAN');

-- Generate idx for the Latin NVBSE (currently empty idx)
CALL generate_bible_idx('NVBSE', 'NVBSE_idx', 'LATIN');

-- Generate idx for the Latin Vulgata Clementina
CALL generate_bible_idx('VGCL', 'VGCL_idx', 'LATIN');
```

### Source

The procedure is defined in `scripts/drb_fix_and_idx.sql` in the endpoint repository.
