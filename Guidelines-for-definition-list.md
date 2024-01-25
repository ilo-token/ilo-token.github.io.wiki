The word for word definition list can be found in `src/definition.ts`. Here are guidelines for making definitions:

- Remember these are used to construct sentences: Use a single word if possible, although it may span multiple words
- Use [the Latest Linku definitions](https://github.com/lipu-linku/sona/blob/main/words/translations/eng/definitions.toml) (Some are just old definitions but it should be fine). Make use of Git history to see which words are updated.
- Try to use words with broad meaning.
- If one word is a subset of another word, meaning the word is covered by the meaning of another word, then remove the subset word.
  - Consider the vibes as well: "Fuzzy creature" technically covers "beast" but "fuzzy creature" doesn't have the monstrous vibes like "beast".
- For noun translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ... <noun>`. For example: _palisa_ is "long hard thing". Avoid using the word "and": Avoid "long and hard thing".
- For adjective translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ...` or `<adverb> <adjective>`. For example: _palisa_ as adjective is "long hard". Avoid using the word "and": Avoid "long and hard".
- If possible, provide noun translation for every word. If the word only have sensible translation to adjective or verb, use the gerund form. **Exceptions**:
  - _taso_: Only provide it's adjective and adverb translation.
  - _kepeken_: Treat _kepeken_ exclusively as preposition.
