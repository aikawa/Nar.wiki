## Nar.Parsers

### Basic concrete parsers

| Function                                    | Desctiption                                                        |
|:--------------------------------------------|:-------------------------------------------------------------------|
| Parser<E, E> Satisfy<E>(Func<E, bool> test) | Create a parser that consumes an element that satisfies the `test` |
| Parser<E, E> Any<E>()                       | Sugar syntax for `Satisfy<E>(_ => true)`                           |
| Parser<E, T> Empty<E, T>(T value)           | Always succeeds without consuming elements in the source.          |
| Parser<E, T> StartOfSource<E, T>(T value)   | Succeeds if and only if the position is the start of the source.   |
| Parser<E, T> EndOfSource<E, T>(T value)     | Succeeds if and only if the position is the end of the source.     |


### Basic parser combinators

| Function                                                                                                 | Desctiption                                                                                                               |
|:---------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
| Parser<E, R> Cat<E, T, U, R>(Parser<E, T> p0, Parser<E, U> p1, Func<T, U, R> combiner)                   | Concatenation of `p0`, and `p1`. The result is created with the results of them by `combiner`                             |
| Parser<E, (T, U)> Cat<E, T, U>(Parser<E, T> p0, Parser<E, U> p1)                                         | Sugar syntax for `Cat(p0, p1, (t, u) => (t, u))`                                                                          |
| Parser<E, T> Alt<E, T>(Parser<E, T> p0, Parser<E, T> p1)                                                 | Alternation of `p0`, and `p1`. Try `p0` first, if it failed, then try `p1`                                                |
| Parser<E, T> Optional<E, T>(Parser<E, T> p, T defaultValue)                                              | Sugar syntax for `p.Alt(Empty<E, T>(defaultValue))`.                                                                      |
| Parser<E, R> Repeat<E, T, A, R>(Parser<E, T> p, Collector<T, A, R> collector, int min = 0, int max = -1) | Repetition of `p`. Expects to succeed at least `min`-times, at most `max`-times. Negative integer for max means infinity. |
| Parser<E, R> ZeroOrMore<E, T, A, R>(Parser<E, T> p, Collector<T, A, R> collector)                        | Sugar syntax for `Repeat(p, collector, 0, -1)`                                                                            |
| Parser<E, R> OneOrMore<E, T, A, R>(Parser<E, T> p, Collector<T, A, R> collector)                         | Sugar syntax for `Repeat(p, collector, 1, -1)`                                                                            |

### Lookahead

| Function                                                                                                 | Desctiption                                                                  |
|:---------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------|
| Parser<E, T> And<E, T>(Parser<E, T> p)                                                                   | Positive lookahead. Consumes no element in source whether successful or not. |
| Parser<E, T> Not<E, T, __>(Parser<E, __> p, T value)                                                     | Negative lookahead. Consumes no element in source whether successful or not. |

### Functional parsers

| Function                                                                                                 | Desctiption                                                                  |
|:---------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------|
| Parser<E, T> Lazy<E, T>(Func<Parser<E, T>> p)                                                            | Lazy evaluation.                                                             |
| Parser<E, R> Map<E, T, R>(Parser<E, T> p, Func<T, R> mapper)                                             | Convert the result value with the function `mapper`.                         |
| Parser<E, R> Bind<E, T, R>(Parser<E, T> p, Func<IParseResult<T>, Parser<E, R>> binder)                   | Try p, and concatenate the parser `binder(result_of_p)`.                     |

### Typical structures

See also [Tutorial 02 Frequently occurring structures](https://github.com/aikawa/Nar/wiki/Tutorial---02---Frequently-occurring-structures).

| Function                                                                                                                                                           | Desctiption                                                                                             |
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------|
| Parser<E, R> Delimited<E, T, D, U, A, R>(Parser<E, T> value, Parser<E, D> delimiter, Func<D, T, U> delimiterAndValue, Func<T, Collector<U, A, R>> headToCollector) | Create a parser that matches an ABNF: `value *(delimiter value)`.                                       |
| Parser<E, R> Delimited<E, T, A, R, __>(Parser<E, T> value, Parser<E, __> delimiter, Collector<T, A, R> collector)                                                  | Sugar syntax for `Delimited(value, delimiter, (_, val) => val, collector.Accept)`.  Since version 1.0.1 |
| Parser<E, T> Recursive<E, T>(Func<Parser<E, T>, Parser<E, T>> f)                                                                                                   | Create a parser for self-recursive structure.                                                           |

### Hooking events

| Function                                                                                                 | Desctiption                                                                                                                |
|:---------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------|
| Parser<E, T> Before<E, T>(Parser<E, T> p, Action<int> action)                                            | Call the `action` before try to parse. Arguments for `action` is the position to parse.                                    |
| Parser<E, T> OnSuccess<E, T>(Parser<E, T> p, Action<int, IParseResult<T>> action)                        | Call the `action` after the sucess of parsing. Arguments for `action` is the position to parse, and the result of parsing. |
| Parser<E, T> OnFailure<E, T>(Parser<E, T> p, Action<int> action)                                         | Call the `action` after the failure of parsing. Arguments for `action` is the position to parse.                           |
| Parser<E, T> Packrat<E, T>(Parser<E, T> p)                                                               | Create a parser for packrat parsing. The parser caches the results. For single-use.                                        |
