# HSK 3.0 Syllabus Data (grammar & writing characters)

Open, **source-verified** dataset sliced from the official *November 2025 HSK 3.0 exam
syllabus* (銆婃柊鐗圚SK鑰冭瘯澶х翰銆? published 18 Nov 2025 by the Center for Language Education
and Cooperation & China Tests International on chinesetest.cn).

This repository is the **data companion** to [hsklist.com](https://www.hsklist.com/), which
publishes the vocabulary lists. Here we seed two facets that go *beyond* vocabulary:

| File | What | Rows |
|------|------|------|
| `data/grammar-pilot.csv` / `.json` | Grammar sentence patterns by level (gloss + example) | 59 |
| `data/writing-radicals-pilot.csv` / `.json` | Required writing characters with Kangxi radical, indices, stroke counts & stroke order | 441 |
| `data/quarantine.json` | Rows deliberately **not** published because they failed source cross-check | 115 |

**Status: pilot (500 points).** Counts and provenance are pinned to the source, not guessed.

## Why this exists (the honest part)

Every PDF table-extraction pipeline quietly invents rows. We refuse that. Each grammar
pattern had to be located in the official grammar outline's own text before it was kept;
115 candidates that could not be cleanly matched in the flattened PDF table were **quarantined
and published as-is in `quarantine.json`** rather than silently fixed or dropped. Writing
characters come straight from the official writing-character tables; their radical index and
stroke counts come from **Unicode Unihan (`kRSUnicode`)**, not from our own counting.

## Provenance

- Source: official syllabus PDF, **SHA-256 head `d8b66465`**, 406 pp, published 2025-11-18.
- Extraction: per-band writing tables (p.374+) and grammar outline (p.382+) from the PDF text layer (`SHA-256 head c4cb5442`).
- Radical index & total strokes: Unicode Unihan `kRSUnicode` / `kTotalStrokes` (Kangxi-based, 1鈥?14).
- Radical glyph & stroke order: local HSK/hanzi dictionary joins, verified against Unihan.
- Grammar glosses: authored by hsklist.com; patterns cross-checked against the official outline.
- Build/date and full method: see `PROVENANCE.md`.

## Schema

`grammar-pilot.csv`: `level, seq, pattern, gloss_en, example_zh, example_en, source`
`writing-radicals-pilot.csv`: `level, seq, char, pinyin, radical, radical_index, strokes_outside_radical, total_strokes, stroke_order, source`

`radical_index` is the Kangxi radical number (1鈥?14); `radical` is the radical glyph;
`strokes_outside_radical` + the radical's own strokes sum to `total_strokes` (Unihan convention).

## Use & cite

Free to use, adapt and redistribute with attribution. The exam syllabus itself is a public
standard (facts are not copyrightable); Unihan data is under the Unicode License; our
original compilation and glosses are **CC BY 4.0**. Cite us with `CITATION.cff` (GitHub
renders a one-click citation) or:

> GaiChongyang / hsklist.com. *HSK 3.0 Syllabus Data (grammar & writing characters), pilot release.* https://github.com/21598588/hsk30-syllabus-data 鈥?source: official November 2025 HSK exam syllabus (PDF sha256 head d8b66465).

*Not affiliated with Chinese Test (姹夎€冨浗闄?.*
