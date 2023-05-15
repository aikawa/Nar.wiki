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

Multiplications/divisions have a number first, and following pairs of an operator ('*', or '/') and an operand (number).
That can be parsed with `Nar.Parsers.Delimited`. Here, however, let's parse with `Nar.Parsers.Repeat`.
e.g. `7 * 8 / 9` is equivalent to `7 * 8 * (1 / 9)`. So we can say that multiplications/divisions have a number first, and following pair of an operator (*) and an operand (an integer, or a reciprocal of an integer).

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

Parser<char, double> exprPair = OneOf("+-").Cat(number, (op, num) => op == '+'? num : -num);
// For any number x, x + 0 = 0 + x = x.
Parser<char, double> followingExprPairs = exprPair.Repeat(Collector<double, double, double>.Of(() => 0, (acc, val) => acc + val));
Parser<char, double> expr = number.Cat(followingExprPairs, (head, followings) => head + followings);
```

# Test the created parser

Now, we have a parser to parse arithmetic expressions, `expr`.
Let's try with it.

```C#
double answer0 = expr("7");
Console.WriteLine($"7 = {answer0}");// 7 = 7

double answer1 = expr("7+9-8-4+2");
Console.WriteLine($"7 = {answer0}");// 7 = 7

double answer2 = expr("7/4*9*2/6");
Console.WriteLine($"7 = {answer0}");// 7 = 7

double answer3 = expr("1-2*3+4+5*6");
Console.WriteLine($"7 = {answer0}");// 7 = 7
```


