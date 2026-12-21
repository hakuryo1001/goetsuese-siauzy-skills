# Goetsuese generation skills

Guardrails for writing native Wu Chinese (吳語 / Goetsuese), plus local dictionary JSON for lexical lookup. The problem this package addresses is grammatical and pragmatic Mandarinisation: Wu words on Mandarin syntax, with 播音體 grammar, particles, aspect, classifiers, discourse, register, and mixed script stripped away.

This folder is the language layer. It does not encode Siauzy glyphs. Generate authentic Wu first, then render ngven, then mixed Han–Siauzy for written Goetsuese.

Written default is PUTARA 播音體. Grammar is the skeleton; lexicon is flesh. 高階化 is a Wu text system, not Mandarin read aloud in Wu. A named locality task may use that locality’s attested forms. Do not mix 播音體 with a locality particle set. Southern Wu, including Wenzhou, is unsupported for generation.

## Reading order

1. [SKILL.md](SKILL.md) — operational procedure
2. [specification.md](specification.md) — Level 1 generation spec; also usable as a system prompt
3. [critic.md](critic.md) — revision checklist
4. Reference tables, opened as needed:
   - [broadcast.md](broadcast.md) — 播音體 事態／時態／體態
   - [aspect.md](aspect.md) — locality aspect lookup
   - [particles.md](particles.md)
   - [syntax.md](syntax.md)
   - [lexicon.md](lexicon.md)
   - [degree.md](degree.md)
   - [discourse.md](discourse.md)
   - [register.md](register.md)
   - [script.md](script.md) — Han, ngven, and Siauzy
5. [lookup.md](lookup.md) — search the local dictionaries
6. [ngven.md](ngven.md) — house romanization
7. [sources.md](sources.md) — which essays feed the tables
8. [essay.md](essay.md) — diagnosis of Mandarinised Wu and 藍青官話

## Dictionary lookup

[`dictionaries/`](dictionaries/) holds a local JSON copy of the Wu books extracted from 吳語辭林. Follow [lookup.md](lookup.md): read `dictionaries/index.json`, search monolith files or numbered chunks, cite `source_book`, and show `phonetic.ngven`.

Consult the dictionaries before inventing a Wu equivalent. Search example sentences as well as headwords when the question is a construction. `putara-grammar` records 播音體 morphemes. A locality hit is not a 播音體 form, and a 播音體 hit is not a locality attestation.

## Using this folder

When this folder is the workspace, Cursor and Claude Code discover the skills through:

- `.cursor/skills/goetsuese-generation/SKILL.md`
- `.cursor/skills/goetsuese-dictionary/SKILL.md`
- `.claude/skills/goetsuese-generation/SKILL.md`
- `.claude/skills/goetsuese-dictionary/SKILL.md`

The generation stubs point at the root [SKILL.md](SKILL.md). The dictionary stubs point at [lookup.md](lookup.md). [AGENTS.md](AGENTS.md) is the entry point for other agents.

## Later consumers

A book or tool repo should vendor this package, then keep only a thin local skill that says: read the vendored `SKILL.md`, then apply that project's own style guide and glossary.

Do not copy the tables into every consumer. Update this repo, then bump the vendored copy.

Local conventions win on glossary, spacing, proof formulae and narrator voice. This package wins on Mandarinisation, 播音體 grammar, particles, aspect, syntax, lexicon, discourse, register, and mixed script.
