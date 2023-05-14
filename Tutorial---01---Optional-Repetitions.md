# Tutorial - 01 - Optional/Repetitions

In parser combinators, optional or repetitively applied elements are often required.  
For instance, when describing numerical values, signs may be optional and fractional or integer parts may be omitted.  
And, of course, numerical values are represented by a repetition of digits.

# Optional

Let's look at optional combinator in Nar.  
`Nar.Parsers.Optional`, or `Nar.ParserExtensions.Optional` works.

```C#
using Nar;
using static Nar.Parsers;
using static Nar.StringParsers;

// Create a parser that can consume '+', or '-'
// Nar.StringParsers.OneOf("+-") is a sugar syntax for
// Is('+').Alt(Is('-'))
Parser<char, char> sign = OneOf("+-");

// Create a optional parser.
// The second argument '?' means default value.
Parser<char, char> optionalSign = Optional(sign, '?');


// Try to parse "-42.85" => will succeed
IParseResult<char> result0 = optionalSign("-42.85");

if(result0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result0.Consumed} characters.");// parser consumed 1 characters.
  Console.WriteLine($"parser result value = [{result0.Value}].");// parser result value = [-].
  // The parser sign succeeds. So consume a character.
}

// Try to parse "42.85" => will succeed
IParseResult<char> result1 = optionalSign("42.85");

if(result1.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result1.Consumed} characters.");// parser consumed 0 characters.
  Console.WriteLine($"parser result value = [{result1.Value}].");// parser result value = [?].
  // The parser sign fails. So consume no character, but optionalSign succeeds.
  // And the result value is what set default, '?'.
}
```

# Repetition

Let's look at optional combinator in Nar.  
`Nar.Parsers.Repeat`, or `Nar.ParserExtensions.Repeat` works.  
And there are sugar syntaxes `ZeroOrMore`, and `OneOrMore`.

```C#
using Nar;
using static Nar.Parsers;
using static Nar.Collectors;
using static Nar.StringParsers;

// Create a parser that can consume any digit.
// Nar.StringParsers.InRange("+-") is a sugar syntax for
// Is('0').Alt(Is('1')).Alt(Is('2')) /* .... */ .Alt(Is('9'))
Parser<char, char> digit = InRange('0', '9');

// Create a repetition parser.
// Repeat(parser, collector, minimum_repetition_count, maximum_repetition_count) creates.
// Nar.Collectors.Stringify() is a collector that aggregate characters into a string.
Parser<char, string> digits = Repeat(digit, Stringify(), 3, 5);


// Try to parse "428" => will succeed
IParseResult<string> result0 = digits("428");

if(result0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result0.Consumed} characters.");// parser consumed 3 characters.
  Console.WriteLine($"parser result value = [{result0.Value}].");// parser result value = [428].
  // The parser digits succeeds with consuming three characters.
}

// Try to parse "4287531" => will succeed
IParseResult<string> result1 = digits("4287531");

if(result1.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result1.Consumed} characters.");// parser consumed 5 characters.
  Console.WriteLine($"parser result value = [{result1.Value}].");// parser result value = [42875].
  // The parser digits succeeds. The parser `digits` consumes up to five characters at most.
}

// Try to parse "42" => will fail, because the parser `digits` requires at least three digits.
IParseResult<string> result2 = digits("42");

if( ! result2.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"result.consumed = {result2.Consumed}.");// result.consumed = -1.
}
```

If you need digits repeated 4 or more times:

```
Parser<char, string> digits = Repeat(digit, Stringify(), 4, -1);
```

The last argument `-1` means that the parser can be applied infinitely.
And this `-1` is optional. So you can write as:

```
Parser<char, string> digits = Repeat(digit, Stringify(), 4);
```

There are `Collector`s in Nar.Collectors.

- Joining(string delimiter, string prefix, string suffix)
- ToList()
- ToSet()
- ToDictionary(Func<T, K> keyExtractor, Func<T, V> valueExtractor)
- Discarding()

and so on.
