# Psalms Numbering

There are two Psalm numbering systems in use across Bible editions. Both systems contain 150 Psalms, but the numbers assigned to individual Psalms differ between Psalm 9 and Psalm 147.

## The Two Systems

| System | Used by | Tradition |
|--------|---------|-----------|
| **Hebrew / Masoretic** | CEI2008, NABRE, BLPD, LUZZI | Modern translations based on Hebrew text |
| **Vulgate / Septuagint** | VGCL, DRB, NVBSE | Latin Vulgate tradition, based on Greek Septuagint |

## Mapping Table

| Hebrew (Masoretic) | Vulgate (Septuagint) | Notes |
|--------------------|-----------------------|-------|
| Ps 1-8 | Ps 1-8 | Identical |
| Ps 9-10 | Ps 9 | Hebrew splits into two what Vulgate keeps as one |
| Ps 11-113 | Ps 10-112 | Vulgate is offset by -1 |
| Ps 114-115 | Ps 113 | Hebrew splits into two what Vulgate keeps as one |
| Ps 116 | Ps 114-115 | Vulgate splits into two what Hebrew keeps as one |
| Ps 117-146 | Ps 116-145 | Vulgate is offset by -1 |
| Ps 147 | Ps 146-147 | Vulgate splits into two what Hebrew keeps as one |
| Ps 148-150 | Ps 148-150 | Identical |

## Schema Impact

### Storage

Each edition stores Psalms using its own numbering system. The `chapter` column in the `{VERSION}` table uses whichever system the edition follows:

- CEI2008 Psalm 23 → `chapter = 23` (Hebrew numbering)
- VGCL Psalm 22 → `chapter = 22` (Vulgate numbering, same Psalm)

### Cross-Edition Alignment

The `PsalmChapterSwapper` in the BibleGet codebase handles the mapping at query time. When a user requests "Psalm 23" from a Vulgate-numbered edition, the system maps it to chapter 22 in that edition's table.

This mapping is applied to:
- VGCL (Vulgata Clementina)
- DRB (Douay-Rheims)

### Verse Count Differences

Because the two systems sometimes merge or split Psalms, the verse counts for a given Psalm number may differ between systems. For example:
- Hebrew Psalm 9 has 21 verses
- Vulgate Psalm 9 has 39 verses (because it includes what Hebrew numbers as Psalm 10)

The idx tables accurately reflect each edition's own verse counts, so `verses_count` for book 23 will differ between Hebrew-numbered and Vulgate-numbered editions.

## Impact on Client Applications

Clients should:
1. Be aware that "Psalm 23" means different things in different editions
2. Use the API's built-in mapping (which transparently handles the conversion)
3. Display the Psalm number as stored in the edition, not the user's requested number, when the edition uses a different numbering system
4. Note that Psalm superscriptions (e.g., "A Psalm of David") are stored as verse text, typically in verse 1 or 2, not in the `title` columns
