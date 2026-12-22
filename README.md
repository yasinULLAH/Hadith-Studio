# Hadith Studio — Multilingual Hadith Library & Research Corpus

[![Live Web App](https://img.shields.io/badge/Live%20App-Hadith%20Studio-0a6c4c?style=for-the-badge)](https://yasinullah.github.io/Hadith-Studio/)
[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Full%20Dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english)
[![Code License: MIT](https://img.shields.io/badge/Code-MIT-blue?style=for-the-badge)](LICENSE)
[![Data: Educational Use](https://img.shields.io/badge/Compilation-CC%20BY--NC--SA%204.0-lightgrey?style=for-the-badge)](COPYRIGHT.md)

**Hadith Studio** is a free, open-access, offline-capable bilingual web application and structured Islamic research corpus covering **58 classical hadith books**, **337,440 hadiths**, **533,584 Urdu & English translations**, **5,074,693 cross-references**, **275,422 interactive *isnad* chain trees**, and **34,142 narrator records**.

> **Launch the App:** [https://yasinullah.github.io/Hadith-Studio/](https://yasinullah.github.io/Hadith-Studio/)  
> **Download Full Archive (SQLite + JSONL):** [Kaggle Dataset](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english)

---

## Highlights & Verified Corpus Statistics

| Metric | Verified Count | Notes |
| --- | ---: | --- |
| **Hadith Books** | **58** | 55 populated collections + 3 origin-empty shells (books 11, 12, 13) |
| **Chapters** | **3,490** | Structured Arabic, Urdu, and English chapter trees |
| **Hadith Records** | **337,440** | Arabic *matn* (with & without *tashkeel*), numbering, *takhreej*, grading |
| **Urdu Translations** | **345,219** | Indexed for diacritic-insensitive BM25 search |
| **English Translations** | **188,365** | Across 37 English-populated collections |
| **Inline Narrator Links** | **1,691,185** | Linked directly to narrator biographies |
| **Cross-References (*Jadwal*)** | **5,074,693** | *Mukarrar*, *itraf*, *shahid*, *takhreej*, external books & similarity % |
| **Isnad Chain Trees** | **275,422** | 10,531,102 flattened hierarchical chain nodes with *madar* pivots |
| **Narrator Directory** | **34,142** | 34,109 full profiles, 180,868 *Jarh wa Ta'dil* quotes, 295,874 teacher/student edges |
| **Scholarly Extras** | **76** | 43 author biographies, 26 book introductions, 7 reference guides |

---

## Hadith Studio Web App Features

- **Zero-Backend & Offline-First:** Runs entirely in the browser with a Web Worker, IndexedDB caching, and lazy gzip decompression (`DecompressionStream`).
- **Fast Bilingual Search:** Diacritic-insensitive Arabic, Urdu, and English search with BM25 ranking, exact phrase matching, and operator filters.
- **Interactive *Isnad* Explorer:** Explore hierarchical transmission trees with *madar* (pivot) detection and clickable narrator nodes.
- **Cross-Reference (*Jadwal*) Viewer:** Inspect repetitions (*mukarrar*), parallels (*itraf*), supporting witnesses (*shawahid*), and *takhreej* references.
- **Narrator Encyclopedia:** Search 34,142 narrators with Ibn Hajar & Al-Dhahabi grades, *Jarh wa Ta'dil* quotes (including Al-Albani and Al-A'zami tabs), and teacher/student networks.
- **Personal Study Tools:** Bookmarks, custom collections, auto-saved research notes, side-by-side comparison (up to 3 hadiths), reading history, JSON backup/restore, shareable cards, and 4 reading themes (Light, Sepia, Emerald, Dark).
- **Mobile-First Bilingual UI:** Seamless toggle between **Urdu (RTL)** and **English (LTR)** with adjustable Arabic, Urdu, and English typography.

---

## What Is Included in This Repository

```text
Hadith-Studio/
├── index.html              Single-file Hadith Studio web application
├── .nojekyll               Enables direct GitHub Pages static serving
├── data/
│   ├── manifest.json       Version stamp, sizes & SHA-256 digests
│   ├── meta.json           58-book catalog, chapter trees & summary counts
│   ├── stats.json          Global BM25 document-frequency statistics
│   ├── extras.json.gz      Author biographies, book insights & guides
│   ├── books/              58 gzipped per-book hadith content shards
│   ├── index/              58 gzipped per-book inverted BM25 search indexes
│   ├── enrich/             55 gzipped cross-reference & isnad tree shards
│   └── narrators/          Directory index + 32 narrator profile shards
├── schema/
│   ├── hadith.schema.json  JSON Schema (Draft 2020-12) for hadith exports
│   └── narrator.schema.json JSON Schema (Draft 2020-12) for narrator exports
├── export/
│   ├── catalog.json        Master book & chapter catalog
│   ├── extras/             Author bios, book insights & feature guides (JSON)
│   └── samples/            56 ready-to-inspect sample JSON files
├── README.md               This overview
├── DATASET.md              Detailed data dictionary, schema & BibTeX citation
├── USAGE.md                User guide, search syntax & developer code examples
├── COPYRIGHT.md            Layered rights, source attribution & takedown policy
├── DISCLAIMER.md           Legal, scholarly & accuracy disclaimer
├── CONTRIBUTING.md         Reporting errors, suggestions & takedown requests
└── LICENSE                 MIT License (software) + Scope Note
```

### Full Bulk Archives (SQLite & JSONL)

To keep this repository lightweight, fast to clone, and within GitHub Pages limits (under 1 GB), the full bulk archives are hosted separately on Kaggle:

- **Compressed SQLite database** (`islamic_urdu_books.sqlite3.gz`, ~1.7 GB — 10 GB uncompressed)
- **Full JSONL exports** (`export/hadith/*.jsonl`, ~7.9 GB across 55 books)
- **Full narrators JSONL** (`export/narrators/narrators.jsonl`, ~179 MB)

**Download from Kaggle:** [yasinullah/islamic-hadith-corpus-urdu-arabic-english](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english)

---

## Documentation

- **[USAGE.md](USAGE.md)** — Using Hadith Studio online or locally, search operators, and Python / Node.js / SQLite examples.
- **[DATASET.md](DATASET.md)** — Complete schema, table counts, coverage notes (including origin-empty books 11, 12, and 13), and citation format.
- **[COPYRIGHT.md](COPYRIGHT.md)** — Layered copyright breakdown, attribution, permitted/prohibited uses, and notice-and-takedown procedure.
- **[DISCLAIMER.md](DISCLAIMER.md)** — Complete legal, scholarly, religious/fiqh, accuracy, and limitation-of-liability disclaimer.
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — How to report errors, suggest improvements, or submit a copyright inquiry.

---

## Quick Local Preview

```bash
git clone --depth 1 https://github.com/yasinULLAH/Hadith-Studio.git
cd Hadith-Studio
python -m http.server 8000
```

Open `http://localhost:8000` in your browser. (Opening `index.html` directly over `file://` also works in demo preview mode with built-in sample data.)

---

## License, Copyright & Legal Disclaimer

**Please read [COPYRIGHT.md](COPYRIGHT.md) and [DISCLAIMER.md](DISCLAIMER.md) in full before reusing this project or dataset.**

- **Software & UI Code (`index.html`, schemas, documentation):** Licensed under the [MIT License](LICENSE).
- **Compilation & Structuring Layer:** Provided for **non-commercial educational, scholarly, and research use** under **CC BY-NC-SA 4.0**.
- **Underlying Third-Party Content:** Modern critical editions, *tashkeel*/editorial annotations, Urdu and English translations, grading remarks, commentaries, narrator biographies, author biographies, and cross-reference tables **remain the property of their respective authors, translators, scholars, publishers, and source platform (`islamicurdubooks.com` / `en.islamicurdubooks.com`)**. This project is an independent initiative and is **not affiliated with or endorsed by** `islamicurdubooks.com` or any publisher.
- **No Fatwa / Verify Sources:** Provided strictly **"AS IS"** for study and research. It is not a legal or religious ruling (*fatwa*). Always verify critical narrations, gradings, and translations against authoritative printed editions and qualified scholars.
- **Takedown Policy:** Rights holders requesting removal, correction, or updated attribution may open a GitHub Issue titled **"Copyright / Takedown Request"** — verified requests are handled promptly in good faith.

---

## مختصر اردو تعارف

**حدیث اسٹوڈیو** ایک مفت، آف لائن کام کرنے والا اردو، عربی اور انگریزی تحقیقی ویب پلیٹ فارم اور منظم ڈیٹا سیٹ ہے جس میں **58 کتبِ حدیث**، **3,37,440 احادیث**، **5,33,584 اردو و انگریزی تراجم**، **50 لاکھ سے زائد تخریج و کراس ریفرنسز**، **2,75,422 شجرۃ الاسناد** اور **34,142 راویوں** کا ڈیٹا شامل ہے۔

- **آن لائن ایپ:** [Hadith Studio](https://yasinullah.github.io/Hadith-Studio/)
- **مکمل ڈیٹا بیس (SQLite اور JSONL):** [Kaggle Dataset](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english)
- **دستبرداری:** یہ منصوبہ خالصتاً غیر تجارتی تعلیمی، تحقیقی اور مطالعے کے مقاصد کے لیے ہے۔ اصل متون، تراجم، تخریج اور حواشی کے حقوق ان کے متعلقہ مصنفین، مترجمین، ناشرین اور اصل ماخذ (`islamicurdubooks.com`) کے پاس محفوظ ہیں۔ یہ کسی فتویٰ کا متبادل نہیں؛ اہم حوالہ جات کی تصدیق مستند مطبوعہ کتب اور اہلِ علم سے ضرور فرمائیں۔
