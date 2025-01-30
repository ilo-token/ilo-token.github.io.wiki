The translator can't do the following:

- Translate English into Toki Pona. [Here's why](FAQ#why-cant-it-translate-from-english-to-toki-pona).
- Translate compounds as a whole such as translating "tomo tawa" into "vehicle". [Here's why](FAQ#why-not-translate-compounds-as-one-word).
- Translate Tokiponized proper words into Untokiponized words such as translating "Manka" into "Minecraft".
- Infer original names from cartouches with su-style abbreviation.
- Translate every possible translation of the text: There can be valid interpretation that ilo Token doesn't cover.

The following are unrecognized by the translator. ✏️ means it is a limitation due to being work in progress and it will be lifted soon.

<!-- Don't over-complicate, remove the obvious "no one will do this" limitations as well as nonstandard nasin's -->

- ✏️ Whole sentences, the translator can only translate phrases
- ✏️ "X ala X" constructions
- ✏️ "taso" or "kin" as sentence starting particle
- ✏️ "nanpa X la"
- ✏️ "anu la" or just "anu" then a full sentence
- Multiple sentences (At most 2 sentences are allowed) [Here's why](FAQ#why-not-translate-multiple-sentences)
- Multiline text
- Long text (>500)
- Words outside of pu, ku suli, and su
- Non-widespread Toki Pona additions or "nasin"
- Quotation
- Preverb with modifiers other than "ala"
- Preposition with modifiers other than "ala"
- Clause\* with both "li" and "o"
- "kepeken" as headword or modifier
- "taso" or "kin" as headword (it can be used as modifier)
- "anu" as content word
- Multiple "pi"

There are even more pedantic limitations listed in the source code: [`src/filter.ts`](https://github.com/ilo-token/ilo-token.github.io/blob/master/src/filter.ts). Some of the limitations might be lifted later.

\*Clause refers to the whole sentence or part of sentence found before and after the "la" particle.

## Disclaimer

ilo Token is not authoritative. The accuracy of translations must always be questioned. Errors doesn't mean the Toki Pona text is invalid. The output translations aren't exhaustive: There can be valid interpretation that ilo Token doesn't cover.

<!--
## Recognized Comma Placement

Commas in following placements are recognized by the translator. If placed elsewhere, the translator will ouput an error.

- In place of period
- Before "en"
- Before "li"
- After "o" vocative like in "jan Koko o, mi wile moku" (This is technically considered 2 sentences); Without comma, it'll be treated as imperative sentence
- Before "o" imperative predicate like in "jan Koko o pona, o musi"
- Before "e"
- Before "anu"
- Before prepositions
- Before or after "la"
- After "taso"
-->
