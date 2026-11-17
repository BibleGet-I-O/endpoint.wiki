# Versification Differences

Editions don't all divide the text the same way. The same words can be the last verse of one chapter in one edition and the first verse of the next chapter in another; some editions print verses out of numeric order or split a verse in two and print the parts in different places; Esther, Daniel and the Psalms follow different text traditions. This page lists the cases we know about, how they look in our data, and how they are tested.

Psalms ([[Psalms Numbering]]), Esther ([[Esther Greek and Hebrew Variants]]), Daniel ([[Daniel Deuterocanonical Additions]]), Jeremiah ([[Jeremiah Textual Traditions]]) and Job, Tobit and Sirach ([[Other Textual Divergences]]) have their own pages.

## How it's tested

- **Snapshots.** `tests/fixtures/versification/<EDITION>.txt` lists every edition's verse labels in reading order (`sort_order`, `"verseID"` before migration `046`), one line per chapter as printed, with no verse text:

  ```
  1 31: 1-54
  29 10: 1-17,18a,19,18b,20-34
  19 1 GREEK: 1a,1b,…,1r,1-22
  ```

  The line is `book chapter [text_tradition]: labels`, grouped by the chapter a row is printed under (`printed_chapter` when set); a label is the row's `verse_label` when the edition prints one (NABRE's `12:1` after Wis 11:26, Esther's `A:1`; `·` for a part printed without a number), else the verse number with its letter (`verse_segment`: `18a`), else the verse number. `alt_ref` is ignored. They are written by `scripts/versification_snapshot.py` from the database. **After applying a migration that touches verse rows, run `python3 scripts/versification_snapshot.py --check`** (with the `DB_*` variables): it prints a diff and exits 1 if any edition's structure changed. If the change is intended, run it without `--check` and commit the new snapshots; the diff shows exactly which verses moved.
- **Cases.** `tests/fixtures/versification/cases.json` holds the cases below: for each, the expected labels of the chapters involved in every edition that has them. `tests/Unit/Data/VersificationCasesTest.php` checks them against the snapshots, so it runs in CI without a database. A case whose data is known to be wrong has a `known_issue`, `{"issue": "#185", "wrong": ["NABRE 28 41"]}`, listing exactly the edition/chapter entries that are wrong; the case is then reported as incomplete. Any other mismatch in that case still fails, and so does a listed entry once the data is fixed, until it is removed from `wrong`. Without `--version`, `--check` also fails on a committed snapshot whose edition is no longer in the database.

Keys use the [[Book Numbering]] (book 1-73). To add a case, add an entry to `cases.json` with the labels as they appear in the printed edition, check it against the source, and add a row here.

## Hebrew vs Vulgate/English numbering

Most chapter-boundary differences come from two numbering traditions. NABRE, CEI2008, NVBSE and BLPD follow the Hebrew text's chapters and verses; VGCL and DRB follow the Vulgate. LUZZI (Protestant, Italian) usually agrees with the Vulgate/English numbering, but not always (e.g. 2 Chr 13, Is 8, Ez 20-21, Hos 11-12), so each case lists every edition.

A client that maps a reference between editions has to know which side of the boundary each edition puts the verse: Gen 31:55 in VGCL is Gen 32:1 in NABRE. The API does not map references yet; it returns what the edition stores under the reference asked for.

## Verses printed under a label in another chapter

NABRE prints Wis 12:1 at the end of chapter 11 and the first words of Job 10:1 at the end of chapter 9, under those labels (and John 7:53 under chapter 8). Since migration `045` the rows are stored at their own identity (12:1, 10:1, 7:53), with `printed_chapter` (11, 9, 8) and `verse_label` (`12:1`, `10:1`, `7:53`) recording where and how NABRE prints them; the rest of Job 10:1, printed unnumbered at the start of chapter 10, is a second 10:1 row with `verse_label = ''`. (Before `045` the rows were stored where printed, with the label in `verseequiv`: `12:1`, `10:1a`.) A reference selects them by their verse number, on every endpoint (quote, keyword, semantic, hybrid, similar), and the results report the verse's own chapter and verse, with `printed_chapter` and `verse_label`:

| Query (NABRE) | Rows, in printed order |
|---|---|
| `Wis12:1` | the `12:1` row (reported as 12:1) |
| `Wis12:1-5`, `Wis12` | `12:1`, then 2-5 / 2-27 |
| `Wis11`, `Wis11:26` | up to 26, without `12:1` |
| `Job9:35` | 9:35 only |
| `Job10:1` | the part labelled `10:1` (printed at the end of chapter 9), then the rest of 10:1 |
| `Job9:35-10:2` | 9:35, `10:1` (first part), 10:1 (rest), 10:2 |

`NABRE_idx` counts these verses in their own chapter (migration `035`). Reproducing the printed page, with `12:1` at the end of Wisdom 11, is the job of a print mode ([[Design Verse Rendering Modes]]). The fixture edition `TEST3` and the live suite (`tests/Live`, run after each staging deploy) test it.

## Cases

### Verses on the other side of a chapter boundary

| Case | What happens | Verse labels per edition |
|---|---|---|
| `gen-31-32` | Gen 31:55 in the Vulgate/English numbering (VGCL, DRB, LUZZI) is 32:1 in the Hebrew numbering (NABRE, CEI2008, NVBSE, BLPD). | NABRE, CEI2008, NVBSE, BLPD: Gen 31 = 1-54; Gen 32 = 1-33<br>VGCL, DRB, LUZZI: Gen 31 = 1-55; Gen 32 = 1-32 |
| `ex-7-8` | Ex 7:26-29 (Hebrew) are 8:1-4 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Ex 7 = 1-29; Ex 8 = 1-28<br>VGCL, DRB, LUZZI: Ex 7 = 1-25; Ex 8 = 1-32 |
| `lv-5-6` | Lv 5:20-26 (Hebrew) are 6:1-7 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Lv 5 = 1-26; Lv 6 = 1-23<br>VGCL, DRB, LUZZI: Lv 5 = 1-19; Lv 6 = 1-30 |
| `nm-16-17` | Nm 17:1-15 (Hebrew) are 16:36-50 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Nm 16 = 1-35; Nm 17 = 1-28<br>VGCL, DRB, LUZZI: Nm 16 = 1-50; Nm 17 = 1-13 |
| `dt-12-13` | Dt 13:1 (Hebrew) is 12:32 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Dt 12 = 1-31; Dt 13 = 1-19<br>VGCL, DRB, LUZZI: Dt 12 = 1-32; Dt 13 = 1-18 |
| `dt-22-23` | Dt 23:1 (Hebrew) is 22:30 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Dt 22 = 1-29; Dt 23 = 1-26<br>VGCL, DRB, LUZZI: Dt 22 = 1-30; Dt 23 = 1-25 |
| `dt-28-29` | Dt 28:69 (Hebrew) is 29:1 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Dt 28 = 1-69; Dt 29 = 1-28<br>VGCL, DRB, LUZZI: Dt 28 = 1-68; Dt 29 = 1-29 |
| `1sm-20-21` | 1 Sm 21:1 (Hebrew) is 20:43 in the Vulgate (VGCL, DRB) and LUZZI. | NABRE, CEI2008, NVBSE, BLPD: 1Sm 20 = 1-42; 1Sm 21 = 1-16<br>VGCL, DRB, LUZZI: 1Sm 20 = 1-43; 1Sm 21 = 1-15 |
| `2sm-18-19` | 2 Sm 19:1 (Hebrew) is 18:33 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: 2Sm 18 = 1-32; 2Sm 19 = 1-44<br>VGCL, DRB, LUZZI: 2Sm 18 = 1-33; 2Sm 19 = 1-43 |
| `1kgs-4-5` | 1 Kgs 5:1-14 (Hebrew) are 4:21-34 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: 1Kgs 4 = 1-20; 1Kgs 5 = 1-32<br>VGCL, DRB, LUZZI: 1Kgs 4 = 1-34; 1Kgs 5 = 1-18 |
| `2kgs-11-12` | 2 Kgs 12:1 (Hebrew) is 11:21 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: 2Kgs 11 = 1-20; 2Kgs 12 = 1-22<br>VGCL, DRB, LUZZI: 2Kgs 11 = 1-21; 2Kgs 12 = 1-21 |
| `1chr-5-6` | 1 Chr 5:27-41 (Hebrew) are 6:1-15 (Vulgate/English). | NABRE: 1Chr 5 = 1-41; 1Chr 6 = 1-45,49-50,46-48,51-66<br>CEI2008, NVBSE, BLPD: 1Chr 5 = 1-41; 1Chr 6 = 1-66<br>VGCL, DRB, LUZZI: 1Chr 5 = 1-26; 1Chr 6 = 1-81 |
| `2chr-1-2` | 2 Chr 1:18 (Hebrew) is 2:1 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: 2Chr 1 = 1-18; 2Chr 2 = 1-17<br>VGCL, DRB, LUZZI: 2Chr 1 = 1-17; 2Chr 2 = 1-18 |
| `2chr-13-14` | 2 Chr 13:23 (Hebrew, also LUZZI) is 14:1 in the Vulgate (VGCL, DRB). | NABRE, CEI2008, NVBSE, BLPD, LUZZI: 2Chr 13 = 1-23; 2Chr 14 = 1-14<br>VGCL, DRB: 2Chr 13 = 1-22; 2Chr 14 = 1-15 |
| `neh-3-4` | Neh 3:33-38 (Hebrew) are 4:1-6 (Vulgate/English). | NABRE, CEI2008, NVBSE: Neh 3 = 1-38; Neh 4 = 1-17<br>BLPD: Neh 3 = 1-25,26b,27,27a,28-38 (vatican.va's division since `039`); Neh 4 = 1-17<br>VGCL, DRB: Neh 3 = 1-31; Neh 4 = 1-23<br>LUZZI: Neh 3 = 1-32; Neh 4 = 1-23 |
| `neh-9-10` | Neh 10:1 (Hebrew) is 9:38 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Neh 9 = 1-37; Neh 10 = 1-40<br>VGCL, DRB, LUZZI: Neh 9 = 1-38; Neh 10 = 1-39 |
| `eccl-4-5` | Eccl 4:17 (Hebrew, also the Vulgate) is 5:1 in LUZZI (English numbering). | NABRE, CEI2008, NVBSE, BLPD, VGCL, DRB: Eccl 4 = 1-17; Eccl 5 = 1-19<br>LUZZI: Eccl 4 = 1-16; Eccl 5 = 1-20 |
| `is-8-9` | Is 8:23 (Hebrew, also LUZZI) is 9:1 in the Vulgate (VGCL, DRB). | NABRE, CEI2008, NVBSE, BLPD, LUZZI: Is 8 = 1-23; Is 9 = 1-20<br>VGCL, DRB: Is 8 = 1-22; Is 9 = 1-21 |
| `jer-8-9` | Jer 8:23 (Hebrew) is 9:1 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Jer 8 = 1-23; Jer 9 = 1-25<br>VGCL, DRB, LUZZI: Jer 8 = 1-22; Jer 9 = 1-26 |
| `ez-20-21` | Ez 21:1-5 (Hebrew, also LUZZI) are 20:45-49 in the Vulgate (VGCL, DRB). | NABRE, CEI2008, NVBSE, BLPD, LUZZI: Ez 20 = 1-44; Ez 21 = 1-37<br>VGCL, DRB: Ez 20 = 1-49; Ez 21 = 1-32 |
| `dn-5-6` | Dn 6:1 (Hebrew/Aramaic) is 5:31 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Dn 5 = 1-30; Dn 6 = 1-29<br>VGCL, DRB, LUZZI: Dn 5 = 1-31; Dn 6 = 1-28 |
| `hos-1-2` | Hos 2:1-2 (Hebrew) are 1:10-11 (Vulgate/English). | NABRE, CEI2008, BLPD: Hos 1 = 1-9; Hos 2 = 1-25<br>NVBSE: Hos 1 = 1-9; Hos 2 = 1-26<br>VGCL, DRB: Hos 1 = 1-11; Hos 2 = 1-24<br>LUZZI: Hos 1 = 1-11; Hos 2 = 1-23 |
| `hos-11-12` | Hos 12:1 (Hebrew, also LUZZI) is 11:12 in the Vulgate (VGCL, DRB). | NABRE, CEI2008, NVBSE, BLPD, LUZZI: Hos 11 = 1-11; Hos 12 = 1-15<br>VGCL, DRB: Hos 11 = 1-12; Hos 12 = 1-14 |
| `hos-13-14` | Hos 14:1 (Hebrew, also the Vulgate) is 13:16 in LUZZI (English numbering). | NABRE, CEI2008, NVBSE, BLPD, VGCL, DRB: Hos 13 = 1-15; Hos 14 = 1-10<br>LUZZI: Hos 13 = 1-16; Hos 14 = 1-9 |
| `na-1-2` | Na 2:1 (Hebrew) is 1:15 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Na 1 = 1-14; Na 2 = 1-14<br>VGCL, DRB, LUZZI: Na 1 = 1-15; Na 2 = 1-13 |
| `zec-1-2` | Zec 2:1-4 (Hebrew) are 1:18-21 (Vulgate/English). | NABRE, CEI2008, NVBSE, BLPD: Zec 1 = 1-17; Zec 2 = 1-17<br>VGCL, DRB, LUZZI: Zec 1 = 1-21; Zec 2 = 1-13 |
| `3jn-14-15` | 3 Jn 14 (Vulgate) is split into 14 and 15 in most modern editions. | NABRE, CEI2008, NVBSE, BLPD, LUZZI: 3Jn 1 = 1-15<br>VGCL, DRB: 3Jn 1 = 1-14 |
| `acts-19-40-41` | The end of Acts 19:40 is numbered 19:41 in LUZZI (as in the KJV). | NABRE, CEI2008, NVBSE, BLPD, VGCL, DRB: Acts 19 = 1-40<br>LUZZI: Acts 19 = 1-41 |
| `nabre-wis-12-1` | NABRE prints Wis 12:1 at the end of chapter 11, after 11:26, and starts chapter 12 at verse 2. Since migration `045` the row is stored as 12:1 with `printed_chapter = 11` and `verse_label = '12:1'` (before, as printed: chapter 11, verse 26, `verseequiv = '12:1'`); snapshots show the printed layout. Deliberate, see [[NABRE Verse Anomaly Audit]]. | NABRE: Wis 11 = 1-26,12:1; Wis 12 = 2-27<br>CEI2008: Wis 11 = 1-26; Wis 12 = 1-27 |
| `nabre-job-10-1a` | NABRE prints the first words of Job 10:1 ("I loathe my life.") at the end of chapter 9, labelled 10:1; chapter 10 opens with the rest of verse 1, unnumbered. Since migration `045` both rows are 10:1: the first with `printed_chapter = 9` and `verse_label = '10:1'`, the second with `verse_label = ''` (`·` in the snapshot); before, chapter 9, verse 35, `verseequiv = '10:1a'`. Deliberate. | NABRE: Job 9 = 1-35,10:1; Job 10 = ·,2-22<br>CEI2008: Job 9 = 1-35; Job 10 = 1-22 |

### A different number of chapters

| Case | What happens | Verse labels per edition |
|---|---|---|
| `jl-chapters` | Joel has 4 chapters in the Hebrew numbering and 3 in the Vulgate/English: Jl 3:1-5 (Hebrew) are 2:28-32, and Jl 4 is chapter 3. | NABRE, CEI2008, NVBSE, BLPD: Jl 2 = 1-27; Jl 3 = 1-5; Jl 4 = 1-21<br>VGCL, DRB, LUZZI: Jl 2 = 1-32; Jl 3 = 1-21; Jl 4 = (none) |
| `mal-chapters` | Malachi has 3 chapters in the Hebrew numbering and 4 in the Vulgate/English: Mal 3:19-24 (Hebrew) are 4:1-6. | NABRE, CEI2008, NVBSE, BLPD: Mal 3 = 1-24; Mal 4 = (none)<br>VGCL, LUZZI: Mal 3 = 1-18; Mal 4 = 1-6<br>DRB: Mal 3 = 1-11,13-18; Mal 4 = 1-6 |

### Two text traditions

| Case | What happens | Verse labels per edition |
|---|---|---|
| `dn-3-additions` | Catholic editions number the Greek additions inside Dn 3 (3:24-90, so 3:1-100 with 3:91-100 = Hebrew 3:24-33); LUZZI has only the Hebrew/Aramaic text, where 3:31-33 are 4:1-3. | NABRE, CEI2008, NVBSE, BLPD, VGCL, DRB: Dn 3 = 1-100; Dn 4 = 1-34<br>LUZZI: Dn 3 = 1-30; Dn 4 = 1-37 |
| `est-greek-hebrew` | Editions with both texts of Esther store a HEBREW and a GREEK run per chapter; the Greek additions are lettered (1a-1r before 1:1; NABRE prints them as A:1-A:17, recorded in `verse_label` since migration `046`). | NABRE: Est 1 hebrew = 1-22; Est 1 greek = A:1,A:2,…,A:17,1-22<br>CEI2008, BLPD: Est 1 hebrew = 1-22; Est 1 greek = 1a,1b,1c,1d,1e,1f,1g,1h,1i,1k,1l,1m,1n,1o,1p,1q,1r,1-22<br>NVBSE: Est 1 hebrew = 1-22; Est 1 greek = 1a,1b,1c,1d,1e,1f,1g,1h,1i,1k,1-22 |
| `cei-est-8-2-9-30` | CEI 2008 prints Est 8:2 in both the Greek and the Hebrew text, and Hebrew 9:30 (the Greek has no 9:30); restored by migration `038` (until then our rows lacked them and 8:1 GREEK held 8:2's text). | CEI2008: Est 8 hebrew = 1-17; Est 8 greek = 1-12,12a,12b,12c,12d,12e,12f,12g,12h,12i,12k,12l,12m,12n,12o,12p,12q,12r,12s,12t,12u,12v,13-17; Est 9 hebrew = 1-32; Est 9 greek = 1-29,31-32 |

### Verses printed in parts, in a different order

| Case | What happens | Verse labels per edition |
|---|---|---|
| `cei-is-10-18` | CEI 2008 prints Is 10:18 in two parts around 10:19 (17, 18a, 19, 18b), following its reconstruction of the text. | CEI2008: Is 10 = 1-17,18a,19,18b,20-34<br>NABRE: Is 10 = 1-34 |
| `cei-jb-31-40` | CEI 2008 prints Job 31:38-40a before 31:35-37, then 40b. | CEI2008: Jb 31 = 1-34,38-39,40a,35-37,40b<br>NABRE: Jb 31 = 1-40 |
| `cei-sir-28-24-25` | CEI 2008 interleaves the halves of Sir 28:24-25 (24a, 25b, 24b, 25a). | CEI2008: Sir 28 = 1-23,24a,25b,24b,25a,26<br>NABRE: Sir 28 = 1-26 |
| `cei-sir-43-17` | CEI 2008 prints Sir 43:16 between the halves of 43:17 (17a, 16, 17b). | CEI2008: Sir 43 = 1-15,17a,16,17b,18-33<br>NABRE: Sir 43 = 1-33 |
| `nabre-sir-41` | NABRE prints Sir 41:14b, 15, 14a, then 16a, 16b, and 41:21 between 20a/21c and 20b. (Stored 14a, 14b, 15 until migration `037`.) | NABRE: Sir 41 = 1-13,14b,15,14a,16a,16b,17-19,21,20a,21c,20b,22<br>CEI2008: Sir 41 = 1-22 |
| `nabre-sir-47` | NABRE prints Sir 47:9b and 47:10b after 47:10. | NABRE: Sir 47 = 1-10,9b,10b,11-25<br>CEI2008: Sir 47 = 1-25 |
| `nabre-sir-33-20` | NABRE prints Sir 33:20a, 21, 20b (verse 21 between the two halves of 20). (Stored 20a, 20b, 21 until migration `037`.) | NABRE: Sir 33 = 1-19,20a,21,20b,22-33 |

### Verses printed out of numeric order

| Case | What happens | Verse labels per edition |
|---|---|---|
| `nabre-1chr-6` | NABRE prints 1 Chr 6:49-50 before 6:46-48. | NABRE: 1Chr 6 = 1-45,49-50,46-48,51-66<br>CEI2008: 1Chr 6 = 1-66 |
| `nabre-sir-31` | NABRE prints Sir 31:15 before 31:14. | NABRE: Sir 31 = 1-13,15,14,16-31<br>CEI2008: Sir 31 = 1-31 |
| `am-5-7` | NABRE prints Am 5:7 after 5:8-9 (its outline: III. 3:1-5:9, IV. Three Woes 5:7-6:14). | NABRE: Am 5 = 1-6,8-9,7,10-27<br>CEI2008: Am 5 = 1-27 |
## Not yet reviewed

Comparing the snapshots also flags chapters with repeated labels, missing verse numbers, verses out of numeric order, a verse 0, and BLPD's missing chapters (Job 42, Is 65-66, Jer 51-52). Some of these are how the edition prints the text (NVBSE and BLPD leave out verses that the critical text omits, such as Mt 17:21 or Acts 8:37), others are import damage. The full list, and the defects already verified against the sources, are in [#185](https://github.com/BibleGet-I-O/endpoint/issues/185). Each one should end up either fixed or as a case on this page.
