# Create a parser comsumes a symbol

Let's create and use a parser that consumes only one symbol.

```C#
using Nar;
using static Nar.StringParsers;

// Create a parser that consumes the character 'a'.
// Nar.StringParsers.Is(char) creates a parser that consumes the single character.
Parser<char, char> a = Is('a');

// Try to parse "abc" => will succeed
IParseResult<char> result0 = a("abc");

if(result0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result0.Consumed} characters.");// parser consumed 1 characters.
  Console.WriteLine($"parser result value = [{result0.Value}].");// parser result value = [a].
  // The parser successfully consumed one character,
  // so result0.Consumed returns the value of 1, which is the number of characters consumed.
  // Additionally, result1.Value returns the result of the parse, which is the character 'a'.
}

// Try to parse "bca" => will fail
IParseResult<char> result1 = a("bca");

if( ! result1.IsOk) {
  Console.WriteLine($"Failed to parse!");
  Console.WriteLine($"consumed = {result1.Consumed}.");// consumed = -1.
  // If failure, result1.Consumed returns a negative integer.
  // result1.Value throws NotSupportedException, since parsing failed.
}
```

# Basic combinators

Naive parser combinators have following operations:

- Concatenation
- Alternation

## Concatenation

First, let's look at concatenation in Nar.
`Nar.Parsers.Cat`, or `Nar.ParsersExtensions.Cat` works.

```C#
using Nar;
using static Nar.StringParsers;

// Create parsers that consumes the character 'a', 'b', or 'c'.
Parser<char, char> a = Is('a');
Parser<char, char> b = Is('b');
Parser<char, char> c = Is('c');

// Function to concatenate two characters into a string.
Func<char, char, string> chs2s = (ch0, ch1) => new string(new char[] { ch0, ch1 });
// Concatenate parsers `a`, and `b`. Their result values are combined into a single string using chs2s.
Parser<char, string> ab = a.Cat(b, chs2s);

// Function to concatenate a string and a character.
Func<string, char, string> strPlusCh = (str, ch) => str + ch;
// Concatenate parsers `ab`, and `c`. Their result values are combined into a single string using strPlusCh.
Parser<char, string> abc = ab.Cat(c, strPlusCh);

// Try to parse "abc" => will succeed
IParseResult<string> result = abc("abc");

if(result.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result.Consumed} characters.");// parser consumed 3 characters.
  Console.WriteLine($"parser result value = [{result.Value}].");// parser result value = [abc].
  // The parser successfully consumed one character,
  // so result.Consumed returns the value of 3, which is the number of characters consumed.
  // Additionally, result.Value returns the result of the parse, which is the string "sbc".
}
```

In this case, you can also create the parser `abc` in the following way:

```C#
// Create a parser that consumes the string "abc".
// Nar.StringParsers.Is(string) creates a parser that consumes the string.
// This is a shorthand for Is(char).Cat(Is(char), f).Cat(Is(char), f)...
Parser<char, string> abc = Is("abc");
```

## Alternation

Next, let's look at alternation in Nar.
`Nar.Parsers.Alt`, or `Nar.ParsersExtensions.Alt` works.

```C#
using Nar;
using static Nar.StringParsers;

// Create parsers that consumes the string "abc", or "bca".
Parser<char, string> abc = Is("abc");
Parser<char, string> bca = Is("bca");

// Create a parser that can consume "abc", or "bca"
Parser<char, string> parser = abc.Alt(bca);

// Try to parse "abc" => will succeed
IParseResult<string> result0 = parser("abc");

if(result0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result0.Consumed} characters.");// parser consumed 3 characters.
  Console.WriteLine($"parser result value = [{result0.Value}].");// parser result value = [abc].
}

// Try to parse "bca" => will succeed
IParseResult<string> result1 = parser("bca");

if(result1.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result1.Consumed} characters.");// parser consumed 3 characters.
  Console.WriteLine($"parser result value = [{result1.Value}].");// parser result value = [bca].
}
```