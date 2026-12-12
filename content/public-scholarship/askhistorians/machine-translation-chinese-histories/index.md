---
title: "Machine translation and the Chinese dynastic histories"
question: "Why is Chinese History so untranslated?"
slug: "machine-translation-chinese-histories"
weight: 54
featured: false
topics: ["Language and writing", "Historiography"]
source_handle: "tenkendojo1"
source_url: "https://www.reddit.com/r/AskHistorians/comments/1rq5kgq/comment/oao18n8/"
source_link_type: "comment"
---
Wow! I can't believe I didn't notice this earlier. Ctext and AI translation, huh, interesting! This comes as a rather ambivalent surprise to me. I'm cautiously optimistic about its pedagogical utility, especially for teaching Chinese history to English-speaking students, and the overall output is honestly more impressive than I would have expected just a few years ago

That said, after a quick glance at some of the machine translations on Ctext.org, I noticed that *odd* errors seem to occur with striking frequency (and by “odd” I mean errors that feel rather different from the kinds of mistakes a human translator usually makes)...

Just from a quick skim through the machine translated [《三國志》](<https://ctext.org/sanguozhi/zh>)[Sanguozhi](<https://ctext.org/sanguozhi/zh>) passages on Ctext, for example:

In the first lines of *Biography of Zhuge Liang《諸葛亮傳》* {{諸葛亮字孔明，琅邪陽都人也。漢司隷校尉諸葛豐後也。父珪，字君貢，漢末為太山郡丞。}}: “漢司隷校尉” somehow becomes “an official of the Former Han,” even though that "Former" label is not in the original; Zhuge Liang’s father somehow becomes "Zhu Gui", as if the model momentarily forgot the family surname *Zhuge.* It is also interesting that “太山郡丞” is rendered with an unexpectedly explanatory parenthetical, “jun cheng (prefectural assistant),” makes me wonder whether some of these glosses are user-added rather than generated in a uniform way?

In the opening lines of the *Biography of Liu Bei* {{先主姓劉，諱備，字玄德，涿郡涿縣人，漢景帝子中山靖王勝之後也。}}: “先主” becomes the rather baffling "Sovereign Emperor” which is especially strange in the historiographical logic of the *Sanguozhi*; “涿郡涿縣” gets treated almost as if *jun* and *xian* were part of the place-name string itself rather than administrative levels (county and commandery); and “中山靖王勝” becomes “King Zhongshan Jingwang Sheng,” looks like the model really failed to parse the Liu Sheng's name and regal title correctly (should be "Liu Sheng, King Jing of Zhongshan").

Here's a even more egregious example of AI translation on CText, from the *Biography of Sun Ce* 《孫策傳》, 1st line: {{策字伯符}} rendered simply as “Ce Zi Bofu.” by the AI. Here the model appears to have failed at the most basic level of word parsing, treating "字" as though it were just another element in the name string itself rather than marker introducing a courtesy name. This is quite odd, considering the model had no trouble identifying the "字" label in earlier translations, hallucination perhaps?

So yes, I'm genuinely impressed that we have arrived at something like this, especially for Ctext out of all places, and I can absolutely see its value as a first-pass learning aid. Though basic parsing errors are still extremely prevalent...
