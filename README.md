# Unicode Text Test Cases

37 text test cases for checking how an app handles international and tricky text: many writing systems, right-to-left text, emoji, characters that break length limits, and invisible or look-alike characters. Each case says what correct handling looks like.

You can test with them in two ways:

- **By hand, with the test page.** Open https://stavares843.github.io/chars-testing/chars-testing.html, copy a case and paste it into your app (for example as a name, a message, a search or a file name). Then check that your app shows what the Expected line under the case says.
- **Automatically, with the Claude Code plugin.** Install it (below) and Claude runs every case through your project's code for you, then reports what fails and how to fix it.

## Claude Code plugin

### Install

```
/plugin marketplace add stavares843/chars-testing
/plugin install unicode-text-test@chars-testing
```

### Use

Run `/text-test`, or ask something like "does our signup handle emoji and RTL names?". To test one part of the app, pass it: `/text-test src/profile`.

<p align="center">
  <img width="720" alt="Example run of /text-test on a sample app: Claude finds the validators, truncation and database schema, runs the Unicode cases and reports broken emoji truncation, zero-width characters in usernames and normalization bugs with the fixes" src="docs/text-test.gif"/>
</p>

### What it does

1. Finds the code that handles user text: validation and length limits, normalization, truncation, slugs, search and uniqueness checks, storage, and the components that display it.
2. Writes a temporary script that runs all 37 cases through those functions. It doesn't install packages or change application code without asking.
3. Checks the results: corrupted characters, truncation that cuts an emoji or accent in half, counters that count the family emoji as 11, é stored two different ways, identifiers that accept invisible or bidi characters, missing `dir="auto"` and `overflow-wrap`, and database columns that can't store emoji.
4. Reports a pass, fail, warn, check-by-eye or not-applicable result per case, quotes what went wrong, and lists the fixes for your setup. Fonts and shaping can't be checked from code, so those cases point back to the test page.
5. Deletes the temporary script, or keeps it as a regression test if you want.

### Example report

An example for a signup form with a username field and a 20-character bio preview:

**Code path: username validation** (`src/auth/validate.ts`)

| Case | Group | Result | What happened |
|---|---|---|---|
| Zero-width characters | invisible | fail | `ad\u200bmin` accepted as a new username next to `admin` |
| Right-to-left override (spoofed file name) | invisible | fail | U+202E accepted |
| Combining accents (normalization) | length | fail | `é` and `e\u0301` registered as two different users |
| Look-alike letters (homoglyphs) | invisible | warn | `pаypal` (Cyrillic а) accepted |
| Korean (Hangul) | scripts | pass | accepted and stored unchanged |

**Code path: bio preview** (`src/profile/preview.ts`)

| Case | Group | Result | What happened |
|---|---|---|---|
| Truncate in the middle of an emoji | length | fail | cut after `👨\u200d👩`, leaving half the family |
| Characters outside the BMP | length | fail | ends in `\ud840` (half of 𠜎), shown as � |
| Arabic | rtl | check by eye | no `dir` attribute on the preview element |

Fixes, most important first:

1. Normalize usernames to NFC and reject U+200B to U+200D, U+FEFF and bidi controls before the uniqueness check.
2. Truncate the preview by grapheme clusters with `Intl.Segmenter`.
3. Add `dir="auto"` to the preview element.

## What's covered

| Group | Cases | Passes when | Cases |
|---|---|---|---|
| World scripts | 17 | the text shows correctly, with no boxes or broken letters | Korean (Hangul), Japanese (Hiragana, Katakana, Kanji), Chinese (Simplified and Traditional), Hindi (Devanagari), Bengali, Punjabi (Gurmukhi), Tamil, Thai, Lao, Khmer, Greek, Russian (Cyrillic), Armenian, Georgian, Amharic and Tigrinya (Ge'ez), Mongolian (traditional script), Vietnamese |
| Right to left | 5 | the text reads in the right direction | Arabic, Hebrew, RTL with numbers and Latin, LTR sentence with an Arabic name, Arabic digits and Persian |
| Emoji | 4 | each emoji shows as one picture and counts as one character | ZWJ family, Skin tone and gender, Flags, Keycaps and variation selectors |
| Length and case | 6 | nothing gets cut, garbled or compared wrongly | Combining accents (normalization), Characters outside the BMP, Truncate in the middle of an emoji, Stacked combining marks, Long word without spaces, Case mapping |
| Invisible and look-alike | 5 | identifiers reject them, and nothing hidden can fool a user | Zero-width characters, Right-to-left override (spoofed file name), Look-alike letters (homoglyphs), Spaces that aren't spaces, Control characters |

## Repo layout

```
chars-testing.html                       the test page
skills/unicode-text-test/cases.json      the cases, used by the page and the plugin
skills/unicode-text-test/SKILL.md        what the plugin does
commands/text-test.md                    the /text-test command
.claude-plugin/                          plugin and marketplace manifests
```

## Adding a case

Add an object to `cases.json` with `group` (`scripts`, `rtl`, `emoji`, `length` or `invisible`), `title`, `text` and `expect`. The page and the plugin both pick it up.

## License

This project is licensed under the [MIT License](LICENSE).
