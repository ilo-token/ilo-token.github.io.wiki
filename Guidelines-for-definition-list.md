The word for word definition list can be found in `src/definition.ts`. Here are guidelines for making definitions:

- Use new Linku definition if available, otherwise use ku data, otherwise use old Linku definition.
  - [New Linku definition (Check if it's actually an old definition)](https://github.com/lipu-linku/sona/blob/main/words/translations/eng/definitions.toml)
  - ku data and old linku definition can be found in [Linku](https://linku.la)
- Try to use words with broad meaning.
- If one word is a subset of another word, meaning the word is covered by the meaning of another word, then remove the subset word.
  - Consider the vibes as well: "Fuzzy creature" technically covers "beast" but "fuzzy creature" doesn't have the monstrous vibes like "beast".
  - The new Linku definition tends to avoid overlapping words.
- For noun translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ... <noun>`. For example: _palisa_ is "long hard thing". Avoid using the word "and": Avoid "long and hard thing".
- For adjective translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ...`. For example: _palisa_ as adjective is "long hard". Avoid using the word "and": Avoid "long hard".
- If possible, provide noun translation for every word. If the word only have sensible translation to adjective or verb, use the gerund form. **Exceptions**:
  - _taso_: Only provide it's adjective and adverb translation.
  - _kepeken_: Treat _kepeken_ exclusively as preposition.
