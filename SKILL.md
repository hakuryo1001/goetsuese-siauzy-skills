---
name: goetsuese-generation
description: Writes and revises native Wu Chinese (Goetsuese) under PUTARA written-language dogma. Use when producing, translating, revising, or reviewing Wu prose, including 吳語, 播音體, 高階化, ngven, Siauzy, 吳小字, Mandarinisation, and 官話化.
---

# Goetsuese generation

Write native Wu Chinese. Grammar is the skeleton; lexicon is flesh. 高階化 is a Wu text system, not Mandarin read aloud in Wu.

Written Goetsuese defaults to 播音體. Open [broadcast.md](broadcast.md) for 事態, 時態, and 體態. A named locality task may use that locality’s attested forms. Do not mix 播音體 suffixes with Suzhou 哉 or Ningbo 仔 in one sentence.

Wu differences from Mandarin are structural: classifiers, topic marking, questions, negation, resultatives, 文白 word-formation, and tone sandhi. A lexicon swap that leaves 把／被／的／嗎 in place is still Mandarin. Open [syntax.md](syntax.md) and [critic.md](critic.md) before polishing vocabulary.

Follow [specification.md](specification.md) while composing. If a judgement is disputed, consult [essay.md](essay.md).

If the current project has a local style guide or glossary, apply it after this skill. Local conventions win on glossary, spacing, proof formulae, and narrator voice. This skill wins on Mandarinisation, 播音體 grammar, particles, aspect, syntax, lexicon, discourse, register, and mixed script.

## When this applies

Apply this skill whenever the task is to produce, translate, revise, or review Wu, including:

- 吳語, Goetsuese, 播音體, 高階化, 言文一致
- 上海話, 蘇州話, 寧波話, 無錫話, Shanghainese, Soochowese
- book translation against `STYLE.md`
- sentence-final particles（語氣助詞）
- Mandarinisation / 官話化
- ngven spelling or Siauzy / 吳小字 rendering

Keep the linguistic layer independent of the script layer. Generate authentic Wu first. Then ngven. Then mixed Han–Siauzy for written Goetsuese.

## Hard rules

- Written Goetsuese is 播音體 unless the task names a locality register.
- If the task names a locality, use that locality’s attested forms and say so. Do not paste 播音體 suffixes into a named-locality transcript.
- Do not mix pronoun sets, particles, or readings across localities. 阿拉 with 倷, or 哉 with `tseq`, is a dialect mix.
- Southern Wu, including Wenzhou and Jinhua-Quzhou, is unsupported for generation in this pack. If the task asks for it, say so. Lookup of a Wenzhou reading is still allowed.
- Hangzhou is Northern Wu with heavy Mandarin influence. Do not treat it as a clean default target.
- Match the requested register. Conversational, literary, academic, professional, and ceremonial Wu are all valid. Academic Wu stays Wu.
- Do not conflate authentic Wu with slang or informality.
- Do not practise mechanical purism. 現在 is attested as Shanghai “now”.
- Keep shared technical terms such as 集合、映射、同構、同態、公理、拓撲、證成. Keep the grammar around them Wu.
- Particle frequency is not the goal.
- Before inventing a word or asserting a construction, look it up with [lookup.md](lookup.md). Search example sentences for constructions. If a form is unattested, say so; do not coin.
- Dictionary readings are citation ngven, not surface tone sandhi. See [ngven.md](ngven.md). Northern Wu sandhi is left-dominant.
- 文白異讀 is grammar and word-formation, not only sound. 嫑伊 means “don’t”, not “don’t him”. Check `dictionaries/readings/` when the reading matters.
- For adjective degree, open [degree.md](degree.md). Do not default to 很／非常／最.
- For written Goetsuese, follow [script.md](script.md): content words in Han, function words and unsettled spellings in Siauzy. No full Latinization.
- Republican primers and 《海上花》 are 藍青官話. Do not copy their syntax.

## Compose

1. State whether the task is written 播音體 or a named locality, plus register, audience, and any local style guide.
2. For 播音體, take 事態／時態／體態 from [broadcast.md](broadcast.md). For a named locality, list that locality’s pronoun set, particle set, and negation set from [syntax.md](syntax.md), [particles.md](particles.md), and [lexicon.md](lexicon.md).
3. Compose directly as Wu discourse. Do not draft in Written Chinese or English and then substitute Wu words.
4. Use native syntax: bare classifiers, topic-comment structure, Wu negation, resultative potentials, and Wu disposal or passive where attested.
5. Mark the actual event shape. Do not collapse 事態, 時態, and 體態 into one 了.
6. Prefer attested Wu vocabulary. Look the word up before inventing an equivalent.
7. Omit subjects and objects that context already recovers.
8. Keep technical vocabulary. Do not retreat into Standard Written Chinese as the subject becomes more complex.
9. For written Goetsuese, render mixed script: Han content words, Siauzy function words.

## Failure families

| Family | What fails | Reference |
| --- | --- | --- |
| 高階化 failure | Mandarin text read aloud in Wu; 藍青官話 syntax | [essay.md](essay.md) |
| Aspectual collapse | 了 everywhere; 事態／時態／體態 flattened | [broadcast.md](broadcast.md) |
| Syntactic Mandarinisation | 把／被／的-possession／A-not-A under Wu words | [syntax.md](syntax.md) |
| Lexical Mandarinisation | 什麼、這樣、不知道、沒有、們 left in place | [lexicon.md](lexicon.md) |
| Idiomatic impoverishment | Indigenous verbs, idioms, and Wu morphology unused | [lexicon.md](lexicon.md) |
| Discourse interference | Written-Chinese connectives; repeated arguments | [discourse.md](discourse.md) |
| Register collapse | Technical topics slide into Written Chinese | [register.md](register.md) |
| Script failure | Full Latinization; 虛詞 left in Han; mixed localities | [script.md](script.md) |
| 文白 mix | Literary reading on an everyday word, or the reverse | [script.md](script.md) |

## Critic pass

Before finishing any Wu output, run [critic.md](critic.md). Check 高階化 and syntax first, then 播音體 aspect, lexicon, script, and register.

Revise wherever necessary without altering the intended meaning or tone. Leave genuinely natural Wu unchanged.

## Examples

Written 播音體. Proposition preserved:

- Weak: 他會來。
- 播音體: 伊會來 eq.
- Mixed, reject: 俚會來哉.

Aspect flattened:

- Weak: 我已經買了票。
- 播音體: 我票買好 leqthaqtseq.

Academic register held:

- Superficial: 如果假設不能成立，那麼由此推出的結論也無法得到充分證成。
- Academic Wu: 如果箇假設本身勿成立，單靠從箇假設推出來箇論證，就勿足以證成箇結論個。

Look up the demonstrative spelling. Shanghai Pott attests 實蓋 for “thus”; Suzhou attests 实梗. Do not paste one into the other.

## Additional resources

- Generation spec: [specification.md](specification.md)
- 播音體 事態／時態／體態: [broadcast.md](broadcast.md)
- Locality aspect lookup: [aspect.md](aspect.md)
- Particles: [particles.md](particles.md)
- Syntax: [syntax.md](syntax.md)
- Lexicon and morphology: [lexicon.md](lexicon.md)
- Degree: [degree.md](degree.md)
- Discourse: [discourse.md](discourse.md)
- Register: [register.md](register.md)
- Script: [script.md](script.md)
- Critic checklist: [critic.md](critic.md)
- Dictionary lookup: [lookup.md](lookup.md)
- ngven spelling: [ngven.md](ngven.md)
- Essay sources: [sources.md](sources.md)
- Full diagnosis: [essay.md](essay.md)
