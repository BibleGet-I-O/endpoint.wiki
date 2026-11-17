# Jeremiah: Textual Traditions

The Book of Jeremiah exists in two substantially different ancient forms: the **Hebrew Masoretic Text (MT)** and the **Greek Septuagint (LXX)**. The LXX Jeremiah is approximately one-eighth shorter than the MT and arranges major sections in a different order. This makes Jeremiah one of the most challenging books for cross-edition alignment, though the current database does not yet fully reflect this complexity.

## The Two Traditions

### Hebrew Masoretic Text (MT)

The longer, later edition. All current BibleGet editions follow this tradition:
- 52 chapters (except BLPD, which is truncated at 50)
- "Oracles against the Nations" placed at chapters 46-51
- Includes passages absent from the LXX (see below)

### Greek Septuagint (LXX)

The shorter, older tradition (generally considered to reflect an earlier Hebrew manuscript):
- Approximately 2,700 fewer words than the MT (about 12.5% shorter)
- "Oracles against the Nations" placed in the middle of the book (after 25:13), not at the end
- The oracles themselves appear in a different order
- Omits several passages entirely
- Uses different wording in key passages

No edition currently in the BibleGet database follows the LXX arrangement of Jeremiah.

## Known MT/LXX Divergences

### Passages Present in MT but Absent in LXX

| MT Location | Content | Notes |
|-------------|---------|-------|
| **33:14-26** | Promise of the righteous Branch, covenant with David and Levites | 13 verses entirely absent in LXX |
| **39:4-13** | Detailed account of Jerusalem's capture and Jeremiah's fate | 10 verses absent in LXX |
| **51:44b-49a** | Oracle against Babylon (partial) | Section absent in LXX |

### Passages with Significant Wording Differences

| Location | MT Reading | LXX Reading |
|----------|-----------|-------------|
| **25:9** | "Nebuchadnezzar the king of Babylon, my servant" | "a paternal family from the north" (name omitted) |
| **27-28** | Full text with specific names and details | Significantly shorter, different edition rather than translation |
| **29:16-20** | Oracle against those remaining in Jerusalem | Absent in LXX |

### Structural Reordering: Oracles Against the Nations

The most dramatic difference is the placement and ordering of the foreign nation oracles:

| MT (all current editions) | LXX Equivalent |
|---------------------------|----------------|
| Ch 46: Egypt | After 25:13, then: Elam (= MT 49:34-39) |
| Ch 47: Philistines | Egypt (= MT 46) |
| Ch 48: Moab | Babylon (= MT 50-51) |
| Ch 49: Ammon, Edom, Damascus, Kedar, Elam | Philistines (= MT 47) |
| Ch 50-51: Babylon | Edom (= MT 49:7-22) |
| Ch 52: Historical appendix | Ammon (= MT 49:1-6) |
| | Kedar (= MT 49:28-33) |
| | Damascus (= MT 49:23-27) |
| | Moab (= MT 48) |
| | ... then continues with MT ch 26ff |

In the LXX, the oracles are inserted after 25:13 and numbered as chapters 25:14 through approximately 31:44, with the rest of the book resuming at what would be MT chapter 26. This means virtually every chapter number from 25 onward differs between MT and LXX.

## Current State in the Database

### No Variant Tracking

Currently, **no edition in the BibleGet database uses `text_tradition` or `alt_ref` for Jeremiah** (`verseorigin`, `versedescr` before migration `046`), and `verse_segment` only for BLPD's printed half-verses (5:13b, 5:14c, 15:15a, since migration `039`), not for MT/LXX differences. All editions store Jeremiah as a single unified text following the MT tradition.

This is in contrast to Esther, where Greek/Hebrew variants are explicitly tracked, and Daniel, where BLPD and NVBSE use `alt_ref` to cross-reference Protestant verse numbers.

### Versification Differences Between Editions

Even though all editions follow the MT, minor verse-count differences exist:

| Chapter | CEI2008 / NABRE | VGCL / DRB | LUZZI | Notes |
|---------|----------------|------------|-------|-------|
| 8 | 23 | **22** | **22** | Vulgate tradition splits one verse differently |
| 9 | 25 | **26** | **26** | Compensating difference |
| 15 | 21 | 21 | **20** | LUZZI is unique here |
| 37 | 21 | **20** | 21 | Vulgate tradition has one fewer verse |

These are standard verse-division differences between modern critical texts and the Vulgate tradition, not MT/LXX divergences.

### BLPD Truncation

The BLPD (Libro del Pueblo de Dios) is missing **chapters 51 and 52** entirely, having only 50 chapters and 1,268 verses compared to ~1,363 in other editions. This appears to be a data import issue rather than a deliberate editorial choice, since the printed BLPD includes the complete book. Chapter 51 contains the oracle against Babylon (64 verses) and chapter 52 is the historical appendix (34 verses).

### All MT-Specific Passages Are Present

Every passage that distinguishes the MT from the LXX is present in all current editions:
- Jeremiah 33:14-26 -- present in all editions (13 verses)
- Jeremiah 39:4-13 -- present in all editions (within the full 18-verse chapter)
- Jeremiah 51:44b-49a -- present in all editions

This confirms that all editions follow the MT exclusively.

## Future Alignment Challenges

If an LXX-based Jeremiah edition were added to the BibleGet database, the following challenges would need to be addressed:

### 1. Chapter Renumbering

The LXX places the "Oracles against the Nations" after 25:13, which shifts all subsequent chapter numbers. A mapping table or `alt_ref` cross-reference system would be needed to align LXX chapters with MT chapters.

### 2. Missing Passages

The `text_tradition` column could potentially be used to mark MT-exclusive passages (33:14-26, 39:4-13, 51:44b-49a, etc.), but this would be a different use case than Esther, where `text_tradition` distinguishes two parallel texts. In Jeremiah, the LXX simply omits material -- there is no "Greek version" of 33:14-26 to store.

Possible approaches:
- Mark MT-exclusive verses with `text_tradition = 'HEBREW'` and leave `text_tradition = NULL` for verses common to both traditions
- Store the LXX text as a separate edition entirely, with its own chapter/verse numbering
- Use `alt_ref` to cross-reference between MT and LXX chapter:verse numbers

### 3. The "Plus" and "Minus" Problem

Beyond whole-passage omissions, the LXX has hundreds of smaller differences scattered throughout the text -- individual phrases, sentences, or clauses that are present in one tradition but not the other. These cannot be tracked at the verse level with the current schema. A verse-level `text_tradition` flag would be too coarse; the differences are often sub-verse.

### 4. Recommended Approach

Given the scale of divergence, the most practical approach for future LXX Jeremiah support is likely:

1. **Store LXX Jeremiah as a separate edition** with its own acronym (e.g., `JER_LXX`) and its own chapter/verse numbering
2. **Use `alt_ref`** in the LXX edition to cross-reference the corresponding MT chapter:verse where alignment exists
3. **Document the chapter mapping** so client applications can display parallel MT/LXX texts
4. **Do not attempt** to merge MT and LXX into a single table with `text_tradition`, as the structural differences are too fundamental (unlike Esther, where the two traditions share the same narrative framework)

## Summary Table

| Aspect | Current State | Future Need |
|--------|--------------|-------------|
| Editions using MT | All 7 (+ DRB_new) | Continue as-is |
| Editions using LXX | None | Potential future addition |
| `text_tradition` usage | None for Jeremiah | Not recommended (too coarse) |
| `verse_segment` usage | Only BLPD's printed half-verses (Jer 5, 15) | Not applicable |
| Chapter/verse alignment | Trivial (all MT) | Major challenge if LXX added |
| Oracles reordering | Not an issue (all at ch 46-51) | Would require chapter mapping table |
