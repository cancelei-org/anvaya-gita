# Contributing to the Anvaya Gītā

Thank you for helping refine an open, public-domain translation of the Bhagavad Gītā.

## The principle

The English is a **machine draft** meant to be improved by people. Every verse is
plain data in `bhagavad-gita/ch-NN.json`. You don't need to be a developer — you need
to read a verse, judge whether the English is faithful and clear, and improve it.

## How to refine a verse

1. **Find the verse.** Verses are grouped by chapter: `bhagavad-gita/ch-02.json` holds
   chapter 2. Search for the `ref` (e.g. `"BG 2.47"`).
2. **Edit only the `en` field.** Leave `ref`, `devanagari`, and `iast` untouched — the
   Sanskrit is the fixed anchor.
3. **Set `"origin": "human"`** on any verse a person has revised.
4. **Open a pull request** describing what you changed and why (e.g. "2.47: 'fruits of
   action' is the established sense of *phala*, clearer than 'results'").

## What makes a good translation here

- **Faithful to the grammar** — render the verse that the Sanskrit actually says, not a
  paraphrase or a sectarian gloss.
- **Plain, readable English** — one to three sentences; no footnotes, verse numbers, or
  commentary inside the `en` string.
- **No copyrighted text** — do not paste from a published translation. Everything here
  is public domain; keep it that way.

## Ground rules

- One concern per pull request when you can — it makes review and discussion easier.
- The Sanskrit (`devanagari`, `iast`) is public-domain source data; corrections to it
  need a citation to a public-domain edition.
- By contributing you agree your changes are released under [CC0 1.0](./LICENSE) — i.e.
  the public domain.

## Validation

A chapter file must keep its shape (see [`schema.json`](./schema.json)) and the book
must total 701 verses. The reader app validates this on build, so a malformed edit will
be caught.
