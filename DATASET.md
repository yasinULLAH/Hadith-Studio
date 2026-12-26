# Dataset Documentation & Data Dictionary

> **📦 Dec 2026:** the generated dataset exports (`data/islamic_urdu_books.sqlite3.gz`, `export/hadith/book-*.jsonl`) moved to the [data-v1 release](../../releases/tag/data-v1) and out of Git LFS. Re-run the export modules to regenerate them locally.


This document describes the structure, schemas, coverage notes, and citation guidelines for the **Hadith Studio** multilingual corpus.

---

## 1. Distribution Formats

| Format | Where Hosted | Approximate Size | Best For |
| --- | --- | ---: | --- |
| **Static Web Shards (`data/**/*.json.gz`)** | This GitHub repo (`main`) | ~817 MB | Browser app, GitHub Pages, lightweight book-by-book download |
| **Samples & Catalog (`export/samples/`, `export/catalog.json`, `export/extras/`)** | This GitHub repo (`main`) | ~26 MB | Schema inspection, quick exploration, prototyping |
| **Normalized SQLite DB (`islamic_urdu_books.sqlite3.gz`)** | [Kaggle Dataset](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english) | ~1.7 GB gz (~10 GB raw) | SQL queries, research analytics, backend apps |
| **Per-Book JSONL (`export/hadith/*.jsonl`)** | [Kaggle Dataset](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english) | ~7.9 GB | NLP, RAG, LLM evaluation, streaming pipelines |
| **Narrators JSONL (`export/narrators/narrators.jsonl`)** | [Kaggle Dataset](https://www.kaggle.com/datasets/yasinullah/islamic-hadith-corpus-urdu-arabic-english) | ~179 MB | Social network analysis, biographical studies |

---

## 2. Snapshot Coverage Summary

- **Snapshot Date:** December 2026
- **Books:** 58 total (55 populated + 3 origin-empty shell books)
- **Chapters:** 3,490
- **Hadiths:** 337,440
- **Translations:** 345,219 Urdu + 188,365 English (533,584 total)
- **Inline Narrator Links:** 1,691,185
- **Cross-References (*Jadwal*):** 5,074,693 across 252,715 enriched hadiths
- **Isnad Chain Trees:** 275,422 trees / 10,531,102 flattened nodes
- **Narrators:** 34,142 directory entries / 34,109 full profiles / 180,868 *Jarh wa Ta'dil* quotes / 295,874 teacher-student edges
- **Site Extras:** 43 author biographies, 26 book introductions, 7 feature guides

### Special Coverage Notes

- **Origin-Empty Shell Books:** Books **`11`** (*Majmua Zaeef Ahadith*), **`12`** (*Mukhtasar Sahih Bukhari*), and **`13`** (*Mukhtasar Sahih Muslim*) contain chapter skeletons with zero hadith entries on the source platform at snapshot time. The web app displays an explicit badge indicating no source entries are available.
- **Narrator Profiles (33 Missing):** Of 34,142 discovered narrator IDs, 33 IDs (`904xxx` range) returned HTTP 404 on the source platform and therefore have directory entries without full biographies.
- **Book Numbering Schemes:** Some collections include letter prefixes or non-numeric chapter introductions (*Tarjamat al-Bab*). Always preserve `hadith_number` as a string key alongside `numbering_scheme`.

---

## 3. SQLite Database Tables (Full Archive)

| Table | Rows | Key | Description |
| --- | ---: | --- | --- |
| `books` | 58 | `id` (`UNIQUE(slug)`) | Master book metadata (Arabic/English titles, author, death year Hijri, declared count, English flag) |
| `chapters` | 3,490 | `id` | Chapter hierarchy with Arabic, Urdu, and English titles and hadith ranges |
| `hadiths` | 337,440 | `pk` (`UNIQUE(book_id, hadith_number)`) | Core hadith texts (`arabic_tashkeel`, `arabic_plain`, `bab_title_*`, `takhreej`, `grading`, toolbar metadata) |
| `translations` | 533,584 | `id` (`UNIQUE(hadith_pk, language, position)`) | Urdu (`ur`) and English (`en`) translations with translator labels |
| `narrators` | 1,691,185 | `id` (`UNIQUE(hadith_pk, position)`) | Inline narrator chain mentions linked to `rawy_id` |
| `hadith_relations` | 5,074,693 | `id` (`UNIQUE(source_hadith_pk, position)`) | *Jadwal* cross-references (`mukarrar`, `itraf`, `shahid`, `takhreej`, external book, similarity %, grading, preview) |
| `hadith_isnad_trees` | 275,422 | `hadith_pk` | Summary counts and full hierarchical JSON of each *isnad* tree |
| `hadith_isnad_nodes` | 10,531,102 | `id` (`UNIQUE(hadith_pk, node_index)`) | Flattened nodes (`parent_node_index`, `depth`, `rawy_id`, `grade`, `is_madar`, `is_partial_madar`) |
| `narrator_directory` | 34,142 | `rawy_id` | Unified searchable narrator index |
| `narrator_profiles` | 34,109 | `rawy_id` | Full biographies, kunyah, nasab, tabaqah, ranks (Ibn Hajar, Al-Dhahabi), residence, death info |
| `narrator_jarh_tadil` | 180,868 | `id` (`UNIQUE(rawy_id, tab_key, position)`) | Scholarly Jarh & Ta'dil quotes (general quotes, Al-Albani, Al-A'zami) |
| `narrator_edges` | 295,874 | `id` (`UNIQUE(rawy_id, relation_role, position)`) | Directed `teacher` and `student` transmission edges |
| `site_extras` | 76 | `id` (`UNIQUE(category, external_id)`) | Author biographies, book introductions, and reference guides |

---

## 4. JSON Schemas

Machine-readable JSON Schema (Draft 2020-12) definitions are included in `schema/`:

- [`schema/hadith.schema.json`](schema/hadith.schema.json) — Validates every record in `export/hadith/*.jsonl` and `export/samples/*.sample.json`.
- [`schema/narrator.schema.json`](schema/narrator.schema.json) — Validates every record in `export/narrators/narrators.jsonl` and `export/samples/narrators.sample.json`.

---

## 5. Static Web Shard Architecture (`data/`)

- `data/manifest.json`: Version stamp plus byte size and SHA-256 checksum for every shard.
- `data/meta.json`: Compact book and chapter catalog consumed immediately at app startup.
- `data/stats.json`: Global document count (`N`) and document frequency map (`df`) for client-side BM25 IDF scoring.
- `data/books/book-XX-<slug>.json.gz`: Full per-book hadith payloads loaded lazily on demand.
- `data/index/book-XX.json.gz`: Inverted term indexes and hadith-number lookup maps per book.
- `data/enrich/book-XX.json.gz`: Lazy *jadwal* cross-references and *isnad* trees per book.
- `data/narrators/index.json.gz` + `shard-00..31.json.gz`: Searchable directory plus 32 modulo shards (`rawy_id % 32`).
- `data/extras.json.gz`: Author biographies, book introductions, and guides.

---

## 6. Suggested Citation

If you use the **Hadith Studio** software or compilation structure in academic or research work, please cite both the **original classical/translated sources** and this compilation:

```bibtex
@misc{hadith_studio_2026,
  author       = {Yasin Ullah and contributors},
  title        = {Hadith Studio: Multilingual Hadith Library and Research Corpus (Arabic, Urdu, English)},
  year         = {2026},
  howpublished = {\url{https://github.com/yasinULLAH/Hadith-Studio}},
  note         = {Non-commercial educational and research compilation of publicly accessible data from islamicurdubooks.com and en.islamicurdubooks.com. Underlying rights belong to respective authors, translators, and publishers.}
}
```
