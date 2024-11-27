## Use telo misikeke error messages

ilo Token's own error messages are terrible and needs working, and so we borrowed functionality from [telo misikeke](https://telo-misikeke.gitlab.io/). telo misikeke is an external tool for automatic spelling and grammar checking of toki pona texts. When this setting is turned on, ilo Token will use telo misikeke for error messages instead if possible.

## Randomize output order

Exactly what it says. When turned on, ilo Token will randomize output order.

## Singular and plural forms

ilo Token will by default display both singular and plural forms of nouns if possible. This may clutter the output so alternative options exists:

- Condensed &ndash; This will condense singular and plural form using parentheses or slashes like this: "food(s)", "leaf/leaves".
- Show singular only &ndash; This will only display singular forms if possible.

## Verb tenses

This setting is similar to previous setting but this applies to verbs and its tenses. By default, ilo Token will display simple past, simple present, and simple future tenses of verb. This could make the output a bit messy so you may choose different options:

- Condensed &ndash; This will condense past, present, and future tenses of the verb into one using parentheses or slashes.
- Show present only &ndash; This will only display present tense if possible.

<!--
## Allow partial parsing of X ala X constructions

This allows X ala X constructions to be parsed as series of modifiers e.g. "pona ala pona" will be translated as "nicely not good" along with its usual translation "is good?". Such interpretation is rare but possible.
-->

<!--
## Recognize "anu" as content word

Some people use "anu" as a content word meaning "choose". When turned on, ilo Token will recognize this.
-->

<!--
## Allow separate repeated modifier

This is different from reduplication. To ilo Token, in "pona mute mute", "mute mute" counts as a single element, a reduplication, and will simply be translated as a reduplication in English like "very very good".

If this setting is enabled, repeated modifier can be considered separate so "pona mute mute" can be translated as "many 20 positive qualities". Although this specific translation is filtered out out due to different reason. It is rare to separate repeated modifiers as opposed to considering it as reduplication but it is possible.
-->
