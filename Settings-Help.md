## Use telo misikeke error messages

Default setting: unchecked.

ilo Token's own error messages are terrible and needs working, and so we borrowed functionality from [telo misikeke](https://telo-misikeke.gitlab.io/). telo misikeke is an external tool for automatic spelling and grammar checking of Toki Pona texts. When this setting is turned on, ilo Token will use telo misikeke for error messages instead if possible.

## Randomize output order

Default setting: unchecked.

Exactly what it says. When turned on, ilo Token will randomize output order.

## Multiline input

Default setting: unchecked.

This enables users to insert newline in the text box by pressing `Enter` with `Ctrl + Enter` for translation. ilo Token will always recognize multiline text regardless of this setting. One can always use `Shift + Enter` to insert newline.

## Singular and plural forms / Verb tenses

Default setting: Show all.

ilo Token will by default display many different conjugations if possible. For nouns, these are singular and plural forms. For verbs, these are simple past, simple present, and simple future. This may clutter the output so alternative options exists:

- Condensed &ndash; This will condense different conjugations using parentheses or slashes like this: "food(s)", "leaf/leaves".
- Show singular only / Show present only &ndash; This will only display singular form or present tense if possible.

## Allow X ala X partial parsing

Default setting: unchecked.

This allows X ala X constructions to be parsed as series of modifiers e.g. "pona ala pona" will be translated as "nicely not good" along with its usual translation "good or not good?". Such interpretation is rare but possible.

## Allow separate repeated modifiers

Default setting: unchecked.

This is different from reduplication. To ilo Token, in "pona mute mute", "mute mute" counts as a single element, a reduplication, and will simply be translated as a reduplication in English like "very very good".

If this setting is enabled, repeated modifier can be considered separate so "pona mute mute" can be translated as "many 20 positive qualities". Although this specific translation is filtered out out due to different reason.

## Use hardcoded "anu la" translation

Default setting: unchecked.

This will disable hardcoded "anu la" translation in case you want to define "anu" as content word using the custom dictionary.
