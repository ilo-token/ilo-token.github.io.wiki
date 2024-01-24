The word for word translation list can be found in `src/definition.ts`. Here are guidelines for defining the translations

- For translation, use new Linku definition if available, otherwise use ku data, otherwise use old Linku definition.
  - TODO links
- Try to use words with broad meaning.
- If one word is a subset of another word, meaning the one covers the meaning of another word, then remove the subset word.
- If possible, provide noun translation for every word. If the word only have sensible translation to adjective or verb, use the gerund form. **Exceptions**:
  - _taso_: Only provide it's adjective and adverb translation.
  - _kepeken_: Treat _kepeken_ exclusively as preposition.
- For noun translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ... <noun>`. For example: _palisa_ is "long hard thing". Avoid using the word "and": Avoid "long and hard thing".
- For adjective translation, it's fine to use multiple words in this form: `<adjective1> <adjective2> ...`. For example: _palisa_ as adjective is "long hard". Avoid using the word "and": Avoid "long hard".
