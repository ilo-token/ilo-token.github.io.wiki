ilo Token have a dictionary at `./src/dictionary.ts`. It is like a typical dictionary but it's made for computers to read. Although it should be human readable. The dictionary defines word to word translation of each word.

The developers of ilo Token welcomes anyone to contribute to the dictionary. jan Koko, one of the developers, felt it is best left to the community. However, this doesn't mean we'll accept your obscure nimisin. We only want to implement what's commonly used.

Here are the guidelines for editing definition list. It should feel like editing a JSON file! In fact, you don't need to learn programming in order to contribute!

Oh, and one more thing, please contribute to lipu Linku as well!

## Target Vocabulary

We're not going to add more words. Unless it gets added in lipu Linku in "common" category.

The target vocabulary for ilo Token is:

- Words listed in pu.
- Words listed in nimi ku suli.
- Words used in su.
- Words listed in lipu Linku from core to common. If such words get removed, we're not going to remove it from ilo Token once it is added unless the word becomes too difficult to maintain.

## Code Structure

We recommend taking a look at the code first to get a sense of how they are written down. The most relevant pieces of codes are located above. Few helper functions and type definitions are tucked down below, You'll probably don't need those.

In the code, you'll see the following declaration:

```ts
export const PARTICLES = ...
export const SPECIAL_CONTENT_WORD = ...
export const PREPOSITION_DEFINITION = ...
export const PREVERB_DEFINITION = ...
export const CONTENT_WORD_DEFINITION = ...
```

`PARTICLE` defines a list of all particles including semi-particles. The grammatical functions of these particles are defined in the parser.

`SPECIAL_CONTENT_WORD` defines a list of content words that have special cases for translating. The special cases are handled within the translator. We prefer to keep this list as minimal as possible. We hate special cases!

`PREPOSITION_DEFINITION` and `PREVERB_DEFINITION` defines word to word translation for preposition and preverb respectively.

And finally, `CONTENT_WORD_DEFINITION` defines word to word translation of content words which follows a generalized way of translating. We prefer to keep things as general as possible! You may notice `SPECIAL_CONTENT_WORD` and `CONTENT_WORD_DEFINITION` have some overlap. A word being in `SPECIAL_CONTENT_WORD` simply means it have additional special case for translating.

Sorry for screaming! This is the convention for defining global constants.

## Adding comments

This is a way to tell computers "just ignore what I've written here". In our code, it is denoted by double slash `//`. This is useful for disabling pieces of codes as well as writing notes meant for contributors instead of computers.

You may find a couple of comments in the code.

## Defining content words

Take a peek inside `CONTENT_WORD_DEFINITION` and you'll see each definition is categorized by which part of speech it is in English

## Defining noun

Use the function `noun`, `singularNoun` and `pluralNoun` to define noun. With noun, you have to provide singular and plural forms by using parenthesis or slash. Use parenthesis if the plural form is a simple addition of few letters and use slash if it's more than that. Use `singularNoun` or `pluralNoun` if such word doesn't have sensible singular or plural form respectively.

- `noun("plant(s)")` &ndash; noun with simple plural form
- `noun("leaf/leaves")` &ndash; noun with more complicated plural form
- `singularNoun("liquid")` &ndash; noun with no sensible plural form
- `pluralNoun("savings")` &ndash; noun with no sensible singular form

## Defining adjective

Use the `adjective` function to define adjective. You'll need to classify what kind of adjective it is which is needed for reordering chains of adjectives. [Apparently, it's "Big Red Balloon" and not "Red Big Balloon"](https://youtu.be/mTm1tJYr5_M)

Here's an example: `adjective("good", "opinion")`

Here are the classification for adjectives. **These are not final and are subject to change.** [These are based on the list found on Wikipedia.](https://en.wikipedia.org/wiki/Adjective#Order)

- `"opinion"`
- `"size"`
- `"physical quality"` &ndash; Particularly a visible quality e.g. flat, circular
- `"age"`
- `"color"`
- `"origin"` &ndash; Where it comes from e.g. "land animal" or where it is located e.g. "nearby object"
- `"material"` &ndash; Including the property of the material e.g. "hard object"
- `"qualifier"` &ndash; Particularly a modifier of compound nouns e.g. "transgender person"

TODO - guidelines for disambiguating the classification of adjective

## Defining quantifier and numerals

To ilo Token, quantifiers, numerals, and adjectives are all different classification. Quantifiers and numerals are part of determiner which is distinct from adjectives. TODO more explanation

Quantifiers and numerals are related but have fundamental difference, quantifiers defines a general description for amount e.g. "many" and "no". numerals defines the exact amount e.g. 100, 20, 5.

Here are some examples: `quantifier("many")` `numeral(20)`. Notice that the numeral function doesn't need quotation marks.

## Defining verb

Use the functions `verb` and `intransitiveVerb`. There are two kinds of verbs, transitive and intransitive. TODO more explanation.

The two function function is very similar. Much like the `noun` function, these two accepts verb either with parenthesis or slash to define present and past form. If the present and past form are the same, just write the word without parenthesis or slash. Additionally, you'll need to define the gerund form of the verb at the separate field.

- `verb("summon(ed)", "summoning")`
- `intransitiveVerb("arrive(d)", "arriving")`

For the `verb` function, if preposition is needed for object, you can supply it in the function:

- `verb("look(ed)", "looking", "at")`

TODO

## Defining phrases

TODO

## Other definition - Adverbs, interjections and personal pronouns

TODO

## Avoiding duplicates

ilo Token automatically expands the dictionary:

- ilo Token will use gerund forms of verb to expand noun and adjective definitions. The verb "listen" will also be used as noun "listening" as well as adjective such as in "listening tool".
- ilo Token will take transitive verbs, take its past tense form, and expand the adjective definition. The verb "hunt" will also be used as an adjective such as in "hunted animal".
- ilo Token will use nouns and suffix it with "-like" and "-related" to expand adjective definition. The noun "bird" will also be used as an adjective "bird-like" or "bird-related"

TODO
