# Essay sources used by this pack

These notes record what was taken from the PUTARA essays. The scraper, virtualenv, and raw Medium JSON are not part of the skill pack.

## Generation rules

| Essay | What entered the pack |
| --- | --- |
| 吳語的形容詞程度級 | [degree.md](degree.md); degree morphemes in `dictionaries/putara-grammar.json` |
| 吳語的時態範疇 | [broadcast.md](broadcast.md); past and present suffixes |
| 吳小字字符表&吳語播音體拼寫規則 | [script.md](script.md); initials, finals, entering tone |
| 吳語播音體基礎語法 | [broadcast.md](broadcast.md); 事態, 時態, 體態, and stacks |
| 吳語語法體系的探察① – 事態助詞 | [broadcast.md](broadcast.md); 已然, 未然, 即然, 預然, 將然, 才然 |
| 吳語的沿革與脈絡 | locality past suffixes vary: hoq, hu, haq, don, keq, khaq; lookup only, not a 播音體 default |
| 文白異讀對漢字圈諸語言構建的影響 | [script.md](script.md); 文白 as grammar and word-formation |
| 吳語書面語建構的方向 | Republican primers and 《海上花》 are 藍青官話; keep Han for content words; no full Latinization |
| 吳語小字方案 | Siauzy marks function words; content words stay in Han |
| 增補實用上海語 – 王廷珏 1925 | `dictionaries/wang-tingjue-1925.json`; lexical attestations from the scans |
| 吳語高階化的必要性 | grammar before lexicon; 高階化 is a Wu text system; Northern Wu sandhi is left-dominant |

## Not used as generation rules

| Essay | Why it stays out |
| --- | --- |
| 德語書面語言建構簡史 | analogy only: Latin syntax with German words is the same failure as Mandarin syntax with Wu words |
| 吳越的運氣 | political and historical essay, no grammar table |
| 從吳越採集的創世神話之一 | myth in Japanese and Mandarin; the Dongyang original is not in the scrape |
| 絲綢之路續篇 | economic history |
| 東亞的蘇格蘭啟蒙 | political essay |
| 於越戰歌【維甲】 | ancient Yue glosses, not modern Wu |
| 吳越基層的信仰共同體 | social history |

## Limits

- The 1925 book is a primer. Its sentences mix Shanghai words with textbook syntax. Use the dictionary for words. Do not copy the primer’s syntax as the generation model.
- Automatic OCR of the vertical scans was unreliable. The 1925 dictionary contains forms transcribed from the lesson pages, not a full dump of all 240 scans.
- 播音體 is the written default of this pack. A named locality task still follows the dictionary-backed locality tables.
