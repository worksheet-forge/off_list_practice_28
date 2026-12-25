# Spelling Open Practice, Grades 2–8

A spelling bee practice app with grade-level words from past years' lists, for going beyond the current PSIA study list. It reads each word aloud, your child types it, and it scores each 20-word test. No account or sign-up needed.

Live site: https://worksheet-forge.github.io/off_list_practice_28/
Setup help for families: https://worksheet-forge.github.io/off_list_practice_28/help.html

## How it works

- Pick a level: **Grades 2–3**, **Grades 4–5** or **Grades 6–8**.
- Pick the words: **PSIA list + off-list** gives 16 off-list words and 4 from this year's PSIA list in each test, about the mix real contests use. **Off-list only** gives 20 off-list words.
- Words don't repeat until the whole pool has come up. Words that appeared on several past lists come up a little sooner.
- Tap the honeycomb button to hear the word again, or use **Say it slowly**, **Use in a sentence** and **Definition** for help.
- The score page shows every word, what was typed and the correct spelling, tagged *PSIA* or *Off-list*, with a separate score for each. **Redo the missed words** retests just the misses.
- Answers aren't case-sensitive, and either spelling counts for words with two accepted spellings. Multi-word entries need every word, hyphenated ones need their hyphens, and ones with an apostrophe need the apostrophe. Accent marks are optional ("eclair" counts for éclair).
- Works on iPad, iPhone, Android and computers. It can be added to the Home Screen, and each level can be saved for offline use from Settings.
- Nothing is collected. Scores and progress stay in each device's browser, separately for each level.

## Where the words come from

Off-list words come from the UIL spelling lists for 2022–23 through 2025–26, one division up from PSIA: Grades 3–4 for the 2–3 level, Grades 5–6 for 4–5, and Grades 7–8 for 6–8. These are the lists PSIA used in those years. Words on this year's lists are left out, and a word that appears at more than one level stays in the lowest one.

| Level | Off-list words | This year's PSIA list |
|---|---|---|
| Grades 2–3 | 1,448 | 600 |
| Grades 4–5 | 1,774 | 800 |
| Grades 6–8 | 1,869 | 900 |

## What's in this folder

- `index.html` is the app.
- `help.html` is the setup page for families.
- `data.json` holds the word lists, example sentences and definitions.
- `audio/` holds the recorded clips (words, slow versions, sentences and definitions), made with Kokoro text-to-speech: `x23`, `x45` and `x68` for the off-list words, `p23`, `p45` and `p68` for this year's PSIA lists, and `common` for letters and score messages. If a clip is missing, the app uses the device's built-in voice for it.
- `sw.js`, `manifest.webmanifest` and the icons let it work offline and install to the Home Screen.

The `audio` folder name and the folders inside it must stay lowercase. GitHub Pages treats `Audio` and `audio` as different folders.

This app shares the `worksheet-forge.github.io` address with the PSIA list apps at `/spelling/` (Grades 2–3), `/Spelling45/` (Grades 4–5) and `/spelling68/` (Grades 6–8), but keeps its own progress, saved audio and Home Screen icon, so a family can install all of them without them mixing.
