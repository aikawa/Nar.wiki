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

Comming soon... .
