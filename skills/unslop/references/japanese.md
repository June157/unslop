# Japanese text

Rules for screens with Japanese text, like `lang="ja"` or kana and kanji in the copy. Read [cjk.md](cjk.md) first, then this file, when the screen has Japanese text or when the user asks for a Japanese version. This file adds values for Japanese. Where it differs from cjk.md, the passes or the tokens, this one wins: the families, line heights, letter spacing and line breaks here replace the ones there. Weights follow cjk.md, and sizes and the rest of the tokens stay.

## Families

- Every font stack that can hold Japanese ends with a Japanese family before the generic one, including the mono and display stacks. A Latin family from the table may lead the stack for Latin letters and figures, and the Japanese family after it sets every kana and kanji. A Japanese family the project already uses stays in its stacks.

| Character | Japanese family | Headline partner |
| --- | --- | --- |
| Precise, technical, calm | Noto Sans JP, IBM Plex Sans JP | none |
| Warm, friendly, human | Zen Kaku Gothic New, M PLUS 2 | Zen Old Mincho for the hero headline only |
| Editorial, literary, crafted | Noto Sans JP | Noto Serif JP or Shippori Mincho for headlines |
| Playful, bold | M PLUS Rounded 1c, Zen Maru Gothic | none |

- A stack reads like `"Geist", "Noto Sans JP", sans-serif` for the interface and `"Geist Mono", "Noto Sans JP", monospace` for figures and meta. The Japanese family is loaded, from Google Fonts with only the weights in use and `display=swap`, or the stack is the system one, `"Hiragino Sans", "Hiragino Kaku Gothic ProN", "Yu Gothic UI", Meiryo, sans-serif`. A family named in a stack and never loaded leaves the look to whatever each device has.

## Line height

| Use | Line height |
| --- | --- |
| Body, descriptions, hero subhead | 1.7 to 1.8 |
| Secondary text, captions, small labels, list rows | 1.6 |
| Card and section titles | 1.5 |
| Page title | 1.4 |
| Hero headline | 1.3 to 1.4 |
| Lines of figures only | the values in the tokens |

## Letter spacing

- Letter spacing on Japanese text is 0 at every size, and 0.02 to 0.04em is fine for headlines. Never negative. To tighten a Japanese headline, use `font-feature-settings: "palt"` on the headline only. The negative values in the tokens stay for lines of Latin letters and figures only.

## Line breaks

- Body text gets `line-break: strict`. A headline breaks between phrases, never inside a word, with `<br>` at the phrase break or `word-break: auto-phrase` and `text-wrap: balance`. Body lines stay within about 40 characters, so a text column is at most around `40em` wide.

---

Added in the June157/unslop fork to unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0.
