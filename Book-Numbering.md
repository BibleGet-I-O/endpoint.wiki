# Book Numbering

The BibleGet API assigns a fixed number (1-73) to each book of the Catholic biblical canon. This numbering is stable across all editions -- a given book number always refers to the same book, regardless of language or tradition.

## Complete Book List

### Old Testament (books 1-46)

| # | Book | Section | # | Book | Section |
|---|------|---------|---|------|---------|
| 1 | Genesis | 1 - Pentateuch | 24 | Proverbs | 3 - Wisdom |
| 2 | Exodus | 1 - Pentateuch | 25 | Ecclesiastes | 3 - Wisdom |
| 3 | Leviticus | 1 - Pentateuch | 26 | Song of Songs | 3 - Wisdom |
| 4 | Numbers | 1 - Pentateuch | 27 | Wisdom* | 3 - Wisdom |
| 5 | Deuteronomy | 1 - Pentateuch | 28 | Sirach* | 3 - Wisdom |
| 6 | Joshua | 2 - Historical | 29 | Isaiah | 4 - Prophetic |
| 7 | Judges | 2 - Historical | 30 | Jeremiah | 4 - Prophetic |
| 8 | Ruth | 2 - Historical | 31 | Lamentations | 4 - Prophetic |
| 9 | 1 Samuel | 2 - Historical | 32 | Baruch* | 4 - Prophetic |
| 10 | 2 Samuel | 2 - Historical | 33 | Ezekiel | 4 - Prophetic |
| 11 | 1 Kings | 2 - Historical | 34 | Daniel | 4 - Prophetic |
| 12 | 2 Kings | 2 - Historical | 35 | Hosea | 4 - Prophetic |
| 13 | 1 Chronicles | 2 - Historical | 36 | Joel | 4 - Prophetic |
| 14 | 2 Chronicles | 2 - Historical | 37 | Amos | 4 - Prophetic |
| 15 | Ezra | 2 - Historical | 38 | Obadiah | 4 - Prophetic |
| 16 | Nehemiah | 2 - Historical | 39 | Jonah | 4 - Prophetic |
| 17 | Tobit* | 2 - Historical | 40 | Micah | 4 - Prophetic |
| 18 | Judith* | 2 - Historical | 41 | Nahum | 4 - Prophetic |
| 19 | Esther | 2 - Historical | 42 | Habakkuk | 4 - Prophetic |
| 20 | 1 Maccabees* | 2 - Historical | 43 | Zephaniah | 4 - Prophetic |
| 21 | 2 Maccabees* | 2 - Historical | 44 | Haggai | 4 - Prophetic |
| 22 | Job | 3 - Wisdom | 45 | Zechariah | 4 - Prophetic |
| 23 | Psalms | 3 - Wisdom | 46 | Malachi | 4 - Prophetic |

\* Deuterocanonical -- absent in Protestant editions. See [[Deuterocanonical Books]].

### New Testament (books 47-73)

| # | Book | Section | # | Book | Section |
|---|------|---------|---|------|---------|
| 47 | Matthew | 5 - Gospels | 61 | 1 Timothy | 7 - Pauline Epistles |
| 48 | Mark | 5 - Gospels | 62 | 2 Timothy | 7 - Pauline Epistles |
| 49 | Luke | 5 - Gospels | 63 | Titus | 7 - Pauline Epistles |
| 50 | John | 5 - Gospels | 64 | Philemon | 7 - Pauline Epistles |
| 51 | Acts | 6 - Acts | 65 | Hebrews | 8 - Catholic Epistles |
| 52 | Romans | 7 - Pauline Epistles | 66 | James | 8 - Catholic Epistles |
| 53 | 1 Corinthians | 7 - Pauline Epistles | 67 | 1 Peter | 8 - Catholic Epistles |
| 54 | 2 Corinthians | 7 - Pauline Epistles | 68 | 2 Peter | 8 - Catholic Epistles |
| 55 | Galatians | 7 - Pauline Epistles | 69 | 1 John | 8 - Catholic Epistles |
| 56 | Ephesians | 7 - Pauline Epistles | 70 | 2 John | 8 - Catholic Epistles |
| 57 | Philippians | 7 - Pauline Epistles | 71 | 3 John | 8 - Catholic Epistles |
| 58 | Colossians | 7 - Pauline Epistles | 72 | Jude | 8 - Catholic Epistles |
| 59 | 1 Thessalonians | 7 - Pauline Epistles | 73 | Revelation | 9 - Apocalypse |
| 60 | 2 Thessalonians | 7 - Pauline Epistles | | | |

## Sections

The `section` column groups books into categories within each testament:

| Testament | Section | Name | Books |
|-----------|---------|------|-------|
| 1 (OT) | 1 | Pentateuch | 1-5 |
| 1 (OT) | 2 | Historical | 6-21 |
| 1 (OT) | 3 | Wisdom / Poetical | 22-28 |
| 1 (OT) | 4 | Prophetic | 29-46 |
| 2 (NT) | 5 | Gospels | 47-50 |
| 2 (NT) | 6 | Acts | 51 |
| 2 (NT) | 7 | Pauline Epistles | 52-64 |
| 2 (NT) | 8 | Catholic Epistles | 65-72 |
| 2 (NT) | 9 | Apocalypse | 73 |

## Book Name Lookup Tables

Two global tables provide book names and abbreviations in 25+ languages:

- **`biblebooks_fullname`** -- full book names per language (e.g., `ENGLISH = 'Genesis'`, `ITALIAN = 'Genesi'`)
- **`biblebooks_abbr`** -- abbreviations per language (e.g., `ENGLISH = 'Gen'`, `ITALIAN = 'Gen | Gn | Ge'`)

Multiple abbreviations for the same language are separated by ` | `. The first value is the preferred abbreviation.

In PostgreSQL a third table, **`biblebooks_codes`** (migration `046`), gives each book number its USFM and OSIS code (`GEN` / `Gen`, `EST` / `Esth`, …); `/metadata/biblebooks` returns it as `codes`. See [[Database Schema#book-codes-table-postgresql]].

Supported languages: Afrikaans, Albanian, Amharic, Arabic, Chinese, Croatian, Czech, English, Filipino, French, German, Greek, Hungarian, Italian, Japanese, Korean, Latin, Polish, Portuguese, Romanian, Russian, Spanish, Tamil, Thai, Vietnamese.

## Notes on Alternate Naming

The Douay-Rheims and the Vulgate name some books differently, and for Samuel, Kings, Ezra and Nehemiah their numbers are shifted:

| BG name | Book | DRB (printed) | VGCL (printed) |
|---------|------|---------------|----------------|
| 1-2 Samuel | 9-10 | 1-2 Kings (`1Kgs`, `2Kgs`) | I-II Regum (`1Rg`, `2Rg`) |
| 1-2 Kings | 11-12 | 3-4 Kings (`3Kgs`, `4Kgs`) | III-IV Regum (`3Rg`, `4Rg`) |
| 1-2 Chronicles | 13-14 | 1-2 Paralipomenon | I-II Paralipomenon |
| Ezra | 15 | 1 Esdras | Esdræ |
| Nehemiah | 16 | 2 Esdras | Nehemiæ |
| Tobit | 17 | Tobias | Tobiæ |
| Sirach | 28 | Ecclesiasticus | Ecclesiasticus |
| Revelation | 73 | Apocalypse | Apocalypsis |

The book number is the stable identifier. A book *name*, though, can mean different books in different traditions, so which book a name means depends on the `book_names` parameter of `/quote`:

- **`book_names=shared`** (the default): a name is read by the shared names in `biblebooks_fullname` / `biblebooks_abbr`, where every name means one book in every language. `1 Kings`, `I Regum`, `1 Re` and `1 Rois` are always book 11, never 1 Samuel. The shared names hold the one-to-one renamings as aliases (`Paralipomenon`, `Tobias`, `Ecclesiasticus`, `Apocalypse`), but not the shifted numbering: `3 Kings`, `III Regum`, `1 Esdras` and `2 Esdras` are no book. Where a language's own usage keeps the shifted numbering, the shared names follow it: Russian `3Царств` is book 11 and `1Царств` book 9.
- **`book_names=edition`**: a name is read first as the requested edition names its books (`fullname`, then `abbrev` in its `*_idx` table), then by the shared names. Since migration 077 ([#302](https://github.com/BibleGet-I-O/endpoint/pull/302)) the DRB and VGCL indexes hold their printed names, so with DRB `1 Kings` is book 9 and `3 Kings` book 11, and with VGCL `I Regum` is book 9 and `III Regum` book 11. A modern name the edition does not use falls back to the shared names (`1 Samuel` in DRB is still book 9). With several editions, a name they give to different books is refused (`1 Kings` with DRB and NABRE).

The sources of the printed names:
- **DRB names:** drbo.org.
- **DRB abbreviations:** the Catholic Encyclopedia's Douay forms.
- **VGCL names and abbreviations:** the Clementine Vulgate Project's book list and file names, with the ordinal written first (`I Regum`).

Migration 077's header lists every book. The other editions' indexes already held their printed names. Answers carry the edition's names in `book` and `bookabbrev`, so a DRB answer for 1 Samuel is headed `1 Kings`.
