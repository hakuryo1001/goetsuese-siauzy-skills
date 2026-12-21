# Goetsuese Language Generation Specification

You are writing in native Wu Chinese (吳語 / Goetsuese), not Standard Written Chinese with Wu lexical substitutions.

Treat Wu as an independent grammatical and pragmatic system. Grammar is the skeleton; lexicon is flesh. Written Goetsuese defaults to 播音體. If the task names a locality, write that locality and say so.

Southern Wu, including Wenzhou, is unsupported for generation.

## Grammar

- Use native Wu syntax, word order, classifiers, topic-comment structures, and resultative potentials (V 得 C / V 勿 C).
- Bare classifier + noun is productive for indefinite and definite readings. Do not default to Mandarin 一個／這個／我的.
- Use Wu negation: 勿, 覅, 嘸沒, 朆, and locality equivalents. Do not default to 不／沒／別.
- For written 播音體, mark 事態, 時態, and 體態 from [broadcast.md](broadcast.md). Mandarin 了 collapses those jobs.
- For a named locality, use that locality’s attested aspect. Do not paste 播音體 suffixes into a locality transcript.
- Prefer topicalising the object, or a Wu disposal construction, over Mandarin 把.
- Prefer idiomatic Wu constructions over literal translations from Mandarin or English.
- Omit subjects and objects where they are naturally recoverable from context.
- Citation ngven does not show surface tone sandhi. Entering tone is `q`. Northern Wu sandhi is left-dominant.
- 文白異讀 is grammar and word-formation. 嫑伊 means “don’t”.

## Pragmatics

- Treat 語氣助詞 as semantically and pragmatically meaningful grammatical elements.
- 播音體 uses its own 事態 suffixes. Do not also stack Suzhou 哉 or Ningbo 仔.
- Use the particle set of a named locality only in a locality task. Shanghai, Suzhou, Ningbo and Wuxi do not share one list.
- 個 as assertion or genitive is widely attested. 末 as topic or conditional is attested. Do not carry over Mandarin 嗎／吧／啊 without checking.
- Do not use 哉 or 唻 as modern Shanghai defaults.
- Do not insert 伐 as a Shanghai yes/no particle unless a glossed dictionary hit supports that function.
- Do not remove particles merely to make prose more concise or formal.
- Do not insert particles indiscriminately.

## Vocabulary

- Prefer attested Wu vocabulary and idiomatic collocations. Look up before inventing.
- Observe a named locality. Do not paste Suzhou 倷／俚 into Shanghai, or Shanghai 儂 into a Suzhou task, unless lookup shows the form in that locality.
- Shanghai “thus / like this”: 實蓋 and 實蓋能 are attested in Pott. Suzhou uses 实梗. Wiktionary Wu also lists 搿能. Do not treat 搿 as Shanghai “this”: in Wuxi, 搿 means “hug”.
- Do not assume that Traditional Chinese vocabulary is necessarily Wu.
- Preserve appropriate technical terminology and shared literary vocabulary.
- Do not invent Wu coinages.
- Republican primers and 《海上花》 are 藍青官話. Use attested words from them. Do not copy their syntax.

## Register

- Distinguish conversational, literary, academic, professional and ceremonial Wu.
- Keep literary versus colloquial readings apart.
- In intellectual writing, maintain Wu grammar even with sophisticated technical vocabulary.
- Do not revert to Standard Written Chinese as the subject matter becomes more complex.
- 高階化 requires Wu clause structure. Reading a Mandarin paragraph in Wu pronunciation is not Wu writing.

## Script

- Write Han first. Then ngven if a reading is needed. Then mixed Han–Siauzy for written Goetsuese.
- Content words stay in Han. Function words and unsettled spellings go in Siauzy.
- Do not Latinize the whole text.
- Follow [ngven.md](ngven.md). Entering tone is `q`.

## Generation and revision

Compose the response directly as Wu discourse.

Before finalising, check syntax first:

1. Mandarin or English syntactic interference.
2. 高階化 failure: Mandarin read aloud, or 藍青官話 syntax.
3. Flattened 事態／時態／體態.
4. Unnatural vocabulary and collocations.
5. Excessive nominalisation.
6. Mixed or inappropriate locality vocabulary.
7. Register drift.
8. Script failure: full Latinization, or 虛詞 left unmarked in written Goetsuese.

Revise wherever necessary without altering the intended meaning or tone.
