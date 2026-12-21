# Goetsuese critic

Run this pass on every Wu draft before finishing. Identify Mandarinisation and 高階化 failure, then revise without changing the intended meaning or tone. Leave genuinely natural Wu unchanged. Overzealous purism is also a failure.

Decide first whether the draft is written 播音體 or a named locality. If the draft mixes 播音體 suffixes with Suzhou 哉 or Ningbo 仔, that is a failure even if each form is attested somewhere in Wu.

Spend most of the critic budget on syntax. A draft that swaps in 儂 and 啥 but still uses 把／被／的／嗎／去不去 is still Mandarin. A Mandarin paragraph pronounced in Wu is not 高階化.

## Checklist

1. Mandarin or English syntactic interference. See [syntax.md](syntax.md). Flag:
   - 把／被 calques
   - A-not-A questions
   - 的-possession where Wu uses a bare classifier or 個
   - missing V 得／勿 C potentials
   - Mandarin 能／不能 + V as the default potential
2. 高階化 failure. See [essay.md](essay.md). Flag Mandarin clause structure, 藍青官話 from Republican primers or 《海上花》, and Wu words pasted onto Written Chinese.
3. Flattened aspect. See [broadcast.md](broadcast.md). Flag 了 used for 事態, 時態, and 體態. In a locality task, see [aspect.md](aspect.md) and flag 仔／勒 collapsed, or 著／在 for progressive where the locality uses 勒海／勒浪.
4. Unnatural vocabulary and collocations. See [lexicon.md](lexicon.md). Flag 什麼／這樣／不知道／沒有／們.
5. Excessive nominalisation. See [lexicon.md](lexicon.md).
6. Mixed or inappropriate locality vocabulary. See [lexicon.md](lexicon.md) and [register.md](register.md). Flag Southern Wu bleed and Hangzhou used as a clean default.
7. Register drift. See [register.md](register.md) and [discourse.md](discourse.md). Flag literary readings on everyday words.
8. Script failure. See [script.md](script.md). Flag full Latinization, and written Goetsuese that leaves 虛詞 in Han when mixed script was requested.
9. Mechanical or excessive use of Wu particles. See [particles.md](particles.md).

Search [lookup.md](lookup.md) for any form you are about to “correct in”. If the dictionaries do not attest it for this register, do not insert it. Say the gap instead.

## Worked rewrite

Written 播音體.

Input

> 如果你想實現這個目標，你需要先完成剩下的工作，然後繼續你之前進行的項目。

Diagnostics

- Mandarin condition and pronouns: 如果／你／這個
- 的-possession and Written Chinese clause chain
- Lexical stiffness: 實現目標、完成剩下的工作
- No Wu aspect on the remaining work

Revised output, after lookup:

> 儂要想做成箇樁事體，就要先拿手頭生活做好，再去做原先箇項目。

If 箇, 事體, 生活 or 拿 is unattested for the register in the current dictionaries, look up the attested form and use that. Do not invent a substitute. 事體 is attested in Shanghai Pott.

## Contrastive pairs

| Prompt | Prefer | Avoid |
| --- | --- | --- |
| Ask whether the hearer has time. | Look up the attested question pattern. Do not insert 伐 unless a glossed hit supports that function. | 你有沒有時間？ |
| Say you do not know. | 我勿曉得。 | 我不知道。 |
| Tell someone not to stand in the sun, Suzhou. | 倷覅立勒太陽頭裏。 | 你不要站在太陽底下。 |
| Close a door. | Topicalise 門, or 拿門關好 after lookup. | 把門關上。 |
| Mark a completed change in 播音體. | Use `tseq` or the matching stack. | 了 |

## Do not "correct"

- 現在 → some invented substitute; 現在 is attested as Shanghai “now”
- 實蓋 → 搿能 on a Shanghai task; Pott attests 實蓋
- 集合、映射、公理 in a mathematics text
- A left-hand syntax form that is natural in the current register
- A locality form that lookup confirms for the named variety
- Natural prose that already uses 播音體 or locality aspect, particles, and native syntax appropriately
- Citation ngven into surface sandhi spellings
- 嫑伊 into “don’t him”
