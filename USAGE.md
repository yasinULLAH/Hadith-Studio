# Usage Guide — Hadith Studio & Corpus

This guide covers using the **Hadith Studio** web application as well as loading the static shards, JSONL exports, and SQLite database programmatically.

---

## 1. Using Hadith Studio in Your Browser

Visit **[https://yasinullah.github.io/Hadith-Studio/](https://yasinullah.github.io/Hadith-Studio/)** — no account, signup, or installation required.

### Core Workflows

1. **Instant Bilingual Search:** Type Arabic, Urdu, or English words, phrases, or a hadith number from the home screen. Search runs completely inside your browser via a Web Worker with BM25 ranking.
2. **Browse Books & Chapters:** Open the **Books** tab to explore all 58 collections and jump directly into any chapter or hadith number.
3. **Inspect *Isnad* & Cross-References:** Open any hadith card to inspect its interactive *isnad* tree (with *madar* pivot highlighting) and *jadwal* cross-reference table (*mukarrar*, *itraf*, *shahid*, *takhreej*, external books).
4. **Narrator Encyclopedia:** Use the **Narrators** tab to search 34,142 narrators by Arabic name, kunyah, lineage, or ID, and review Ibn Hajar / Al-Dhahabi grades, *Jarh wa Ta'dil* quotes, teachers, and students.
5. **Study & Save Locally:** Bookmark hadiths, organize them into collections, add auto-saved research notes, compare up to 3 hadiths side by side, and export/import your personal data as JSON from **Settings**.
6. **Reading Customization:** Switch between Urdu (RTL) and English (LTR), choose from 4 themes (*Light*, *Sepia*, *Emerald*, *Dark*), toggle Arabic *tashkeel*, toggle English translations, and adjust font sizes.

### Running Hadith Studio Locally

Because browsers restrict `fetch()` over `file://`, serve the folder over a tiny local HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

*(Opening `index.html` directly over `file://` automatically enters Demo Mode with built-in sample records.)*

---

## 2. Reading Static Shards in Python

You can read any gzipped shard inside `data/` without downloading the multi-gigabyte archive:

```python
import gzip
import json

with gzip.open("data/books/book-01-sahih-bukhari.json.gz", "rt", encoding="utf-8") as f:
    book = json.load(f)

print(type(book), len(book))
```

To inspect sample JSONL-compatible records without pulling Kaggle files:

```python
import json

with open("export/samples/book-01-sahih-bukhari.sample.json", "r", encoding="utf-8") as f:
    sample = json.load(f)

print(json.dumps(sample[0], ensure_ascii=False, indent=2)[:1500])
```

---

## 3. Querying the Full SQLite Database (from Kaggle)

After downloading and extracting `islamic_urdu_books.sqlite3.gz` from Kaggle:

```python
import sqlite3

conn = sqlite3.connect("islamic_urdu_books.sqlite3")
conn.row_factory = sqlite3.Row

rows = conn.execute(
    """
    SELECT b.name_en, h.hadith_number, h.arabic_plain, t.text AS urdu_translation
    FROM hadiths h
    JOIN books b ON b.id = h.book_id
    LEFT JOIN translations t ON t.hadith_pk = h.pk AND t.language = 'ur' AND t.position = 0
    WHERE b.id = 1
    LIMIT 5
    """
).fetchall()

for r in rows:
    print(f"[{r['name_en']} #{r['hadith_number']}]")
    print(r["arabic_plain"])
    print(r["urdu_translation"])
    print()
```

---

## 4. Streaming JSONL Exports in Python

```python
import json

with open("export/hadith/book-01-sahih-bukhari.jsonl", "r", encoding="utf-8") as f:
    for i, line in enumerate(f):
        record = json.loads(line)
        print(record.get("hadith_number"), record.get("grading"))
        if i >= 4:
            break
```

---

## 5. Offline Cache & Privacy Notes

- All bookmarks, notes, collections, reading history, and preferences stay **100% locally in your browser** (`IndexedDB` / `localStorage`). Nothing is sent to any remote server.
- To free browser storage or fetch updated data, click **Clear Offline Cache** under **Settings**.
