# Citation Notation

A Bible reference names a book, a chapter, and verses within the chapter. Two punctuation conventions are widespread, and the API accepts both. BibleGet calls them by the character that separates chapter from verse:

| | **Colon notation** | **Comma notation** |
|---|---|---|
| Chapter–verse separator | `:` &nbsp; `Jn 3:16` | `,` &nbsp; `Gv 3,16` |
| Verses that are not consecutive | `,` &nbsp; `Jn 3:16,18` | `.` &nbsp; `Gv 3,16.18` |
| Range | `-` &nbsp; `Jn 3:16-18`, `Jn 3:16-4:2` | `-` &nbsp; `Gv 3,16-18`, `Gv 3,16-4,2` |
| Another chapter or book | `;` &nbsp; `Jn 3:16; 4:1; Mt 5:3` | `;` &nbsp; `Gv 3,16; 4,1; Mt 5,3` |
| API value (`detectedNotation`) | `ENGLISH` | `EUROPEAN` |

So `Mt 1:1-3,5,7-9` and `Mt 1,1-3.5.7-9` are the same reference: Matthew chapter 1, verses 1 to 3, 5, and 7 to 9.

The names describe the punctuation, not a country. Earlier documentation, and the API's own values, call them *English* and *European* notation, but neither label is accurate. The colon is the convention of English-language publishing in general, and British style also uses a full stop. The comma is the convention of most continental European languages, and is equally at home in Latin America and in Catholic publications everywhere (see [Where each notation is used](#where-each-notation-is-used)). The values `ENGLISH` and `EUROPEAN` are kept because clients depend on them.

## How the API reads a reference

`QuoteContext::queryStrClean()` (`src/Pipeline/QuoteContext.php`) normalizes the `query` string before it is tokenized:

1. **Whitespace is removed**, so `Jn 3:16` and `Jn3:16` are the same, as are `Gn 3, 1` and `Gn 3,1`. Some Spanish and French usage writes a space after the comma.
2. **A leading `Cf.`, `Cfr.` or `Confer`** is stripped from each `;`-separated reference.
3. **Every dash is made a hyphen**, so the en dash that SBL and Chicago require (`Jn 3:16–18`) is accepted.
4. **The notation is detected, and colon notation is rewritten as comma notation**: dots are dropped, `,` becomes `.`, and `:` becomes `,`. Everything after this step, the [tokenizer](https://github.com/BibleGet-I-O/endpoint/blob/development/src/Pipeline/Tokenizer/ReferenceTokenizer.php) included, works in comma notation only. This is also why `originalquery` in a response is always in comma notation.

The detection rules:

- A query with no `:` is **comma notation** (`EUROPEAN`).
- A query with a `:` is **colon notation** (`ENGLISH`), unless a `.` appears after a chapter–verse separator. A dot before the separator is an abbreviation dot (`Jn.3:16`), not a verse separator.
- A `:` together with a verse-separating `.` is **`MIXED`**, and the request fails with *"Mixed notations have been detected, please use either colon notation (Jn 3:16) or comma notation (Jn 3,16)."*
- When a query has `:`, `,` and `;`, the first separator of each `;`-separated reference decides. If some references use `:` and others `,`, the query is `MIXED`.

One notation per query: `Jn 3:16; Gv 3,16` is rejected, but each request may use either.

### What the grammar does not accept

- **The full stop as a chapter–verse separator** (`John 3.16`, MHRA and MLA style). With no colon in it, the query is read as comma notation, where a dot separates verses, so it does not mean chapter 3 verse 16.
- **Roman-numeral chapters** (`John iii. 16`).
- **`f.` / `ff.` (German) or `s` / `ss` (Italian, Spanish) for "and following"**. Write the range out (`Joh 3,16-18`). Lowercase letters right after a verse number are read as verse parts (`Mk 1,1a`; see [[Lettered Sub-Verses]]).

Two numbers for one psalm, as in `Sal 50(51),3`, are covered in [[Psalms Numbering]].

### Other clients

The clients check the notation before they send a query: the WordPress plugin (`bibleget-io.php`), the Google Docs add-in (`Sidebar.html`) and the MS Word add-in (`BibleGetHelper.vb`). Each rejects mixed notation with the same message, and some convert colon notation to comma notation themselves. A change to the grammar here must be matched in each of them.

## Where each notation is used

### Colon notation

- **SBL Handbook of Style (2nd ed.)**: *"Cite biblical verses with chapter and verse(s) using arabic numerals separated by a colon. … When referencing consecutive verses, separate the first and last verse numbers with an en dash, not a hyphen"*. Verses in the same chapter are *"separated by a comma and space. A semicolon should separate references to subsequent chapters or books"* (`Matt 2:3; 3:4–6; 4:3, 7`). Source: [Student Supplement for the SBL Handbook of Style, 2nd ed.](https://www.sbl-site.org/assets/pdfs/pubs/sblhssupp2015-02.pdf), which summarizes SBLHS §8.3.
- **Chicago Manual of Style**: "A colon is used between chapter and verse" (16th ed. §14.253, as quoted by the [Princeton University Library guide](https://libguides.princeton.edu/religion/citingsacredtexts); the section number differs in other editions).
- **APA** uses the colon and adds the translation after the reference. **MLA** writes a full stop instead of the colon (`John 3.16`). For both, see [Wikipedia: Bible citation](https://en.wikipedia.org/wiki/Bible_citation), which describes English-language styles only.
- **British style**: the [MHRA Style Guide](https://www.mhra.org.uk/style/chapter7.html), §7.3(d) "Citing the Bible", prescribes the full stop: *"Arabic numerals, separated by a full stop and a space, are used for chapters and verses"* (`Isaiah 22. 17`, `ii Corinthians 5. 13–15`). The colon is common in British publishing too, so the colon is English-language practice, not American practice.

### Comma notation

- **German**: *"Kapitel und Vers werden durch ein Komma voneinander getrennt. Im englischen Sprachraum wird hierfür ein Doppelpunkt verwendet."* Several verses are joined *"ohne Leerzeichen mit einem Punkt"* (`Mt 5,3.5`), and several chapters with a semicolon (`Mt 5; 13`). Source: [Wikipedia (de): Bibelvers, "Konventionen zur Angabe eines Verses"](https://de.wikipedia.org/wiki/Bibelvers). University style sheets prescribe the same rules, for example the [Rostock theology faculty's guide](https://www.theologie.uni-rostock.de/storages/uni-rostock/Alle_THF/THF/Fachgebiete/NT/Zacharias_Frey-Shoukry/Handreichung_zur_formalen_Gestaltung_bibelwissenschaftlicher_Texte_2026-06-10.pdf), which says the chapter number is *"gefolgt von einem Komma ohne Leerzeichen"* and verses are *"durch Punkte ohne Leerzeichen getrennt"*. The *Loccumer Richtlinien* fix the spelling of biblical names and the book abbreviations, not this punctuation.
- **Italian**: the Holy See's Italian *Catechismo* writes `1 Cor 10,11` and `Lc 24,25-27.44-46` ([vatican.va](https://www.vatican.va/archive/catechism_it/p1s1c2a3_it.htm)). A [University of Trieste course text](https://moodle2.units.it/pluginfile.php/372538/mod_resource/content/1/BIBBIA%20LA%20STORIA%20DEL%20TESTO.pdf) describes the chapter number *"seguito normalmente da virgola"*, with verses joined by a dash, or by a dot *"se si intende saltare i numeri intermedi"*.
- **Spanish**: the Universidad Complutense de Madrid's guide [Citar textos bíblicos](https://www.ucm.es/escrituraacademica/file/citaci%C3%B3n-textos-b%C3%ADblicos) says *"Coma: Separa al capítulo del versículo (Gn 3, 1)"*, *"Punto: Significa 'y'"*, *"Guión: Significa 'al'"*, and uses a semicolon between references. It contrasts this with APA's `Mt 5:16`.
- **Polish** scholarly and educational usage is the same (`J 3,16`).

Use is not split cleanly by geography. Dutch and Scandinavian Bible sites, for example, display the colon (`Johannes 3:16`), and Brazilian Protestant usage reportedly writes `Jo 3.16`. These are observations of usage, not style-guide rules, and have not been checked against an authoritative source.

## History

Chapter divisions go back to Stephen Langton in the early 13th century. Verse numbers go back to Robert Estienne (Stephanus), whose 1551 Greek New Testament was the first to number the verses within each chapter; his 1555 Vulgate was the first complete Bible with verse numbers in the text ([Wikipedia: Chapters and verses of the Bible](https://en.wikipedia.org/wiki/Chapters_and_verses_of_the_Bible)). No source found so far explains how the colon and comma conventions arose.

## Machine-readable references

Data formats do not use either notation. [OSIS](https://wiki.crosswire.org/OSIS_Bibles) writes `Gen.1.1`, and a range as `Mark.1.1-Mark.1.8`. Within the database, BibleGet identifies a verse by number, not by a string (see [[Unique Verse Identification]]).
