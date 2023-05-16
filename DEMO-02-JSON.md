Let's create a parser according to the ABNF defined in [RFC 8259 - The JavaScript Object Notation (JSON) Data Interchange Format](https://datatracker.ietf.org/doc/html/rfc8259).

## ABNF

The ABNF defined in section 2, JSON Grammar, of the aforementioned document is quoted below:

```text
JSON-text = ws value ws

begin-array    = ws %x5B ws ; [ left square bracket
begin-object   = ws %x7B ws ; { left curly bracket
end-array      = ws %x5D ws ; ] right square bracket
end-object     = ws %x7D ws ; } right curly bracket
name-separator = ws %x3A ws ; : colon

ws = *(%x20 / ; Space
       %x09 / ; Horizontal tab
       %x0A / ; Line feed or New line
       %x0D ) ; Carriage return

value = false / null / true / object / array / number / string
false = %x66.61.6c.73.65 ; false
null  = %x6e.75.6c.6c    ; null
true  = %x74.72.75.65    ; true

object = begin-object [ member *( value-separator member ) ] end-object
member = string name-separator value

array = begin-array [ value *( value-separator value ) ] end-array

number        = [ minus ] int [ frac ] [ exp ]
decimal-point = %x2E        ; .
digit1-9      = %x31-39     ; 1-9
e             = %x65 / %x45 ; e E
exp           = e [ minus / plus ] 1*DIGIT
frac          = decimal-point 1*DIGIT
int           = zero / ( digit1-9 *DIGIT )
minus         = %x2D ; -
plus          = %x2B ; +
zero          = %x30 ; 0

string = quotation-mark *char quotation-mark
char = unescaped /
       escape (
         %x22 /          ; "    quotation mark  U+0022
         %x5C /          ; \    reverse solidus U+005C
         %x2F /          ; /    solidus         U+002F
         %x62 /          ; b    backspace       U+0008
         %x66 /          ; f    form feed       U+000C
         %x6E /          ; n    line feed       U+000A
         %x72 /          ; r    carriage return U+000D
         %x74 /          ; t    tab             U+0009
         %x75 4HEXDIG )  ; uXXXX                U+XXXX

escape         = %x5C    ; \
quotation-mark = %x22    ; "

unescaped = %x20-21 / %x23-5B / %x5D-10FFFF
```

## Parse as a object

```C#
using System.Collections.Generic;
using Nar;
using static Nar.Collectors;
using static Nar.Parsers;
using static Nar.StringParsers;
using static Nar.CommonStringParsers;
using System.Text;
using Node = System.Collections.Generic.Dictionary<string, object?>;

Func<char, string> ch2s = ch => ch.ToString();
Func<char, char, string> chs2s = (ch0, ch1) => new string(new char[] { ch0, ch1 });
Func<string, char, string> strPlusCh = (str, ch) => str + ch;
Func<char, string, string> chPlusStr = (ch, str) => ch + str;
Func<string, string, string> strPlusStr = (str0, str1) => str0 + str1;

// ws = *(%x20 / ; Space
//        %x09 / ; Horizontal tab
//        %x0A / ; Line feed or New line
//        %x0D ) ; Carriage return
Parser<char, string> ws = ZeroOrMore(OneOf(" \t\r\n"), Stringify());

// begin-array    = ws %x5B ws ; [ left square bracket
Parser<char, char> begin_array = ws.DiscardLeft(Is('[')).DiscardRight(ws);
// begin-object   = ws %x7B ws ; { left curly bracket
Parser<char, char> begin_object = ws.DiscardLeft(Is('{')).DiscardRight(ws);
// end-array      = ws %x5D ws ; ] right square bracket
Parser<char, char> end_array = ws.DiscardLeft(Is(']')).DiscardRight(ws);
// end-object     = ws %x7D ws ; } right curly bracket
Parser<char, char> end_object = ws.DiscardLeft(Is('}')).DiscardRight(ws);

// name-separator = ws %x3A ws ; : colon
Parser<char, char> name_separator = ws.DiscardLeft(Is(':')).DiscardRight(ws);
Parser<char, char> value_separator = ws.DiscardLeft(Is(',')).DiscardRight(ws);

// false = %x66.61.6c.73.65 ; false
Parser<char, bool> pFalse = Map(Is("false"), _ => false);
// null  = %x6e.75.6c.6c    ; null
Parser<char, object?> pNull = Map<char, string, object?>(Is("null"), _ => null);
// true  = %x74.72.75.65    ; true
Parser<char, bool> pTrue = Map(Is("true"), _ => true);

// value needs recursive refference.
// Define it with a tricky method.
Parser<char, object?> value_ = default;
Parser<char, object?> value = Lazy(() => value_);

// escape = %x5C              ; \
Parser<char, char> escape = Is('\\');
// quotation-mark = %x22      ; "
Parser<char, char> quotation_mark = Is('"');
// unescaped = %x20-21 / %x23-5B / %x5D-10FFFF
Parser<char, string> unescaped = CodePointSatisfy(ch =>
                            (0x20 <= ch && ch <= 0x21) ||
                            (0x23 <= ch && ch <= 0x5B) ||
                            (0x5D <= ch && ch <= 0x10FFFF)
                            );

// unicodeCharacter = %x75 4HEXDIG ) ; uXXXX U+XXXX
Parser<char, string> unicodeCharacter = Is('u').Cat(Satisfy<char>(ch =>
                                    ('0' <= ch && ch <= '9') ||
                                    ('a' <= ch && ch <= 'f') ||
                                    ('A' <= ch && ch <= 'F')
                                    ).Repeat(Stringify(), 4, 4), chPlusStr);

// char = unescaped /
//   escape (
// 	  %x22 /          ; "    quotation mark  U+0022
// 	  %x5C /          ; \    reverse solidus U+005C
// 	  %x2F /          ; /    solidus         U+002F
// 	  %x62 /          ; b    backspace       U+0008
// 	  %x66 /          ; f    form feed       U+000C
// 	  %x6E /          ; n    line feed       U+000A
// 	  %x72 /          ; r    carriage return U+000D
// 	  %x74 /          ; t    tab             U+0009
// 	  %x75 4HEXDIG )  ; uXXXX                U+XXXX
Parser<char, string> pChar = Alt(unescaped, escape.Cat(Map(OneOf("\"\\/\b\f\n\r\t"), ch2s).Alt(unicodeCharacter), chPlusStr));
// string = quotation-mark *char quotation-mark
Parser<char, string> pString = quotation_mark.Cat(ZeroOrMore(pChar, Joining()), chPlusStr).Cat(quotation_mark, strPlusCh);

// member = string name-separator value
Parser<char, (string, object?)> member = pString.Cat(name_separator, (name, _) => name).Cat(value, (name, val) => (name, val));
// object = begin-object [ member *( value-separator member ) ] end-object
Collector<(string, object?), Node, Node> collector = ToDictionary<(string, object?), string, object?>(pair => pair.Item1, pair => pair.Item2);
Parser<char, Node> pObject = begin_object.DiscardLeft(Optional(Delimited(member, value_separator, (_, val) => val, collector.Accept), new Node())).DiscardRight(end_object);

// array = begin-array [ value *( value-separator value ) ] end-array
Parser<char, List<object?>> pArray = begin_array.DiscardLeft(Optional(Delimited(value, value_separator, (_, val) => val, ToList<object?>().Accept), new List<object?>())).DiscardRight(end_array);

Parser<char, string> optionalDigits = ZeroOrMore(Digit, Stringify());
Parser<char, string> digits = OneOrMore(Digit, Stringify());

// zero = %x30                ; 0
Parser<char, char> zero = Is('0');
// plus = %x2B                ; +
Parser<char, char> plus = Is('+');
// minus = %x2D               ; -
Parser<char, char> minus = Is('-');
// e = %x65 / %x45            ; e E
Parser<char, char> e = OneOf("eE");
// digit1-9 = %x31-39         ; 1-9
Parser<char, char> digit19 = InRange('1', '9');
// decimal-point = %x2E       ; .
Parser<char, char> decimal_point = Is('.');
// int = zero / ( digit1-9 *DIGIT )
Parser<char, string> pInt = Map(zero, ch2s).Alt(digit19.Cat(optionalDigits, chPlusStr));
// frac = decimal-point 1*DIGIT
Parser<char, string> frac = decimal_point.Cat(digits, chPlusStr);
// exp = e [ minus / plus ] 1*DIGIT
Parser<char, string> exp = e.Cat(Optional(Map(Alt(minus, plus), ch2s), ""), chPlusStr).Cat(digits, strPlusStr);
// number = [ minus ] int [ frac ] [ exp ]
Parser<char, double> number = Map(Optional(Map(minus, ch2s), "").Cat(pInt, strPlusStr).Cat(Optional(frac, ""), strPlusStr).Cat(Optional(exp, ""), strPlusStr), x => double.Parse(x));

// value = false / null / true / object / array / number / string
value_ = pFalse.Map(x => (object?) x)
        .Alt(pNull)
        .Alt(pTrue.Map(x => (object?) x)
        .Alt(pObject.Map(x => (object?) x))
        .Alt(pArray.Map(x => (object?) x))
        .Alt(number.Map(x => (object?) x))
        .Alt(pString.Map(x => (object?) x)));

// JSON-text = ws value ws
Parser<char, object?> json_text = ws.DiscardLeft(value).DiscardRight(ws);

// Test the parser.

static void Test(Parser<char, object?> parser, string text) {
    IParseResult<object?> result = parser(text);

    if (result.IsOk) {
        Console.WriteLine($"Succeed to parse!");
        Console.WriteLine($"parser consumed {result.Consumed} characters.");
        Console.WriteLine($"text.Length = {text.Length} characters.");
        Console.WriteLine($"parser result value:");
        DumpJsonValue(result.Value);
    } else {
        Console.WriteLine($"Failed to parse!");
        Console.WriteLine($"result.consumed = {result.Consumed}.");// result.consumed = -1.
    }
}

static void DumpJsonValue(object? value, int indent = 0) {
    StringBuilder sb = new(indent * 2);
    for (int i = 0; i < indent; ++i) sb.Append("  ");
    if (value is Node node) {
        Console.WriteLine($"{sb}{{");
        foreach (var child in node) {
            Console.WriteLine($"{sb}{child.Key}:");
            DumpJsonValue(child.Value, indent + 1);
        }
        Console.WriteLine($"{sb}}}");
    } else if (value is List<object?> list) {
        Console.WriteLine($"{sb}[");
        foreach (var val in list) {
            DumpJsonValue(val, indent + 1);
        }
        Console.WriteLine($"{sb}]");
    } else if (value == null) {
        Console.WriteLine($"{sb}null");
    } else {
        Console.WriteLine($"{sb}{value}");
    }
}

// All of these succeeds
Test(json_text, "{ }");
// String/number/object/array values
Test(json_text, "{\n" +
                "  \"widget\": {\n" +
                "    \"debug\": \"on\",\n" +
                "    \"window\": {\n" +
                "      \"title\": \"Sample Konfabulator Widget\",\n" +
                "      \"name\": \"main_window\",\n" +
                "      \"width\": 500,\n" +
                "      \"height\": 500\n" +
                "    },\n" +
                "    \"image\": { \n" +
                "      \"src\": \"Images/Sun.png\",\n" +
                "      \"name\": \"sun1\",\n" +
                "      \"hOffset\": 250,\n" +
                "      \"vOffset\": 250,\n" +
                "      \"alignment\": \"center\"\n" +
                "    },\n" +
                "    \"text\": {\n" +
                "      \"data\": \"Click Here\",\n" +
                "      \"size\": 36,\n" +
                "      \"style\": \"bold\",\n" +
                "      \"name\": \"text1\",\n" +
                "      \"hOffset\": 250,\n" +
                "      \"vOffset\": 100,\n" +
                "      \"alignment\": \"center\",\n" +
                "      \"onMouseUp\": \"sun1.opacity = (sun1.opacity / 100) * 90;\"\n" +
                "    }\n" +
                "  }\n" +
                "}\n" +
                "\n");
```