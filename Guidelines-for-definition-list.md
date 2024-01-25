The word for word definition list can be found in `src/definition.ts`. Here are guidelines for making definitions:

- Use new Linku definition if available, otherwise use ku data (only use index higher or equal to 3), otherwise use pu definitions, otherwise just use the Linku defintions whether it's old or new. The reason for this setup is to better reflect how the community uses the word and avoid archaic definitions.
  - [New Linku definitions (Incomplete, Check if it's actually a pu defintion)](https://github.com/lipu-linku/sona/blob/main/words/translations/eng/definitions.toml)
  - [ku data](https://linku.la)
  - [pu definitions](https://jan-ne.github.io/tp/dictionary)
  - [Linku](https://linku.la)
- Try to use words with broad meaning.
- If one word is a subset of another word, meaning the word is covered by the meaning of another word, then remove the subset word.
  - Consider the vibes as well: "Fuzzy creature" technically covers "beast" but "fuzzy creature" doesn't have the monstrous vibes like "beast".
- For noun translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ... <noun>`. For example: _palisa_ is "long hard thing". Avoid using the word "and": Avoid "long and hard thing".
- For adjective translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ...`. For example: _palisa_ as adjective is "long hard". Avoid using the word "and": Avoid "long hard".
- If possible, provide noun translation for every word. If the word only have sensible translation to adjective or verb, use the gerund form. **Exceptions**:
  - _taso_: Only provide it's adjective and adverb translation.
  - _kepeken_: Treat _kepeken_ exclusively as preposition.
