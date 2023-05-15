# Parse integers

```C#
using Nar;
using static Nar.Collectors;
using static Nar.Parsers;
using static Nar.StringParsers;

// Create a parser that consumes digits, and convert into double value.
Parser<char, double> number = InRange('0', '9').OneOrMore(Stringify()).Map(double.Parse);
```

# Parse multiplications/divisions

Multiplications/divisions have a number first, and following pairs of an operator ('\*', or '/') and an operand (number).
That can be parsed with `Nar.Parsers.Delimited`. Here, however, let's parse with `Nar.Parsers.Repeat`.
e.g. `7 * 8 / 9` is equivalent to `7 * 8 * (1 / 9)`. So we can say that multiplications/divisions have a number first, and following pair of an operator (\*) and an operand (an integer, or a reciprocal of an integer).

```C#
Parser<char, double> firstNumber = number;
// Create a parser for a pair of an operator and an operand. It converts them into a number (an integer, or a reciprocal of an integer).
Parser<char, double> termPair = OneOf("*/").Cat(number, (op, num) => op == '*'? num : 1 / num);
// Create a parser for repetitions of pairs.
// `() => 1` means the identity of this operation is 1. For any number x, x * 1 = 1 * x = x.
// `(acc, val) => acc * val` means all of them are to be multiplied into a number.
Parser<char, double> followingTermPairs = termPair.Repeat(Collector<double, double, double>.Of(() => 1, (acc, val) => acc * val));
// Create a parser that consumes multiplications/divisions, and calculate.
Parser<char, double> term = number.Cat(followingTermPairs, (head, followings) => head * followings);
```

# Parse additions/subtractions

Similarly to multiplications/divisions.

```C#
// Asuume that there is `Parser<char, double> firstNumber = number;`

Parser<char, double> exprPair = OneOf("+-").Cat(term, (op, num) => op == '+'? num : -num);
// For any number x, x + 0 = 0 + x = x.
Parser<char, double> followingExprPairs = exprPair.Repeat(Collector<double, double, double>.Of(() => 0, (acc, val) => acc + val));
Parser<char, double> expr = term.Cat(followingExprPairs, (head, followings) => head + followings);
```

# Test the created parser

Now, we have a parser to parse arithmetic expressions, `expr`.
Let's try with it.

```C#
IParseResult<double> answer0 = expr("7");
if (answer0.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {answer0.Consumed} characters.");// parser consumed 1 characters.
  Console.WriteLine($"7 = {answer0.Value}");// 7 = 7
}

IParseResult<double> answer1 = expr("7+9-8-4+2");
if (answer1.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {answer1.Consumed} characters.");// parser consumed 9 characters.
  Console.WriteLine($"7+9-8-4+2 = {answer1.Value}");// 7+9-8-4+2 = 6
}

IParseResult<double> answer2 = expr("7/4*9*2/6");
if (answer2.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {answer2.Consumed} characters.");// parser consumed 9 characters.
  Console.WriteLine($"7/4*9*2/6 = {answer2.Value}");// 7/4*9*2/6 = 5.25
}

IParseResult<double> answer3 = expr("1-2*3+4+5*6");
if (answer3.IsOk) {
  Console.WriteLine($"Succeed to parse!");
  Console.WriteLine($"parser consumed {answer3.Consumed} characters.");// parser consumed 11 characters.
  Console.WriteLine($"1-2*3+4+5*6 = {answer3.Value}");// 1-2*3+4+5*6 = 29
}
```

# BNF

There is a very useful tool, BNF(Backus–Naur form).  
It represents various grammars with a simple grammar.  
Now, for example, we use [ABNF(Augmented BNF)](https://datatracker.ietf.org/doc/html/rfc5234).
Basic grammars/operations are following:

| Operation           | Grammar       | Description
|:--------------------|:--------------|:------------|
| Concatenation       | Rule1 Rule2   | Ordered sequence of Rule1, and Rule2.
| Alternation         | Rule1 / Rule2 | Alternative. Rule1, or Rule2.
| Variable Repetition | n*mRule       | Repetited at least n-times, and at most m-times. Each of n and m can be ommited, and then n = 0, m = infinity.
| Specific Repetition | nRule         | Repeated just n-times.
| Optional            | [Rule]        | The Rule can be omitted.
| Comment             | ; Comment     | ABNF supports comments.

With ABNF, the parsers can be written as:

```C#
// digit = "0" / "1" / "2" / "3" / "4" / "5" / "6" / "7" / "8" / "9"
Parser<char, char> digit = InRange('0', '9');
// number = 1*digit ; one or more digits
Parser<char, double> number = OneOrMore(digit, Stringify()).Map(double.Parse);

// term = number *(("*" / "/") number) ; a number and zero or more (("*" / "/") number)s
Parser<char, double> termPair = OneOf("*/").Cat(number, (op, num) => op == '*' ? num : 1 / num);
var termCollector = Collector<double, double, double>.Of(() => 1, (acc, val) => acc * val);
Parser<char, double> term = number.Cat(ZeroOrMore(termPair, termCollector), (head, followings) => head * followings);

// expr = term *(("+" / "-") term) ; a term and zero or more (("+" / "-") term)s
Parser<char, double> exprPair = OneOf("+-").Cat(term, (op, num) => op == '+' ? num : -num);
var exprCollector = Collector<double, double, double>.Of(() => 0, (acc, val) => acc + val);
Parser<char, double> expr = term.Cat(ZeroOrMore(exprPair, exprCollector), (head, followings) => head + followings);
```