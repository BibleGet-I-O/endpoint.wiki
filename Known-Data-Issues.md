# Known Data Issues

Documented data gaps and structural inconsistencies across Bible editions. This page tracks issues that need attention when importing, validating, or maintaining edition data.

## NVBSE: Empty Index Table

The `NVBSE_idx` table contains 0 rows. It needs to be regenerated:
```sql
CALL generate_bible_idx('NVBSE', 'NVBSE_idx', 'LATIN');
```

## BLPD: Missing Greek Esther Additions

The BLPD (Libro del Pueblo de Dios) currently stores only the Hebrew text of Esther (10 chapters, no `verseorigin` tags). The original publication includes Greek additions as supplemental sections that have not yet been imported into the database.

## LUZZI: Non-Standard idx Schema

The `LUZZI_idx` table has an extra `book_consecutive` auto-increment column not present in other idx tables. This should be normalized to match the standard schema if the idx is regenerated.

## NABRE: `verse` Column Is VARCHAR

The NABRE table uses `VARCHAR(5)` for the `verse` column instead of `INT`. This causes `MAX(verse)` to return string-maximum values (e.g., `'9'` instead of `49` for a 49-verse chapter). Queries that rely on numeric comparison or MAX must cast explicitly. This should be migrated to `INT` to match all other editions.

## NABRE: Missing Verses in Daniel Chapters 13-14

NABRE Daniel chapters 13 (Susanna) and 14 (Bel and the Dragon) appear to have gaps: chapter 13 jumps from verse 1 to verse 10, and chapter 14 shows the same pattern. This may be a data import issue or an unusual numbering convention that needs investigation.

## NVBSE: Protestant Verse Numbers Embedded in Text

In NVBSE Daniel chapter 3, verses 91-100 have Protestant verse numbers embedded directly in the text content (e.g., verse 91 text starts with `"24 Tunc Nabuchodonosor..."`). These cross-reference numbers should be extracted into the `verseequiv` column to match the BLPD approach. See [[Daniel Deuterocanonical Additions]].

## General: verseequiv Convention Inconsistency

Different editions use different conventions for the `verseequiv` column when no sub-verse applies:
- CEI2008: empty string `''`
- NABRE, VGCL, DRB: `NULL`

This affects queries that filter on `verseequiv`. The standard going forward should be `NULL` for absent sub-verses. Queries should use `(verseequiv IS NULL OR verseequiv = '')` for compatibility with both conventions.
