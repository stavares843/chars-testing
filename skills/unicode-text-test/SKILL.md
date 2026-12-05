---
name: unicode-text-test
description: Test how a project handles international and tricky Unicode text. Runs the cases in cases.json (world scripts, right-to-left text, emoji, combining marks, characters outside the BMP, case mapping, zero-width and bidi control characters, look-alike letters) through the project's real validation, normalization, truncation, search, storage and display code, and reports what breaks. Use when someone asks whether their app handles Unicode, i18n or emoji correctly, when adding username, display name, file name or search features, or when a bug involves garbled, reversed, cut or invisible characters.
---

# Unicode text test

Runs every case in `cases.json` (next to this file) through the project's own text-handling code. Each case has `group`, `title`, `text` and `expect` (what correct handling looks like).

Groups:
- `scripts`: text in many writing systems. Checks storage round-trips and that the UI can show it.
- `rtl`: Arabic, Hebrew and mixed-direction text.
- `emoji`: ZWJ sequences, skin tones, flags, keycaps.
- `length`: normalization, characters outside the BMP, truncation, combining marks, long words, case mapping.
- `invisible`: zero-width characters, bidi controls, look-alike letters, unusual spaces, control characters. These are the security-relevant cases.

## 1. Find where text is handled

Find the code paths that touch user-provided text and list them:
- validation: length limits, regexes, allowed-character rules for usernames, display names, slugs, file names, emails
- transformation: trimming, normalization (NFC/NFKC), case changes, slugify, truncation and ellipsis, excerpt or preview generation
- comparison: uniqueness checks, search, sorting, case-insensitive matching
- storage: database column types and collation, encoding of files and APIs, JSON serialization
- display: templates and components that show user text, `dir`/`lang` attributes, `<bdi>`, CSS on text containers (`overflow-wrap`, `text-transform`, `line-height`, `overflow`)

If there is no user-provided text, say so and stop.

## 2. Run the cases

Write one temporary script in the project's own language that imports the real functions found above (validators, normalizers, truncate, slugify, search or compare helpers, serializers) and calls each one with every case's `text`. Record the output, any exception, and for length functions the reported length. If a function needs a database, use the project's test database setup if one exists; otherwise skip storage and say so. Do not install new packages without asking. Do not change application code.

## 3. Check the results

A case fails if any of these is true:
- **Corruption:** output contains U+FFFD, a lone surrogate, or differs from the input after a save-and-load round-trip (except for intended normalization).
- **Broken truncation:** a truncated result ends in the middle of a grapheme cluster: half a surrogate pair, a ZWJ sequence cut short, a base letter separated from its combining mark, or half a flag. Compare against grapheme segmentation (`Intl.Segmenter` in JavaScript, the `grapheme` or `regex` `\X` package in Python, `unicode-segmentation` in Rust, `uniseg` in Go).
- **Wrong length:** a user-facing character counter or limit counts UTF-16 units or bytes where the UI says "characters" (for example the family emoji counts as 11).
- **Normalization:** the two forms of é in the combining case are treated as different by a uniqueness check, search or compare.
- **Case mapping:** case-insensitive compare uses lower or upper casing instead of case folding, or applies locale rules globally (Turkish İ).
- **Identifiers accept invisible or bidi characters:** usernames, slugs or file names accept U+200B to U+200D, U+FEFF, U+202A to U+202E, U+2066 to U+2069, or control characters. Display names and free text are different: U+200D (zero width joiner) is part of many emoji and U+200C (zero width non-joiner) is needed in Persian and several Indic scripts, so there only bidi controls, U+200B, U+FEFF and control characters are a problem. Mixed-script look-alikes being accepted is a warning unless the field is security-sensitive (login names, domains, payees).
- **Display:** user text is shown without `dir="auto"` or `<bdi>` where it sits inside other text, containers lack `overflow-wrap: anywhere` (the long word overflows), or combining marks can spill over other content.
- **Storage:** a MySQL `utf8` (utf8mb3) column truncates or rejects emoji and characters outside the BMP, or PostgreSQL rejects U+0000 with an unhandled error.

Fonts and shaping (missing glyphs shown as boxes, broken conjuncts, dotted circles) can't be checked from code. If a browser tool is available, render the `scripts` and `emoji` cases in the app and look; otherwise list them as "check by eye" and point to the test page: https://stavares843.github.io/chars-testing/chars-testing.html

## 4. Report

One table per code path:

| Case | Group | Result | What happened |
|---|---|---|---|

Result is `pass`, `fail`, `warn`, `check by eye` or `not applicable`. Quote the actual output for every fail. Then list fixes, most important first, with the exact change for this project, for example:
- normalize to NFC on input, before storing and comparing
- count and truncate by grapheme clusters
- reject bidi controls, zero-width and control characters in identifiers
- `dir="auto"` on user text, `<bdi>` around names inside sentences, `overflow-wrap: anywhere` on user text containers
- `utf8mb4` columns in MySQL

Delete the temporary script at the end. Offer to keep it as a regression test in the project's test suite instead; only do that if the user agrees.
