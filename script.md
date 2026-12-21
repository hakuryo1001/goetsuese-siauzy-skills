# Script: Han, ngven, Siauzy

Generate Wu first. Then ngven. Then mixed Han–Siauzy for written Goetsuese.

This pack does not encode Siauzy glyphs. Glyph charts live outside this folder. The rules below come from PUTARA’s 《吳小字字符表&吳語播音體拼寫規則》 and saiilliw’s 《吳語小字方案》.

## Division of labour

- Content words stay in Han.
- Function words and grammatical markers go in Siauzy, so localities with different pronunciations can share one sentence skeleton.
- Siauzy can also write words with no settled Han spelling, and can gloss a Han character.
- Do not romanize the whole text. The essays reject full Latinization as a written standard.
- Do not treat a Republican primer, or 《海上花列傳》, as a modern Wu generation model. Those texts often keep Mandarin syntax under a thin Wu lexicon.

## Spelling notes from the essays

- The romanization behind Siauzy is 通用吳語拼音. This pack’s citation spelling is ngven. See [ngven.md](ngven.md).
- Entering tone is marked. In ngven the coda is `q`.
- Tone is decided by the initial’s 清濁. Citation spelling does not show surface sandhi.
- Northern Wu sandhi is left-dominant: the first syllable sets the domain. A Mandarin compound read as one Wu word is often the wrong prosodic unit. 《中華人民共和國》 is three Wu words, not one.
- Southern Wu sandhi runs the other way. Southern Wu remains unsupported for generation.

## Literary and colloquial readings

文白異讀 is a grammatical fact, not only a pronunciation fact. A literary reading on an everyday word, or a colloquial reading on a learned word, is a register error. Check `dictionaries/readings/`.

The essay’s example 嫑伊 means “don’t”, not “don’t him”. Do not parse the second syllable as a pronoun unless lookup supports that reading.

文讀 is the current or earlier 推普 reading. 白讀 is the older layer that still carries Wu grammar and word-formation. Do not flatten every character to one reading.

## Pipeline

1. Write the sentence in Han Wu.
2. If a reading is needed, spell citation ngven.
3. For written Goetsuese, mark function words in Siauzy and leave content words in Han.
