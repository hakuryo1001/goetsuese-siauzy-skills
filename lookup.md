# Goetsuese dictionary lookup

Search the local Wu JSON in [`dictionaries/`](dictionaries/) with file reads and `rg`.

The catalog covers Ningbo lexicons, DINISHING standard Wu and dialect wordlists (Suzhou, Wuxi, Ningbo, Shanghai), Wiktionary Wu, PUTARA broadcast morphemes, a 1925 Shanghai primer extract, and a CjangCjengh pronunciation layer for many localities.

`putara-grammar` records 播音體 forms. Written Goetsuese uses those forms. Do not treat a hit there as a Shanghai, Suzhou, Ningbo, or Wuxi attestation. `wang-tingjue-1925` records Shanghai words from a 1925 primer. Use it for lexical attestation. Do not copy the primer’s syntax.

Readings in the JSON are citation readings. They are not surface tone-sandhi. Spell ngven with [ngven.md](ngven.md). Entering tone is `q`.

Wu has literary and colloquial readings. When a reading is requested, check `dictionaries/readings/` for the named locality and say whether the hit is a literary or colloquial reading if the source marks that. Do not paste a literary reading onto an everyday word.

## When this applies

Use this skill when the task needs a Wu word, phrase, ngven reading, definition, example, dialect note, or construction evidence. Typical triggers:

- how to say, read, or explain a Wu word
- translation into or out of Wu / Goetsuese
- 吳語, 上海話, 蘇州話, 寧波話, Shanghainese, Soochowese, ngven, Siauzy
- dialect questions for Shanghai, Suzhou, Ningbo, Wuxi, Hangzhou, Wenzhou, or another Wu locality

During Wu generation or revision, look a word up here before inventing an equivalent. For a construction (仔, 勒海, 拿, 撥), search example sentences and definitions, not only headwords.

## Catalog

Read [`dictionaries/index.json`](dictionaries/index.json) first. Each book has `id`, `name`, `dialect`, `entries_count`, and either `file` or `chunk_dir`. `readings_manifest` points at the pronunciation layer.

| ID | Name | Dialect | Layout |
| --- | --- | --- | --- |
| `ionkaon-dictionary` | ionkaon/dictionary — Ningbo lexicon | NB | `dictionaries/ionkaon-dictionary/` |
| `ionkaon-data` | ionkaon/data — Ningbo dictionary indices | NB | `dictionaries/ionkaon-data/` |
| `dinishing-vocabulary` | DINISHING/vocabulary — Standard Wu vocabulary | WUU | `dictionaries/dinishing-vocabulary/` |
| `dinishing-sucieu` | DINISHING Suzhou | SZ | `dictionaries/dinishing-sucieu.json` |
| `dinishing-vusik` | DINISHING Wuxi | WX | `dictionaries/dinishing-vusik.json` |
| `dinishing-ningpou-thong` | DINISHING Ningbo Thong | NB | `dictionaries/dinishing-ningpou-thong.json` |
| `dinishing-shanghai-pott` | DINISHING Shanghai Pott | SH | `dictionaries/dinishing-shanghai-pott.json` |
| `wiktionary-wu` | Wiktionary Wu | WUU | `dictionaries/wiktionary-wu.json` |
| `putara-grammar` | PUTARA broadcast grammar morphemes | WUU | `dictionaries/putara-grammar.json` |
| `wang-tingjue-1925` | 增補實用上海語, 王廷珏 1925 | SH | `dictionaries/wang-tingjue-1925.json` |

Chunked books keep numbered files such as `chunk-0000.json` plus `manifest.json`. Search the chunk directory.

Pronunciation-only files live in [`dictionaries/readings/`](dictionaries/readings/). Read [`dictionaries/readings/manifest.json`](dictionaries/readings/manifest.json) and open the locality file, for example `SH-zaonhe.json` or `SZ-suzhou.json`. Those files are reading maps keyed by headword. They usually give IPA, not definitions.

## Entry fields

Dictionary JSON files other than `index.json` and the readings maps are arrays of entries. Useful fields:

- `id` — stable entry id
- `source_book` — cite this
- `headword.display` / `headword.search` / `headword.normalized`
- `phonetic.ngven` — canonical romanization; may be empty
- `phonetic.original` — source transcription
- `senses[].definition`, `senses[].label`, `senses[].examples[]`
- `keywords` — headword, ngven, and source spellings
- `dialect.name` / `dialect.region_code`
- `entry_type` — `character`, `word`, or `phrase`
- `meta.romanization_scheme` — source scheme before ngven conversion

Example objects from a search are enough. Do not load a whole book into the reply.

Some Ningbo index books have page-only definitions. Say so. Prefer a book that actually glosses the word.

## Search procedure

1. Read `dictionaries/index.json` and choose the books that match the dialect or the question.
2. If the task names no locality, written Goetsuese is 播音體: search `putara-grammar` for function words, then `dinishing-vocabulary` (`WUU`) and `wiktionary-wu` for content words. Say which book each hit belongs to.
3. If the user names Shanghai, Suzhou, Ningbo, or Wuxi, search that dialect’s books first, then `WUU` books for a gloss if the locality book is an index only.
4. Monolith books: search `dictionaries/<id>.json`.
5. Chunked books (`ionkaon-dictionary/`, `ionkaon-data/`, `dinishing-vocabulary/`):
   - Read `manifest.json`.
   - Search every `chunk-*.json` in the directory. These chunks are numbered, not lettered.
6. Match `headword`, ngven, and definition. Accept Traditional and Simplified input. Search `keywords` as well as `headword.display`.
7. For pronunciation of a named locality, also search `dictionaries/readings/<CODE>-<name>.json`.
8. Cite `source_book`. Show `phonetic.ngven` when present. If `ngven` is empty, show `phonetic.original` and say the canonical ngven is missing. Name the dialect.

Use `rg` rather than opening large files in full. Monolith and chunk files are minified onto one line, so a raw `rg` hit is the whole file. Extract a window around the hit:

```bash
rg -o --max-count 20 '.{0,40}"display":"儂".{0,240}' dictionaries/*.json
rg -o --max-count 20 '.{0,40}"display":"啥人".{0,240}' dictionaries/dinishing-vocabulary dictionaries/ionkaon-dictionary
rg -o --max-count 20 '.{0,40}"儂".{0,160}' dictionaries/readings/SH-zaonhe.json
rg -o --max-count 20 '.{0,80}勒海.{0,160}' dictionaries/dinishing-sucieu.json
```

For a known chunk:

```bash
rg -o --max-count 20 '.{0,40}"display":"阿拉".{0,240}' dictionaries/ionkaon-dictionary/chunk-0000.json
```

To fetch one entry by id, extract a window around that id.

## Query patterns

**Headword**

- 儂 哪能讀？
- What does 物事 mean?

Search the display form, then Simplified or variant forms if needed.

**ngven**

- aq laq 是啥意思？
- What word is zaon he?

Search ngven with spaces first, then the concatenated form in `keywords`. If the query is Wugniu (`gn` instead of `ny`), also search `phonetic.original`.

**Reverse / definition**

- Wu word for "who"?
- 上海話「不知道」哪能講？

Search definition text and English glosses. Confirm the hit is a real headword, not a passing mention in an example.

**Construction**

Search example sentences for the particle or complement: `仔`, `勒海`, `覅`, `撥`. A headword hit with an empty definition is not enough to assert a construction.

**Dialect**

If the user names Suzhou, Ningbo, Wuxi, Hangzhou, or Wenzhou, search that book or readings file and say which dialect the reading belongs to. Shanghai and Suzhou readings often differ; show both when they do. Do not paste one locality’s form into another locality’s answer.

## Answer format

Single entry:

```
【啥人】 sa nyin

釋義：誰
例句：倷尋啥人？
來源：吳語方言詞彙庫 · 蘇州（DINISHING）
方言：蘇州（SZ）
```

Several hits: list headword, ngven, a short gloss, dialect, and `source_book`.

Rules:

- ngven is lowercase, space-separated, citation spelling: `aq laq`, `zaon he`
- Polyphonic characters: show every attested reading
- Include dictionary examples when present
- Note colloquial, formal, or vulgar labels when `senses[].label` or `meta` has them
- Prefer the source headword spelling
- If nothing matches, say so, then retry with the other script, ngven, Wugniu original, and a definition search

## Generation use

When writing or revising Wu, use this lookup to check:

- whether a candidate word is attested for the named locality
- the ngven reading
- a native collocation or classifier
- a Suzhou, Ningbo, or Wuxi form that should not be substituted into 播音體 or Shanghai prose
- a 播音體 suffix that should not be substituted into a named-locality transcript

Do not treat a dictionary hit as automatic permission to use a slang or regional form. Register still follows [SKILL.md](SKILL.md) and [register.md](register.md).
