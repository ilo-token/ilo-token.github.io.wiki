## Why did you make ilo Token?

jan Koko loved the idea of automated Toki Pona analysis or parsers that takes account of many possible grammatical
interpretation of the input Toki Pona texts. That "tawa" could be a preposition or a modifier, such tool will output
both. Then another idea clicked: a translator that also takes account of its many possible _semantic_ interpretation.
Now we're dealing with the meaning of the word itself, that "sike" could mean a circle or a cycle. jan Koko loved this
idea that they have to build it.

## Why can't it translate from English to Toki Pona?

The scope of rule-based translation from Toki Pona to English is smaller. Parsing Toki Pona is easier, and we can use a
subset of English as the translation target. Going the other way have larger scope. The grammar and vocabulary of
English is very huge and inconsistent. Not to say this is impossible, there are natural language processing or NLP tools
to make this easy, but it is definitely harder.

By "smaller" and "easier" we don't mean it is trivial. ilo Token itself have thousands lines of codes. It just means it
is easier than translating the other way around.

jan Koko personally think instead of rule-based approach, using machine learning would be preferable for English (or any
language) to Toki Pona machine translation. That is, if there's enough data set available. Otherwise, the translation
would be inaccurate. There isn't much data set available in Toki Pona because the language is still
young. [There are already existing machine learning translators nonetheless][machine learning translators].

## Why not use AI/machine learning/neural networks

When using machine learning, we need huge amount of data set, like a lot. Otherwise, the translation would be very
inaccurate. There isn't much data set in Toki Pona because the language is still
young. [There are already existing machine learning translators nonetheless][machine learning translators].

For the time being, making use of traditional programming to parse the patterns and constructions of the text is
preferable.

## Why not translate multiple sentences?

The translator is limited to translating at most 2 sentences. There are two reasons:

1. The translator considers many ways the original Toki Pona text could be interpreted and outputs multiple results. If
   it accepts multiple sentences, the output would grow exponentially as there are many sentences.
2. When the original Toki Pona text spans multiple sentences, it's important to take note of context between sentences,
   which the translator cannot do. This is the main reason we disallow it.

By allowing 2 sentences, we could translate sentences that uses "ni:", we could also translate sentences in form "X o,
Y" which are technically 2 sentences according to ilo Token.

[machine learning translators]: https://sona.pona.la/wiki/Machine_translation#Machine_learning

## Why is it called "ilo Token"

"Token" is derived from the ISO codes of Toki Pona and English: "tok" and "en". "Token" also happens to be a jargon in
parsing, which is fitting.

## Why is the logo like that?

![ilo Token logo](https://raw.githubusercontent.com/ilo-token/ilo-token.github.io/master/dist/images/192.png)

It is a simplified representation of a flowchart. ilo Token's processes can be described with a bunch of flowcharts.
This highlights ilo Token is rule-based as opposed to using machine learning.

## Why not translate compounds as one word?

This could lead to encouraging [lexicalization](https://sona.pona.la/wiki/Lexicalization). However, this can still be
added as an optional feature with disclaimers. I believe learners shouldn't be deprived of information but be warned
when necessary. Another reason this isn't implemented yet is this requires a lot of effort to be developed. However,
it's under consideration.

## Why it doesn't understand X?

Marginal words are not implemented due to following reason:

- We want to capture how the word is used, not just how the coiner intended it to be.
- Marginal words tend to be experimental.

For marginal grammatical words and features. This is a lot more difficult to implement than semantic words. It's not
worth doing when it's for few people.

I don't believe ilo Token should be a place for experimentation. Just implementing and maintaining core words is already
difficult enough.
