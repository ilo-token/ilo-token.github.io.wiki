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
- Words listed in lipu Linku from core to common. If such words get removed, we're not going to remove it from ilo Token once it is added.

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

TODO example

## Defining adjective

TODO

## Defining quantifier and numerals

TODO

## Defining verb

TODO

## Defining phrases

TODO

## Other definition - Interjection and personal pronouns

TODO

## Avoiding duplicates

TODO
