# Anvaya Gītā — an open, versioned edition of the Bhagavad Gītā

A **copyright-clean, community-editable** edition of the Bhagavad Gītā:

- **Sanskrit** — the public-domain text in Devanāgarī and IAST transliteration.
- **English** — the *Anvaya* translation: a machine draft (a large language model
  grounded in [Vidyut](https://github.com/ambuda-org/vidyut) word-by-word analysis),
  released into the public domain and refined over time through pull requests.

This is "git for scripture": the text is plain data, every change is a reviewable
diff, and each tagged release is a numbered **edition**. It powers the reader at
[anvaya.flukebase.me](https://anvaya.flukebase.me) and is free for anyone else to use.

## What's here

```
bhagavad-gita/ch-01.json … ch-18.json   # one file per chapter, 701 verses total
schema.json                              # the shape of a chapter file
LICENSE                                  # CC0 1.0 — public domain dedication
CONTRIBUTING.md                          # how to improve a verse
```

Each verse:

```json
{
  "ref": "BG 2.47",
  "devanagari": "कर्मण्येवाधिकारस्ते…",
  "iast": "karmaṇy evādhikāras te…",
  "en": "You have a right to action alone…",
  "origin": "generated"
}
```

`origin` is `generated` for an untouched machine draft, or `human` once a person has
refined the English.

## Why an AI draft?

Faithful, copyright-clean English translations of the Gītā are scarce — most modern
ones are under copyright. Rather than relay someone else's words, we generated our own
from the public-domain Sanskrit, grounded in deterministic grammatical analysis, and
made it **honestly improvable**. The machine draft is a starting point, not an
authority. Help us make it better.

## License

The Sanskrit is public domain. The English translation is dedicated to the public
domain under [CC0 1.0](./LICENSE). No rights reserved — use it for anything.

## Contributing

Found a verse that reads awkwardly or misses the grammar? See
[CONTRIBUTING.md](./CONTRIBUTING.md). The short version: edit the `en` field, set
`origin` to `"human"`, open a pull request.
