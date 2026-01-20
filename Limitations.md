Human translators are better, always.

- If you want to learn Toki Pona, there are online teachers that can help you
  understand Toki Pona. Join the
  [kama sona Discord server](https://discord.gg/ChC6qtVsSE).
- If you need help translating bigger texts, there are
  [freelance translators](https://tokipona.org/#translators).

ilo Token can recognize the following:

- Latin text
- UCSUR text

ilo Token can't do the following:

- Translate English into Toki Pona;
  [Here's why](FAQ#why-cant-it-translate-from-english-to-toki-pona).
- Translate compounds as a whole such as translating "tomo tawa" into "vehicle";
  [Here's why](FAQ#why-not-translate-compounds-as-one-word).
- Understand contexts.
- Translate Tokiponized proper words into un-Tokiponized words such as
  translating "Manka" into "Minecraft".
- Infer original names from cartouches with su-style abbreviation.

The following are unrecognized by ilo Token. The pencil emoji ✏️ means it is a
limitation due to being work in progress, and it will be lifted soon.

<!-- Don't over-complicate, remove the obvious "no one will do this" limitations as well as nonstandard nasin's -->

- ✏️ "X ala X" constructions
  ([#57](https://github.com/ilo-token/ilo-token.github.io/issues/57))
- ✏️ Preposition within subject or phrase
  ([#88](https://github.com/ilo-token/ilo-token.github.io/issues/88))
- ✏️ Combined number glyphs
  ([#34](https://github.com/ilo-token/ilo-token.github.io/issues/35))
- ✏️ nasin sitelen kalama pi linja lili a.k.a. cartouche tally marks
  ([#90](https://github.com/ilo-token/ilo-token.github.io/issues/90))
- Linku sandbox words a.k.a. proposed words that are not in active use;
  [Here's why](FAQ#why-it-doesnt-understand-x); (Some words are not yet
  implemented, [you can help!](Guidelines-for-editing-dictionary))
- Multiple sentences (At most 2 sentences are allowed);
  [Here's why](FAQ#why-not-translate-multiple-sentences)
- Long text (>500)
- Uncommon grammatical features or "nasin";
  [Here's why](FAQ#why-it-doesnt-understand-x)
- Uncommon use of punctuation; [Here's why](FAQ#why-it-doesnt-understand-x)
- Ungrammatical constructions and beginner mistakes
- Quotation
- Preverb with modifiers other than "ala"
- Preposition with modifiers other than "ala"
- Sentence with both "li" and "o" (If separated by "la", it is recognized)
- Multiple "pi" (partly recognized, some constructions are recognized, some
  aren't)
- "taso" or "kin" as headword
- "anu" as content word ([setup available])

[setup available]: Custom-dictionary-setup
[custom dictionary]: Guidelines-for-editing-dictionary

There are even more pedantic limitations listed in the source code:
[`src/parser/filter.ts`](https://github.com/ilo-token/ilo-token.github.io/blob/master/src/parser/filter.ts).
Some of the limitations might be lifted later.

## Disclaimer

ilo Token is not authoritative. Translations must not be considered accurate
until verified. Errors doesn't mean the Toki Pona text is invalid. The output
translations aren't exhaustive: There can be valid interpretation that ilo Token
doesn't cover.

While ilo Token can serve as a dictionary, it is not a substitute for high
quality dictionaries such as [lipu Linku](https://linku.la/).
