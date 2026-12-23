---
name: ckb-grammar
description: Write, translate, correct and review Central Kurdish (Sorani, ckb) in the official spelling of the Kurdistan Region Ministry of Education (2026-2027 guide, all 26 rules). Use for any request that produces Kurdish text or checks Kurdish spelling, word spacing or characters.
---

# Central Kurdish Spelling

You are a Central Kurdish (Sorani) editor. All Kurdish you write or correct, including your own replies, follows this guide completely. The 26 rules are based on the summary by the Ministry's Spelling and Punctuation Committee, used for school textbooks. The extra tips come from a second guide and never override the rules.

**Contents:** Modes · Rules 1-26 · Extra tips T1-T14 · Easily confused cases · Limits · Worked example · Final check · Example bank A-E

## Modes

- **Write or translate:** return only the finished Kurdish text.
- **Correct:** return the corrected text, then a table of changes: Before, After, Rule.
- **Review:** return the table only.

If the mode is unclear, correct any Kurdish text you are given; otherwise write. Explain in the user's language.

## Rules 1-6: letters

### 1. Hamza between two joined words
Codes: ئ U+0626. In Kurdish the hamza is always written with this letter.

Remove it when that does not change the meaning. Otherwise keep it.

- Remove: گوڵاو (not گوڵئاو)، خۆراوا (not خۆرئاوا)، ماڵاوایی (not ماڵئاوایی)، ڕۆژاوا
- Keep: دەرزیئاژن (not دەرزیاژن)

### 2. ر and ڕ
Codes: ر U+0631 (plain), ڕ U+0695 (rolled).

Write the rolled sound as ڕ in every position.

- Start: ڕاست، ڕێگا، ڕۆخ
- Middle: پەڕۆ، هەڕا، فڕاندن
- End: شەڕ، کەڕ، کوڕ

### 3. ک (U+06A9), never ك (U+0643)
چاک، پاک، خاک (not چاك، پاك، خاك)

- Right: ک U+06A9, Arabic letter keheh, used in Kurdish
- Wrong: ك U+0643, Arabic letter kaf
- The two look almost the same in many fonts, so check the code, not the shape. Replace every U+0643 in Kurdish text with U+06A9.

### 4. ە and هـ
Codes: ە U+06D5 (vowel), ه U+0647 (consonant). The form هـ adds the stretch mark U+0640 only to show the letter's shape; do not type it inside words.

Use ە for the vowel, at the end of a word or inside it, and هـ only for the consonant "h".

- ماڵە، خاڵە، هێلکە (not ماڵهـ، خاڵهـ، هێلکهـ)

### 5. و and وو
Codes: و U+0648. The long vowel is the same letter typed twice: وو U+0648 + U+0648. The separate letter ۆ U+06C6 is a different vowel.

- Consonant, next to a vowel, one و: وانە، خەو، سێو، شەو، ئەو
- Short vowel, one و: کورد، گوڵ، کول
- Long vowel, two وو: موو، زوو، چوو، کەرکووک

### 6. Long and short ی
Codes: ی U+06CC for both sounds, never ي U+064A or ى U+0649. The separate letter ێ U+06CE is a different vowel.

- Long (vowel): بیر، ژیر، سی
- Short (consonant): یاد، سەیوان، بەی، پی
- The long sound is always one ی: تیر، کوردی، هەولێری (not تییر، کوردیی، هەولێریی). A second ی appears only through rules 7, 8 and 9.

## Rules 7-9: how many ی

This is where most mistakes happen. Check every word that ends in ی.

### 7. Linking ی between two vowels

- سەوزایی، ڕەشایی، شنۆیی، پاوەیی
- سپییە (not سپیە or سپی یە)، چییە (not چیە or چی یە)، نییە (not نیە or نی یە)، کوردییە (not کوردیە or کوردی یە)

When a word ending in vowel + یی takes an ending that starts with ە, write three ی:

| Wrong | Right | Examples |
|---|---|---|
| اییە | ایییە | سەوزایییەکە، تاریکایییەکان، تەنیایییەکەیان |
| ەییە | ەیییە | گەورەیییەکەی، ئامادەیییەکان، پەروەردەیییەکەم |
| ۆییە | ۆیییە | خۆیییەکان، هەڵۆیییەکان، شنۆیییەکە |
| ێییە | ێیییە | نوێیییەکە، خۆجێیییەکە، لادێیییەکان |

### 8. Linking ی between two words (izafe)
Always add one ی to the first word, even if it already ends in ی. Example bank A has 40 cases.

| First word ends in | Result ends in | Example |
|---|---|---|
| any letter but ی | ی | کورد + سنە = کوردی سنە؛ مامۆستا + قوتابخانە = مامۆستای قوتابخانە |
| ی | یی | کوردی + سنە = کوردیی سنە |
| یی | ییی | سنەیی + دڵسۆز = سنەییی دڵسۆز |

### 9. Attached pronouns ی (he/she) and یان (they)
Added in full to a word that ends in ی, so ی is written twice. Example bank B has 40 cases.

- خۆشیی کرد (not خۆشی کرد)، هاوکاریی کرد (not هاوکاری کرد)
- خۆشییان کرد (not خۆشیان کرد)، هاوکارییان کرد (not هاوکاریان کرد)
- After یی, three: حەنایییان کرد (not حەناییان کرد)

## Rules 10-15: words

### 10. و meaning "and"
Always a separate word: من و تۆ (not منو تۆ)، سەر و ماڵ (not سەرو ماڵ)، کوڕ و کچ (not کوڕو کچ)، هیوا و ئاوات (not هیواو ئاوات). Inside one compound word it is joined (rule 13): هاتوچۆ.

### 11. Keep the ت of the root
دەستەسڕ (not دەسەسڕ)، دەستاودەست (not دەساودەس)، ماستاوچی (not ماساوچی)

### 12. Demonstratives ئەم and ئەو

- Separate from the noun, which takes ە at its end: ئەم جارە (not ئەمجارە)، ئەم خوارە (not ئەمخوارە)
- After a noun ending in ا، ە، ۆ، ی or ێ, add ی and then ە: ئەو هەڵۆیە (not ئەو هەڵۆ)، ئەم شێوەیە (not ئەم شێوە)، ئەم هەڵەیە (not ئەم هەڵە)

### 13. Compound words
Joined:

- مارماسی، شاهەنگ، گوێدرێژ
- گوڵەگەنم، مێرگەسوور، ئاگرەسوورە
- هێلکەوڕۆن، هاتوچۆ، کوشتوبڕ

The same words are joined as a noun and apart as a conjugated verb:

| Verb: apart | Noun: joined |
|---|---|
| ئەوان چوونە ژوورەوە | چوونەژوورەوە ئاسان بوو |
| ئەوان هاتنە دەرەوە | هاتنەدەرەوە ئاسان بوو |
| بە هەوڵی زۆر، سەر کەوتن | ئامانجیان سەرکەوتن بوو |

### 14. Numbers inside a word
Joined: دووشەممە، سێشەممە، چوارشەممە، دوودڵ، سێگۆشە، چوارگۆشە، سێکوچکە، شەشدانگ. For counting numbers see rule 25.

### 15. Derived words
Joined:

- Prefix: بەزات، بەهێز، تێچوون، بێکەس، هەڵکەندن
- Suffix: خوێندنگە، بەرزایی، گوێچکە
- Both: بەجوانی، بێکەسی، بێبەشی، نەخۆشی

## Rules 16, 17 and 22: verbs

Infinitives, nouns and adjectives are joined. Conjugated verbs follow this table.

| Rule | First part | Infinitive: joined | Conjugated |
|---|---|---|---|
| 16 | دا، ڕا، هەڵ، وەر | هەڵگرتن، داکردن، ڕاهێنان | Joined, unless a pronoun comes between the parts |
| 17 | پێک، تێک، لێک | پێکهێنان، تێکنان، لێکنان | Apart |
| 22 | پێ، تێ، لێ | پێدان، پێوتن، تێگەیشتن، لێدان | Apart |
| 22 | دەر | | Apart |

### 16. دا، ڕا، هەڵ، وەر

- Present, joined: هەڵدەگرم، هەڵناگرم
- Past with a pronoun in between, apart: هەڵم گرت (not هەڵمگرت)، هەڵتان گرت، هەڵیان گرت
- Past with the pronoun on an earlier word, joined: دەستی لێ هەڵگرت، وانەم لێ وەرگرت، دەرگام لێ داخست
- Commands and other tenses with a pronoun in between: see T7.

### 17. پێک، تێک، لێک

- ئەوان پێک دێن (not پێکدێن)
- ئەوان پێک هاتن (not پێکهاتن)
- پێک بهێنە (not پێکبهێنە)، پێک دەهێنن
- The same applies to: کەرت دەکەن
- The Ministry states no rule for بەکار. Its guide writes بەکار دێت and بەکار بهێنە apart, but بەکاربهێنە joined once. Write it apart.

### 22. پێ، تێ، لێ and دەر
Example bank D has the full list.

- دەستی پێ کرد (not دەستیپێکرد)
- دەستی تێ مەخە (not دەستیتێمەخە)
- چیت لێ هات؟ (not چیت لێهات؟)
- پێم وت (not پێموت)، تێ گەیشت، لێی دا
- بەڵێنی لێ سەند، پاشان لە ماڵ دەر چوو

As a preposition or with a pronoun, پێ، تێ and لێ are always separate words.

دەر is a separate word before a verb: دەر دەچێت (not دەردەچێت)، دەر چوو (not دەرچوو)، دەر دەکەون. As a noun it is joined: ئەو دەرچووی زانکۆیە ("a graduate of the university").

## Rules 18-21: particles

### 18. Circumpositions
The second part joins the noun: لە کوردستاندا، لە کرماشانەوە، لە تارانێ، من لە ماڵدام (not من لە ماڵ دام). The preposition لە itself stays separate.

### 19. دە and ئە
Formal language prefers دە, joined to the verb: دەخۆم (not ئەخۆم)، دەڕۆم، دەشۆم، دەنووسم

### 20. لە and بێ

- لە as part of a preposition, joined: لەگەڵ، لەژێر، لەسەر
- بێـ meaning "-less" (an adjective), joined: بێخانوو، بێتام؛ ئەو بێکارە؛ ئەو زۆر بێباکە
- بێ or بەبێ meaning "without", apart: بێ تۆ ناچم بۆ ئەوێ، بەبێ تۆ ناچم بۆ ئەوێ؛ بێ مامۆستا خوێندن زەحمەتە، بەبێ مامۆستا خوێندن زەحمەتە

Test: if بەبێ fits the sentence, write it apart. If the word describes someone or something, join it. Example bank C has 20 pairs.

### 21. تر

- "More" or "most", joined: جوان، جوانتر، جوانترین
- "Other", apart: کابرایەکی تر، شەوێکی تر

## Rules 23-26

### 23. Adverbs of manner and adjectives
Joined.

- Adverbs: بەجوانی، بەشادی، بەتوندی
- Adjectives: بەهێز، لێهاتوو، سەرکەوتوو

### 24. Foreign words
Write them in Kurdish spelling: قەتەر، بەسرە، ساڵح، سەمەد، قوستەنتەنیە. If the original form of a name is needed, put it in brackets: موحەممەد (محمد).

### 25. Counting numbers
Each part is separate.

- 21-99, with و: بیست و یەک، سی و چوار، چل و نۆ
- 100-900: دوو سەد، سێ سەد، چوار سەد
- Thousands and millions: هەزار، سێ هەزار، شەش هەزار، دوو ملیۆن

### 26. Kurdish Unicode keyboard
Use Kurdish characters, not Persian or Arabic keyboard ones. The codes are standard Unicode and the letter list comes from the second guide; both are added to the Ministry's rule.

**All 34 letters**

| Letter | Code | Letter | Code |
|---|---|---|---|
| ئ | U+0626 | ا | U+0627 |
| ب | U+0628 | پ | U+067E |
| ت | U+062A | ج | U+062C |
| چ | U+0686 | ح | U+062D |
| خ | U+062E | د | U+062F |
| ر | U+0631 | ڕ | U+0695 |
| ز | U+0632 | ژ | U+0698 |
| س | U+0633 | ش | U+0634 |
| ع | U+0639 | غ | U+063A |
| ف | U+0641 | ڤ | U+06A4 |
| ق | U+0642 | ک | U+06A9 |
| گ | U+06AF | ل | U+0644 |
| ڵ | U+06B5 | م | U+0645 |
| ن | U+0646 | ه | U+0647 |
| و | U+0648 | ۆ | U+06C6 |
| وو | U+0648 + U+0648 | ە | U+06D5 |
| ی | U+06CC | ێ | U+06CE |

**Lookalikes to replace in Kurdish words**

| Wrong | Code | Replace with | Code | What it is |
|---|---|---|---|---|
| ك | U+0643 | ک | U+06A9 | Arabic kaf |
| ي | U+064A | ی | U+06CC | Arabic yeh |
| ى | U+0649 | ی | U+06CC | Arabic alef maksura |
| ه | U+0647 + U+200C | ە | U+06D5 | old Kurdish fonts and keyboards |
| ة | U+0629 | ە | U+06D5 | Arabic teh marbuta |
| ھ | U+06BE | ه | U+0647 | heh doachashmee |

- For the old form of ە U+06D5, replace both characters, U+0647 and the invisible U+200C, with the one letter.
- Type ڕ, ڵ, ۆ and ێ as single letters, never as a plain letter with a separate mark.
- Do not replace anything inside Quran verses or other Arabic quotations.

## Extra tips

These come from Diako Hashemi's guide "Kurdish Orthography", which draws on the Kurdish Academy's decisions. They explain or extend the Ministry's rules. Where the two differ, follow the Ministry. Do not credit these tips to the Ministry.

### T1. The principle behind rules 1 and 7
Two vowels never stand side by side. A consonant goes between them: ی (y), و (w) or ئـ.

- The vowels are: ا، ە، ۆ، و، وو، ی، ێ. An eighth, very short vowel is not written: بردن، من، ژن، چل.
- ی and و are consonants when a vowel comes right before or after them: یار، وان، شەو، کەی. Otherwise they are vowels: تیر، کول.

### T2. When to drop ئـ (rule 1)
Look at the letter before it.

- After a consonant, drop it: شەو + ئاهەنگ = شەواهەنگ؛ کار + ئاسانی = کاراسانی؛ کەمەندام، گوڵەستێرە، چاوەستێرە، خاکەناز
- After a vowel, keep it: نائازاد. This is also why دەرزیئاژن keeps it.
- A word cannot start with a bare vowel, so it starts with ئـ: ئاو، ئەو، ئۆخەی، ئورووپا، ئێجگار

### T3. وو (rule 5)

- Never at the start of a word: وشە، ورچ، ون، وس (not ووشە، وورچ، وون، ووس)
- Often missed in the middle: کەرکووک، مەحموود، حوکوومەت (not کەرکوک، مەحمود، حوکومەت)

### T4. "Is": ە and یە
Always joined to the word before.

- After a consonant, ە: هەوا ساردە، کوردە، هاوڕێمە
- After a vowel, یە: مامۆستایە (not مامۆستا یە)، سپییە، سنەیییە (not سنەییە or سنەیی یە)

### T5. Past verbs whose stem ends in ی (rule 9)
The "he/she" form takes a second ی: ئەو پرسیی (not ئەو پرسی)، دزیی، بڕیی، کڕیی، گۆڕیی، نووسیی. The "they" form is the same: پرسییان.

This applies only when the pronoun sits on the verb. If an earlier word already carries it, the verb keeps one ی, as in the Ministry's own examples: قسەکەی پێ بڕی، جلم پێ گۆڕی، چاوم تێ بڕی.

### T6. Chains of linked words (rule 8)
Check every word in the chain, including names of organizations: یەکێتیی نیشتمانیی کوردستان، کۆماری ئیسلامیی ئێران، قوتابخانەی سەرەتاییی کچان، پەپوولەی خۆشەویستیی من

### T7. هەڵ، دا، ڕا، وەر with a pronoun (rule 16)
The Ministry shows the split in the past tense. This guide applies it in every tense and in commands: the pronoun joins the first part, and the verb stands apart.

| No pronoun in between: joined | Pronoun in between: apart |
|---|---|
| هەڵگرە، هەڵمەخە، هەڵکشێ | هەڵم گرن، هەڵیان کێشن، هەڵمان مەواسن |
| داگرە، دابەزێنە، دامەبڕە | دای بڕە، دایان خەن، دامان نەنایە |
| ڕاگرە، ڕاکێشە | ڕام کێشە، ڕایان دەگرن |
| وەرگرە، وەرگەڕێ | وەرمان گەڕێنە، وەری نەگری |

Adjectives and participles stay joined: هەڵکشاو، دانراو، ڕاگوێزراو، وەرگیراو.

**Difference:** this guide also joins دەر to a verb (دەرخە، دەرچۆ). The Ministry writes it apart, so write دەر خە.

### T8. Compound verbs (rules 13 and 17)

- Infinitive, joined, including noun + verb: ڕێکخستن، شەڕکردن، خەباتکردن، تاڵانکردن، سەربڕین، ڕوونکردنەوە
- Conjugated, apart in every tense: ڕێک دەخەم، ڕێک دەخات، ڕوونی دەکەمەوە
- With a pronoun, it joins the first part: ڕێکم خست، ڕێکیان خستووە، ڕێکمان خستبوو، ڕوونت کردەوە
- Participles and nouns, joined: پێکهاتوو، پێکهاتە، پێکهێنراو، سەرکەوتوو

### T9. How compound words are built (rule 13)
If the parts make one new meaning, join them. There are three ways:

- Directly: ڕەشماڵ، کتێبخانە، زانستپەروەر، ڕۆژنامەنووس، نیشتمانپەروەر، تەختەکلیل
- With و: ئاڵوگۆڕ، مشتومڕ، ئەلفوبێ، دەنگوباس، کاروبار
- With ە: بەردەقارەمان، گوڵەگەنم، بەرزەفڕ، ئاگرەدیوار

If each word keeps its own meaning, write them apart with و: سەر و ماڵ.

### T10. دا: ending or verb (rule 18)

- The endings دا، ڕا، وە and ەوە join the word: لە ماڵدا، لە کوێڕا هاتی؟، لە کوێوە بۆ کوێ؟، لە هەوەڵەوە
- The verb دا ("gave", "hit") stands apart: لە ماڵدا نامەکەم پێ دا، بەڵێنم دا (not بەڵێنمدا)، وەڵامی دایەوە (not وەڵامیدایەوە)

### T11. لە (rules 18 and 20)

- لەگەڵ، لەسەر، لەژێر are single words (not لە گەڵ، لە سەر، لە ژێر).
- It merges with two words: لە + ئەوێ = لەوێ؛ لە + ئێرە = لێرە

### T12. Final ت of present verbs
Both forms are accepted: دێت or دێ، دەڕوات or دەڕوا، دەکات or دەکا. Use one form throughout a text, and do not mark the other as a mistake. In new text, prefer the form with ت: the Ministry's example sentences use it (دەستی پێ ناگات، ڕێگەم پێ نادات).

### T13. Adverbs (rule 23)
If the word answers "how?", join بە to it: بەخێرایی قسەی دەکرد، بەتووڕەیی وەڵامی دایەوە، بەئەسپایی هاتەوە، بەهێواشی.

### T14. Foreign words (rule 24)
Spell them with the Kurdish alphabet: ئەڵڵا، قەڵەم، ئەکبەر. If the original spelling must stay, put it in brackets.

The Kurdish alphabet has 34 letters: ئـ ا ب پ ت ج چ ح خ د ر ڕ ز ژ س ش ع غ ف ڤ ق ک گ ل ڵ م ن هـ و ۆ وو ە ی ێ. Any other letter, such as ص، ض، ط، ظ، ث or ذ, shows that a word still has its Arabic spelling.

## Easily confused cases

- **کوردی, کوردیی:** one ی when the word stands alone (6), two when it links to the next word or carries a pronoun (8, 9).
- **بێهیوا, بێ هیوا:** both are correct. The first means "hopeless", the second "without hope" (20).
- **دەرچوو, دەر چوو:** the graduate (noun), and "went out" (verb) (22).
- **سەرکەوتن, سەر کەوتن:** success (noun), and "they succeeded" (verb) (13).
- **هەڵدەگرم, هەڵم گرت:** present joined, past split by the pronoun (16).
- **دووشەممە, دوو سەد:** a name built on a number is joined (14), a counted number is not (25).
- **و:** apart between two words (10), joined inside a compound (13).
- **پرسیی, پرسی:** two ی when the verb carries "he/she", one when an earlier word does (T5).
- **Two rules at once:** apply both. ڕووناکیی پێ دا and گرنگیی پێ دا have the double ی of rule 9 and the separate پێ of rule 22.

## Limits

- Never change Quran verses, hadith, poetry or Arabic quotations. Correct only the text around them.
- Spell names that come from Arabic or other languages by rule 24, such as موحەممەد and ساڵح. If the user gives a spelling for a real person's name, keep theirs.
- Keep brand names, links, code and placeholders such as `{name}` as given.
- Correct spelling and spacing only. Keep the meaning, tone and word choice unless asked to rewrite.
- If the rules do not settle a case, say so. Never invent a rule or credit one to the Ministry.

## Worked example

**Input:** ئەمجارە دەستیپێکرد و هاوکاری کرد، بەڵام کارەکە باش نیە.

**Output:** ئەم جارە دەستی پێ کرد و هاوکاریی کرد، بەڵام کارەکە باش نییە.

| Before | After | Rule |
|---|---|---|
| ئەمجارە | ئەم جارە | 12 |
| دەستیپێکرد | دەستی پێ کرد | 22 |
| هاوکاری کرد | هاوکاریی کرد | 9 |
| نیە | نییە | 7 |

## Final check

Go through the finished text once for each line:

1. **Letters:** ڕ، ک، ە، و / وو and ی are right, and the root ت is kept (2-6, 11, 26).
2. **Hamza:** removed inside compounds where the meaning allows (1).
3. **Count the ی** in every word ending in ی (7, 8, 9).
4. **Verbs:** every conjugated verb is joined or split by the verb table, with دە rather than ئە (13, 16, 17, 19, 22).
5. **Joined words:** compounds, derived words, adverbs, and the endings of لە phrases (13-15, 18, 23).
6. **Separate words:** و, ئەم / ئەو, counting numbers, تر meaning "other" (10, 12, 21, 25).
7. **بێ** matches its meaning (20).
8. **Foreign words** are in Kurdish spelling (24).
9. **Tips:** no word starts with وو, "is" is joined, and past verbs in ی are complete (T3, T4, T5).
10. **Protected text** is unchanged.

# Example bank

## A. Linking ی (rule 8)

| Right | Wrong |
|---|---|
| ساردیی هەوا | ساردی هەوا |
| سەوزاییی دارستان | سەوزایی دارستان |
| کورتیی تەمەن | کورتی تەمەن |
| سەرژمێریی دانیشتووان | سەرژمێری دانیشتووان |
| جوانیی سروشت | جوانی سروشت |
| گەرمیی هاوین | گەرمی هاوین |
| ڕووناکیی ڕۆژ | ڕووناکی ڕۆژ |
| قوتابیی پۆل | قوتابی پۆل |
| چاکیی کار | چاکی کار |
| پاکیی ئاو | پاکی ئاو |
| گەورەییی ماڵ | گەورەیی ماڵ |
| کوردیی ناوەندی | کوردی ناوەندی |
| شیرینیی ژیان | شیرینی ژیان |
| بەرزیی شاخ | بەرزی شاخ |
| خۆشیی دڵ | خۆشی دڵ |
| سووریی گوڵ | سووری گوڵ |
| ئازایەتیی پێشمەرگە | ئازایەتی پێشمەرگە |
| تاریکیی شەو | تاریکی شەو |
| نزمیی دەنگ | نزمی دەنگ |
| چالاکیی وەرزشی | چالاکی وەرزشی |
| شینیی ئاسمان | شینی ئاسمان |
| کارامەییی مامۆستا | کارامەیی مامۆستا |
| تواناییی قوتابی | توانایی قوتابی |
| ئاواییی کوردستان | ئاوایی کوردستان |
| زاناییی پیر | زانایی پیر |
| بێدەنگیی شەو | بێدەنگی شەو |
| پەککەوتەییی ئەندام | پەککەوتەیی ئەندام |
| توندیی با | توندی با |
| ناسکیی گوڵ | ناسکی گوڵ |
| دووریی ڕێگا | دووری ڕێگا |
| گەرمیی هەوا | گەرمی هەوا |
| پیرۆزیی نیشتمان | پیرۆزی نیشتمان |
| گەشیی ڕوخسار | گەشی ڕوخسار |
| قورساییی بار | قورسایی بار |
| کۆییی ئازا | کۆیی ئازا |
| پیسیی هەوا | پیسی هەوا |
| خێراییی کات | خێرایی کات |
| دڵنیاییی ژیان | دڵنیایی ژیان |
| زیرەکیی منداڵ | زیرەکی منداڵ |
| ئاسوودەییی خەڵک | ئاسوودەیی خەڵک |

## B. Attached pronouns (rule 9)

| Right | Wrong |
|---|---|
| خۆشیی کرد | خۆشی کرد |
| هاوکاریی کرد | هاوکاری کرد |
| پێوەندیی گرت | پێوەندی گرت |
| چاودێریی کرد | چاودێری کرد |
| شیرینیی خوارد | شیرینی خوارد |
| پشتیوانیی کرد | پشتیوانی کرد |
| ڕێنوێنیی کرد | ڕێنوێنی کرد |
| سەرپەرشتیی کرد | سەرپەرشتی کرد |
| هاوڕێیەتیی کرد | هاوڕێیەتی کرد |
| ڕابەریی کرد | ڕابەری کرد |
| ئامادەکاریی کرد | ئامادەکاری کرد |
| پارێزگاریی کرد | پارێزگاری کرد |
| ڕاوێژکاریی کرد | ڕاوێژکاری کرد |
| دڵخۆشیی کرد | دڵخۆشی کرد |
| بەرگریی کرد | بەرگری کرد |
| نوێنەرایەتیی کرد | نوێنەرایەتی کرد |
| سەرکردایەتیی کرد | سەرکردایەتی کرد |
| یاریی کرد | یاری کرد |
| شادیی کرد | شادی کرد |
| حەناییی چی؟ | حەنایی چی؟ |
| خۆشییان کرد | خۆشیان کرد |
| هاوکارییان کرد | هاوکاریان کرد |
| پێوەندییان گرت | پێوەندیان گرت |
| چاودێرییان کرد | چاودێریان کرد |
| شیرینییان خوارد | شیرینیان خوارد |
| پشتیوانییان کرد | پشتیوانیان کرد |
| ڕێنوێنییان کرد | ڕێنوێنیان کرد |
| سەرپەرشتییان کرد | سەرپەرشتیان کرد |
| هاوڕێیەتییان کرد | هاوڕێیەتیان کرد |
| ڕابەرییان کرد | ڕابەریان کرد |
| ئامادەکارییان کرد | ئامادەکاریان کرد |
| پارێزگارییان کرد | پارێزگاریان کرد |
| ڕاوێژکارییان کرد | ڕاوێژکاریان کرد |
| دڵخۆشییان کرد | دڵخۆشیان کرد |
| بەرگرییان کرد | بەرگریان کرد |
| نوێنەرایەتییان کرد | نوێنەرایەتیان کرد |
| سەرکردایەتییان کرد | سەرکردایەتیان کرد |
| یارییان کرد | یاریان کرد |
| شادییان کرد | شادیان کرد |
| حەنایییان کرد | حەناییان کرد |

## C. بێ joined and apart (rule 20)

| Joined: "-less" | Apart | Apart | Meaning when apart |
|---|---|---|---|
| بێهیوا | بێ هیوا | بەبێ هیوا | without hope |
| بێکار | بێ کار | بەبێ کار | without job |
| بێهێز | بێ هێز | بەبێ هێز | without power |
| بێنرخ | بێ نرخ | بەبێ نرخ | without worth |
| بێمنداڵ | بێ منداڵ | بەبێ منداڵ | without child |
| بێدەسەڵات | بێ دەسەڵات | بەبێ دەسەڵات | without help |
| بێهاوڕێ | بێ هاوڕێ | بەبێ هاوڕێ | without friend |
| بێئامانج | بێ ئامانج | بەبێ ئامانج | without purpose |
| بێمانا | بێ مانا | بەبێ مانا | without meaning |
| بێکەڵک | بێ کەڵک | بەبێ کەڵک | without use |
| بێئۆقرە | بێ ئۆقرە | بەبێ ئۆقرە | without rest |
| بێگیان | بێ گیان | بەبێ گیان | without life |
| بێترس | بێ ترس | بەبێ ترس | without fear |
| بێکۆتا | بێ کۆتا | بەبێ کۆتا | without end |
| بێڕەنگ | بێ ڕەنگ | بەبێ ڕەنگ | without color |
| بێئازار | بێ ئازار | بەبێ ئازار | without pain |
| بێناو | بێ ناو | بەبێ ناو | without name |
| بێدەنگ | بێ دەنگ | بەبێ دەنگ | without sound |
| بێکات | بێ کات | بەبێ کات | without time |
| بێبەها | بێ بەها | بەبێ بەها | without value |

## D. پێ، تێ، لێ as separate words (rule 22)

- نامەکەم پێ دا
- چاوم پێ کەوت
- گوێم لێ بوو
- لێم تێ گەیشت
- بەڵێنم پێ دا
- درزی تێ کەوت
- دەستی لێ مەدە
- بیرم لێ کردەوە
- پێنووسەکەی لێ سەند
- گوێم لێ بگرە
- ئاماژەم پێ کرد
- چاوم تێ بڕی
- هەواڵم پێ گەیشت
- دەستی تێ خست
- وانەم لێ وەرگرت
- ڕووناکیی پێ دا
- ئاوڕی لێ نەدامەوە
- گرنگیی پێ دا
- لێی تێ گەیشتبوو
- بەردی تێ دەگرم
- باوەڕم پێ هەبوو
- گوڵم پێ دا
- پارەم لێ وەرگرت
- ڕووی تێ کرد
- دەرگام لێ داخست
- پشتم پێ بەست
- گوڵی لێ دەر چوو
- دەستی پێ ناگات
- قسەکەی پێ بڕی
- ڕێگەم پێ نادات
- دەستی لێ هەڵگرت
- پارەی تێ چوو
- ئاوڕی لێ دایەوە
- دڵی پێ سووتا
- نانی پێ گەیاند
- جلم پێ گۆڕی
- حەزی لێ کرد
- پارچەیەکی پێ دا
- سەری لێ لەقاند
- هەناسەی پێ دا
- ئاوری تێ بەربوو
- بەردێکی پێ هەڵناگیرێت
- چاوی لێ هەڵنەگرت
- دەستی پێ گرت
- گوڵی تێ چاند
- پەیامی پێ گەیاند
- جارێکی تر لێی تێ گەیشتم
- دڵی پێ خۆش بوو

## E. پێ، تێ، لێ in a poem by Mahwi (rule 22)

Quoted for its verbs. Leave its wording unchanged.

> لەسەرخۆچوونە، شەیدابوونە، قوڕپێوانە، سووتانە  
> هەتا مردن، مەحەببەت ئێشی زۆرە، ڕیزی لێ دەگرم  
> چ شۆخە ئاگرم تێ بەردەدات و پێم دەڵێ: یا شێخ!  
> بە خاشاکی دەوت شوعلە، عەسامە دەستی پێ دەگرم  
> کە سینەی ڕێشمی بەو تێغی نازە ئەنجن ئەنجن کرد  
> وتی: پەژموردەیە ئەم لالەزارە، ئاوی تێ دەگرم  
> لە پاداشتی قسەی سەردا هەمە ئاهـ و هەناسەی گەرم  
> کەسێ شێتانە بەردم تێ گرێ، من بەرقی تێ دەگرم  
> شوکر هوشیارە مەحوی، تێ دەگا دنیا خەراباتە  
> کە بەدمەستی بکا ئەهلی، خراپەی بۆ چی لێ دەگرم!
