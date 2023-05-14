When parsing text, it's common to encounter repeating data separated by
specific characters, as well as nested, self-referential structures.  
Here we will look into how to handle these.

# Repeating with delimiters

There is functions to create a parser of this kind, `Nar.Parsers.Delimited`, or `Nar.ParserExtensions.DelimitedBy`.

Let's try to parse a comma-separated string as an example.

```C#
using Nar;
using static Nar.Collectors;
using static Nar.Parsers;
using static Nar.StringParsers;

// Create a parser for digits.
Parser<char, string> digits = InRange('0', '9').OneOrMore(Stringify());

// Create a parser for a comma.
Parser<char, char> comma = Is(',');

// Get only value from (comma, value).
Func<char, string, string> delimiterAndValue = (_, value) => value;

// Create a parser for simple csv.
// Collect the values into a List<string>.
Parser<char, List<string>> csv = Delimited(digits, comma, delimiterAndValue, ToList<string>().Accept);

// Try to parse "428" => will succeed
IParseResult<List<string>> result0 = csv("428");

if(result0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result0.Consumed} characters.");// parser consumed 3 characters.
  Console.WriteLine($"parser result value = [{string.Join(", ", result0.Value)}].");// parser result value = [428].
  // The parser digits succeeds with consuming three characters.
}

// Try to parse "428,753,1" => will succeed
IParseResult<List<string>> result1 = csv("428,753,1");

if(result1.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result1.Consumed} characters.");// parser consumed 9 characters.
  Console.WriteLine($"parser result value = [{string.Join(", ", result1.Value)}].");// parser result value = [428, 753, 1].
  // The parser digits succeeds. The parser `digits` consumes up to five characters at most.
}

// Try to parse "abc" => will fail, because the parser `csv` requires at least one `digits`.
IParseResult<List<string>> result2 = csv("abc");

if( ! result2.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"result.consumed = {result2.Consumed}.");// result.consumed = -1.
}
```

# Nesting

The way to handle recursively nested structures can be a bit tricky.

```C#
using Nar;
using static Nar.Parsers;
using static Nar.StringParsers;

Func<string, char, string> strPlusCh = (str, ch) => str + ch;
Func<char, string, string> chPlusStr = (ch, str) => ch + str;

// Create a parser for open/close parens.
Parser<char, char> open = Is('(');
Parser<char, char> close = Is(')');

// Create a temporal variable for the parser
Parser<char, string> balancedParens_ = default;
// Create a parser that apply the previous one with lazy evaluation
Parser<char, string> balancedParens = Lazy(() => balancedParens_);
// Define the parser
balancedParens_ = open.Cat(balancedParens, chPlusStr).Cat(close, strPlusCh).Optional(string.Empty);

// Try to parse "()" => will succeed; an open, and a close
IParseResult<string> result0 = balancedParens("()");

if(result0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result0.Consumed} characters.");// parser consumed 2 characters.
  Console.WriteLine($"parser result value = [{string.Join(", ", result0.Value)}].");// parser result value = [()].
  // The parser digits succeeds with consuming three characters.
}

// Try to parse "((()))" => will succeed; three opens, and three closes
IParseResult<string> result1 = balancedParens("((()))");

if(result1.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result1.Consumed} characters.");// parser consumed 6 characters.
  Console.WriteLine($"parser result value = [{string.Join(", ", result1.Value)}].");// parser result value = [((()))].
  // The parser digits succeeds. The parser `digits` consumes up to five characters at most.
}

// Try to parse "((())" => will succeed; three opens, and two closes, but `balancedParens` is optional
IParseResult<string> result2 = balancedParens("((())");

if(result2.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {result2.Consumed} characters.");// parser consumed 0 characters.
  Console.WriteLine($"parser result value = [{string.Join(", ", result2.Value)}].");// parser result value = [].
}
```

As in this case, self-recursive parsers can also be defined using `Nar.Parsers.Recursive` as follows.:

```C#
Parser<char, string> balancedParens = Recursive<char, string>(self => open.Cat(self, chPlusStr).Cat(close, strPlusCh).Optional(string.Empty));
```
