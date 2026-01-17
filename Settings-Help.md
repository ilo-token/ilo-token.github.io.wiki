## Randomize output order

Default setting: unchecked.

Exactly what it says. When turned on, ilo Token will randomize output order.

## Multiline input

Default setting: unchecked.

This enables users to insert newline in the text box by pressing `Enter`.
`Ctrl + Enter` is then used to execute translation. ilo Token will always
recognize multiline text regardless of this setting. One can always use
`Shift + Enter` to insert newline.

This is primarily intended for multiline UCSUR input which may only span few
characters. ilo Token will never recognize multiple sentences or long texts.

## Singular and plural forms / Verb tenses

Default setting: Show all.

ilo Token will by default display many different inflections if possible. For
nouns, these are singular and plural forms. For verbs, these are simple past,
simple present, and simple future. This may clutter the output so alternative
options exists:

- Condensed &ndash; This will condense different inflections using parentheses
  or slashes like this: "food(s)", " leaf/leaves".
- Show singular only / Show present only &ndash; This will only display singular
  form or present tense if possible.

## Allow X ala X partial parsing

Default setting: unchecked.

This allows X ala X constructions to be parsed as series of modifiers e.g. "pona
ala pona" will be translated as "nicely not good" along with its usual
translation "good or not good?". Such interpretation is rare but possible.
