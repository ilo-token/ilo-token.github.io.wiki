⚠️ Warning: the dictionary is still influx. This document might be outdated.

ilo Token have a dictionary at [`./src/dictionary.ts`](https://github.com/ilo-token/ilo-token.github.io/blob/master/src/dictionary.ts). It is like a typical dictionary but it's made for computers to read. Although it should be fairly human readable. The dictionary defines word to word translation of each word.

The developers of ilo Token welcomes anyone to contribute to the dictionary. jan Koko, one of the developers, felt it is best left to the community. However, this doesn't mean we'll accept your obscure nimisin. We only want to implement what's commonly used.

Here are the guidelines for editing definition list. It should feel like editing a JSON file! In fact, you don't need to learn programming in order to contribute!

## Relationship with lipu Linku

[lipu Linku](https://linku.la/) is a popular open source Toki Pona dictionary. You may use this when making definition. This is what jan Koko used in early development of ilo Token. Some lipu Linku's definitions are up to date, making it a good source for ilo Token. However, notice the word "some" here, other still relies on pu or ku definitions and may not be up to date. lipu Linku still needs more work. If your contributing to ilo Token's dictionary, please contribute to lipu Linku as well!

[lipu Linku uses Crowdin for contribution](https://linku.crowdin.com/nimi-linku).

Do note that ilo Token's dictionary and lipu Linku are very different to each other and built for different reasons: lipu Linku is a regular dictionary meant for humans while ilo Token's dictionary is meant for computers to construct sentences. ilo Token's dictionary and lipu Linku may diverge on some parts.

## Target Vocabulary

We're not going to add more words. Unless it gets added in lipu Linku in "common" category.

The target vocabulary for ilo Token is:

- Words listed in pu.
- Words listed in nimi ku suli.
- Words used in su.
- Words listed in lipu Linku from core to common.

Once words are added, it shall stay there, so words that has been in "common" category but later moved to lower categories shall stay in ilo Token.

## Code Structure

We recommend taking a look at the code first to get a sense of how they are written down. The most relevant pieces of codes are located above. Few helper functions and type definitions are tucked down below, You'll probably don't need to read those.

In the code, you'll see the following declaration:

```ts
export const PARTICLE_DEFINITION = ...
export const SPECIAL_CONTENT_WORD_DEFINITION = ...
export const PREPOSITION_DEFINITION = ...
export const PREVERB_DEFINITION = ...
export const NUMERAL_DEFINITION = ...
export const CONTENT_WORD_DEFINITION = ...
```

`PARTICLE_DEFINITION` defines definition of particles including semi-particles. The parser is responsible for handling particles.

`SPECIAL_CONTENT_WORD_DEFINITION` defines definitions of content word that are considered special cases. The translator is responsible for handling these special cases. We prefer to keep this list as minimal as possible. We hate special cases!

The definitions found in `PARTICLE_DEFINITION` and `SPECIAL_CONTENT_WORD_DEFINITION` aren't actually used much by the translator. These are only used when the user inputs a single word, in which case ilo Token would act like a dictionary.

`PREPOSITION_DEFINITION`, `PREVERB_DEFINITION`, and `NUMERAL_DEFINITION` defines word to word translation for preposition, preverb, and numeral respectively. `PREVERB_DEFINITION` is currently empty as we still figure out how to translate preverbs.

And finally, `CONTENT_WORD_DEFINITION` defines word to word translation of content words which follows a generalized way of translating. We prefer to keep things as general as possible!

Sorry for screaming! This is the convention for defining global constants.

## Adding comments

This is a way to tell computers "just ignore what I've written here". In our code, it is denoted by double slash `//`. Whatever followed by `//` are ignored. This is useful for disabling pieces of codes as well as writing notes meant for contributors instead of computers.

You may find a couple of comments in the code.

## Defining content words

Take a peek inside `CONTENT_WORD_DEFINITION` and you'll see each definition is categorized by which part of speech it is in English

## Defining nouns

Use the function `noun`, `singularNoun` and `pluralNoun` to define noun. With noun, you have to provide singular and plural forms by using parenthesis or slash. Use parenthesis if the plural form is a simple addition of few letters and use slash if it's more than that. Use `singularNoun` or `pluralNoun` if such word doesn't have sensible singular or plural form respectively.

- `noun("plant(s)")` &ndash; noun with simple plural form
- `noun("leaf/leaves")` &ndash; noun with more complicated plural form
- `singularNoun("liquid")` &ndash; noun with no sensible plural form
- `pluralNoun("savings")` &ndash; noun with no sensible singular form

## Defining adjectives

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

## Defining determiners

To ilo Token, determiners and adjectives are different classification. Determiners acts as limiter instead of modifier.

You'll need to specify its classification as well as its grammatical number.

Here's an example: `determiner("few", "quantifier", "plural")`

Here are the classification of determiners:

- `"article"` e.g. "the", "a", and "an"
- `"demonstrative"` e.g. "that balloon"
- `"distributive"` e.g. "every balloon"
- `"interrogative"` e.g. "which balloon"
- `"possessive"` (unused, use the [pronoun definition](#defining-pronouns) instead)
- `"quantifier"` e.g. "few balloon"
- `"relative"` (unused)

Numerals like "5" and "7" are technically part of determiners but don't need to specify those as these are handled separately.

TODO: link for more info

And here are the grammatical number which limits the grammatical number of the noun.

- `"zero"` &ndash; Special case of plural
- `"singular"`
- `"plural"`
- `"both"` &ndash; The noun can be in either form

## Defining verbs

Defining verb is a little complicated. We care about its present, past, past participle, and present participle forms (we call present participle "gerund"). We also care about whether it is transitive or not as well as which preposition it uses if it is transitive.

There are two functions for this: `verb` and `intransitiveVerb`. `verb` is for transitive verbs.

The most basic use of `verb` is like this: `verb("trade(d)", "trading")`. You may use parenthesis or slash much like in [noun](#defining-nouns). This assumes the past participle form is the same as the past form.

If you need to define a different past participle form. You'll have to use more complex definition:

<!-- prettier-ignore-start -->

```ts
verb({
  presentPast: "choose/chose",
  pastParticiple: "chosen",
  gerund: "choosing",
})
```

<!-- prettier-ignore-end -->

You may also use the complex form to define what preposition to use if the original text have an object.

<!-- prettier-ignore-start -->

```ts
verb({
  presentPast: "communicate(d)",
  gerund: "communicating",
  usePreposition: "about",
})
```

<!-- prettier-ignore-end -->

Don't get confused, "communicate" in this case aren't actually transitive in English. But we're considering it as transitive as the original word "toki" can take an object. So we're bending the definition of "transitive"... or let's just say we're just careful with words, we call it `verb`, not `transitiveVerb`.

Defining intransitive verb is very similar to how you define transitive verb, only that you can't define preposition.

<!-- prettier-ignore-start -->

```ts
intransitiveVerb("walk(ed)", "walking")
// or
intransitiveVerb({
  presentPast: "fly/flew",
  pastParticiple: "flown",
  gerund: "flying",
})
```

<!-- prettier-ignore-end -->

## Defining phrases

Sometimes, words translates into phrases. We have these functions for that!

- `adjectiveNounPhrase`
- `adverbAdjectivePhrase`
- `compoundAdjective`
- `verbObjectPhrase`

TODO more

## Defining pronouns

`CONTENT_WORD_DEFINITION` will only accept personal pronouns and indefinite pronouns. If the pronoun is a determiner, then use [`determiner`](#defining-determiners) instead, unless it is a possessive personal pronoun. Other kinds of pronouns shall be considered special case.

This is how we defined personal pronouns.

<!-- prettier-ignore-start -->

```ts
personalPronoun({
  singularSubject: "I",
  singularObject: "me",
  singularPossessive: "my",
  pluralSubject: "we",
  pluralObject: "us",
  pluralPossessive: "our",
})
```

<!-- prettier-ignore-end -->

If we look at sina, some are left out. This is because "you" have no singular form. We only consider the grammatical number and not the semantic number.

<!-- prettier-ignore-start -->

```ts
personalPronoun({
  pluralSubject: "you",
  pluralObject: "you",
  pluralPossessive: "your",
})
```

<!-- prettier-ignore-end -->

For defining indefinite pronouns. We do have another function: `indefinitePronoun`. It's very simple to use: just `indefinitePronoun("everything")`

## Other definition - Adverbs and interjections

Defining adverbs and interjections is as easy as it gets: `adverb("nicely")`; `interjection("hello")`.

## Ordering of definitions

TODO

## Avoiding duplicates

ilo Token automatically expands the dictionary:

- ilo Token will use gerund forms of verb to expand noun and adjective definitions. The verb "listen" will also be used as noun "listening" as well as adjective such as in "listening tool".
- ilo Token will take transitive verbs, take its past participle tense form, and expand the adjective definition. The verb "hunt" will also be used as an adjective such as in "hunted animal".
- ilo Token will use nouns and suffix it with "-like" and "-related" to expand adjective definition. The noun "bird" will also be used as an adjective "bird-like" or "bird-related"

TODO

## Avoiding ambiguous definitions

TODO
