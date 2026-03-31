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

## BLPD: Jeremiah Truncated at Chapter 50

The BLPD table has only 50 chapters for Jeremiah (1,268 verses) instead of the expected 52. Chapters 51 (Oracle against Babylon, 64 verses) and 52 (Historical appendix, 34 verses) are missing entirely. The printed BLPD includes the complete text, so this is a data import issue. See [[Jeremiah Textual Traditions]].

## NVBSE: Jeremiah Verse Gaps

NVBSE Jeremiah has two chapters with skipped verse numbers:
- Chapter 25: 37 verses stored but `MAX(verse) = 38` (one verse number skipped)
- Chapter 51: 63 verses stored but `MAX(verse) = 64` (one verse number skipped)

These gaps need investigation to determine whether they are data import errors or intentional omissions in the Nova Vulgata critical text.

## BLPD: Job Truncated at 41 Chapters

The BLPD table has only 41 chapters and 1,056 verses for Job (book 22), compared to 42 chapters and ~1,070 verses in all other editions. This appears to be a data import issue. See [[Other Textual Divergences]].
