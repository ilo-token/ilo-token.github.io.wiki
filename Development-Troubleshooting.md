If there are infinite recursion error, these are possible problems:

- **Infinite recursion of parser in `src/parser-lib.ts`, `src/lexer.ts`, or `src/ast-parser.ts`**: Some parser are recursive, some are mutually recursive. Break the infinite recursion by making use of the `lazy` combinator.
- **Parsing many nothing in `src/parser-lib.ts`, `src/lexer.ts`, or `src/ast-parser.ts`**: Considering `many(parser)` or `all(parser)`, if `parser` can parse nothing, then the two constructions will result in infinite recursion. This happens in the derivative combinators as well: `manyAtLeastOnce` and `allAtLeastOnce`
