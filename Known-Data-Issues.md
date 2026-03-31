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

## General: verseequiv Convention Inconsistency

Different editions use different conventions for the `verseequiv` column when no sub-verse applies:
- CEI2008: empty string `''`
- NABRE, VGCL, DRB: `NULL`

This affects queries that filter on `verseequiv`. The standard going forward should be `NULL` for absent sub-verses. Queries should use `(verseequiv IS NULL OR verseequiv = '')` for compatibility with both conventions.
