# BibleGet I/O API Wiki

Technical documentation for the BibleGet I/O API, focusing on the standardized database schema that enables interoperability across Bible editions in multiple languages.

## Contents

### Schema Standards
- [[Database Schema]] -- The canonical table structure shared by all Bible editions
- [[Index Tables]] -- How `{VERSION}_idx` tables describe the shape of each edition
- [[Unique Verse Identification]] -- The `(book, chapter, verse, verse_segment, text_tradition, printed_chapter)` identity key (v3: `bcv`)

### Cross-Edition Alignment
- [[Bible Editions]] -- Inventory of all editions with their language, canon, and structural traits
- [[Esther Greek and Hebrew Variants]] -- Aligning the Septuagint additions across editions
- [[Daniel Deuterocanonical Additions]] -- Prayer of Azariah, Susanna, Bel and the Dragon across editions
- [[Jeremiah Textual Traditions]] -- MT vs LXX divergences, current state, and future alignment strategy
- [[Other Textual Divergences]] -- MT vs LXX in Job, Tobit, Ezekiel, 1 Samuel, Proverbs, Exodus, and more
- [[Lettered Sub-Verses]] -- Handling verse subdivisions (`verse_segment`) across editions
- [[Deuterocanonical Books]] -- Catholic vs Protestant canon differences in the schema
- [[Psalms Numbering]] -- Hebrew numbers by default, the larger of two numbers is Hebrew, and the Hebrew → Vulgate mapping
- [[Versification Differences]] -- Verses across chapter boundaries, printed out of order or split, per edition; snapshots and tests

### Reference
- [[Citation Notation]] -- Colon notation (`Jn 3:16,18`) and comma notation (`Gv 3,16.18`): how the API detects and reads each, and the style guides behind them
- [[Book Numbering]] -- The 1-73 book numbering system and section groupings
- [[Stored Procedures]] -- Reusable routines for index generation and data maintenance
- [[Migrations]] -- How the numbered PostgreSQL migrations are applied, and what 019-047 and 050 changed

### Search Endpoints
- [[Search Endpoints]] -- Overview of `/v3/search`, `/v3/search/keyword`, `/v3/search/semantic`, `/v3/search/similar`
- [[Keyword Search Match Modes]] -- The `match` parameter on `/v3/search/keyword`: `fulltext`, `boolean`, `exact`
- [[Search Response Shape]] -- The shared per-row schema, including `score` and `canonical_order`
