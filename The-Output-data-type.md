The [`src/output.md`](https://github.com/neverRare/toki-pona-translator/blob/master/src/output.ts) exposes `Output` class. It represents all possible interpretation (or output) of such methods such as parsing, translation, and more. It uses array to represent it all. It also encodes error as a property. Error data types in JavaScript are often thrown but here, it is used as a typical data.

We need this to handle vague constructions of Toki Pona. Since many things in Toki Pona could mean many things.

```ts
class Output<T> {
    output: Array<T>;
    error: null | OutputError;

    ...
}
```

An output is considered to have an error when the array is empty (Empty outputs are also used for initialization). The error property must be supplied if and only if the array is empty. Although this isn't a strict requirement.

## `ParserOutput`

The [`src/parser.md`](https://github.com/neverRare/toki-pona-translator/blob/master/src/parser.ts) builds `ParserOutput` on top of `Output`. ParserOutput is simply an Output whose value is `{ value: T; rest: string }`, this represents a single parsing output. For more info, check out [parser](How-the-parser-works).

```ts
type ValueRest<T> = { value: T; rest: string };
type ParserOutput<T> = Output<ValueRest<T>>;
```

## Methods

The Output class only exposes 4 methods: `constructor`, `isError`, `map`, `flatMap`, and `concat`. `constructor` is used for constructing outputs (duh). `isError` is used for checking whether it is an error (also duh).

### `map` and `flatMap`

With the virtue of functional programming, these are the only three methods used for manipulating outputs. The other one is `concat` which will be explained later.

```ts
class Output<T> {
    ...

    map<U>(mapper: (value: T) => U): Output<U> { ... }
    flatMap<U>(mapper: (value: T) => Output<U>): Output<U> { ... }
}
```

These two methods are very similar to the array methods of the same name.

TODO

<!-- Because of this, `map` doesn't guarantee that the resulting output will have the same length. But eh, not a big deal. -->

### `concat`

TODO

## Special `OutputError` type

Since the `map` method can accept thrown errors, it might accept errors not meant for Output. To remedy this, Output have its own Error type `OutputError`. If `map` have received `OutputError`, it will be properly handled, otherwise, it will be ignored and rethrown.
