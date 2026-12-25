## Description

Word Count now gives more accurate numbers for Chinese text. No new commands and no UI changes.

- **Words:** Quotation marks (`“”`), dashes, `……`, `·`, half-width brackets, `/`, and invisible characters such as zero-width spaces no longer count as words. `他說“你好”。` gives 4 words instead of 6. `〇` and `々` now count, so `二〇二六年` gives 5 words instead of 4.
- **Sentences:** A line break now ends a sentence, so a title or heading no longer joins the next sentence. An ellipsis with text directly after it does not end one, so `我想……算了。` is 1 sentence instead of 2.
- **Time:** Chinese, Japanese, and Korean characters now use Chinese speeds of 390 characters a minute to read ([Brysbaert 2019](https://doi.org/10.1016/j.jml.2019.104047)) and 255 to speak ([IReST 2012](https://doi.org/10.1167/iovs.11-8284)). Before, each character used the English word speeds of 275 and 180.

The sentence change also affects other languages. English text with headings or lists gives a higher sentence count, and so does text with a line break in the middle of a sentence.

## Screencast

Tested in Raycast 2.18.1 on macOS 27.3.1.

| | Before | After |
| --- | --- | --- |
| Punctuation cases | ![Before: 26 words](https://github.com/madeyexz/raycast-extensions/blob/ext/word-count-chinese-media/cases-before.png?raw=true) | ![After: 22 words](https://github.com/madeyexz/raycast-extensions/blob/ext/word-count-chinese-media/cases-after.png?raw=true) |
| 故鄉 by Lu Xun, from Wikisource | ![Before: 4,704 words, 18 and 27 minutes](https://github.com/madeyexz/raycast-extensions/blob/ext/word-count-chinese-media/guxiang-before.png?raw=true) | ![After: 4,657 words, 12 and 19 minutes](https://github.com/madeyexz/raycast-extensions/blob/ext/word-count-chinese-media/guxiang-after.png?raw=true) |

I also compared the counter with a separate recount on seven public texts: four Wikipedia articles (two Chinese, one Japanese, one English) and three Chinese works from Wikisource. Characters, words, and paragraphs match on all seven. Sentence counts are within 2% of the ICU sentence splitter.

## Checklist

- [x] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [x] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [x] I ran `npm run build` and [tested this distribution build in Raycast](https://developers.raycast.com/basics/prepare-an-extension-for-store#metadata-and-configuration)
- [x] I checked that files in the `assets` folder are used by the extension itself
- [x] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
