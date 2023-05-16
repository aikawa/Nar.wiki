Let's create a parser according to the ABNF defined in [RFC 3339 - Date and Time on the Internet: Timestamps](https://datatracker.ietf.org/doc/html/rfc3339).

## ABNF

5.6. Internet Date/Time Format

The ABNF defined in section 5.6, Internet Date/Time Format, of the aforementioned document is quoted below:

```text
date-fullyear  = 4DIGIT
date-month     = 2DIGIT  ; 01-12
date-mday      = 2DIGIT  ; 01-28, 01-29, 01-30, 01-31 based on
                         ; month/year
time-hour      = 2DIGIT  ; 00-23
time-minute    = 2DIGIT  ; 00-59
time-second    = 2DIGIT  ; 00-58, 00-59, 00-60 based on leap second
                         ; rules
time-secfrac   = "." 1*DIGIT
time-numoffset = ("+" / "-") time-hour ":" time-minute
time-offset    = "Z" / time-numoffset

partial-time   = time-hour ":" time-minute ":" time-second
                 [time-secfrac]
full-date      = date-fullyear "-" date-month "-" date-mday
full-time      = partial-time time-offset

date-time      = full-date "T" full-time
```

## Parse as a string

```C#
using Nar;
using static Nar.Collectors;
using static Nar.Parsers;
using static Nar.StringParsers;

Func<char, string> ch2s = ch => ch.ToString();
Func<char, char, string> chs2s = (ch0, ch1) => new string(new char[] { ch0, ch1 });
Func<string, char, string> strPlusCh = (str, ch) => str + ch;
Func<char, string, string> chPlusStr = (ch, str) => ch + str;
Func<string, string, string> strPlusStr = (str0, str1) => str0 + str1;

Parser<char, char> digit = InRange('0', '9');

// date-fullyear  = 4DIGIT
Parser<char, string> date_fullyear = Repeat(digit, Stringify(), 4, 4);
// date-month     = 2DIGIT  ; 01-12
Parser<char, string> date_month = Repeat(digit, Stringify(), 2, 2);
// date-mday      = 2DIGIT  ; 01-28, 01-29, 01-30, 01-31 based on month/year
Parser<char, string> date_mday = Repeat(digit, Stringify(), 2, 2);

// time-hour      = 2DIGIT  ; 00-23
Parser<char, string> time_hour = Repeat(digit, Stringify(), 2, 2);
// time-minute    = 2DIGIT  ; 00-59
Parser<char, string> time_minute = Repeat(digit, Stringify(), 2, 2);
// time-second    = 2DIGIT  ; 00-58, 00-59, 00-60 based on leap second rules
Parser<char, string> time_second = Repeat(digit, Stringify(), 2, 2);
// time-secfrac   = "." 1*DIGIT
Parser<char, string> time_secfrac = Is('.').Cat(OneOrMore(digit, Stringify()), chPlusStr);
// time-numoffset = ("+" / "-") time-hour ":" time-minute
Parser<char, string> time_numoffset = OneOf("+-").Cat(time_hour, chPlusStr).Cat(Is(':'), strPlusCh).Cat(time_minute, strPlusStr);
// time-offset    = "Z" / time-numoffset
Parser<char, string> time_offset = Is('Z').Map(ch2s).Alt(time_numoffset);

// partial-time   = time-hour ":" time-minute ":" time-second [time-secfrac]
Parser<char, string> partial_time = time_hour.Cat(Is(':'), strPlusCh).Cat(time_minute, strPlusStr).Cat(Is(':'), strPlusCh).Cat(time_second, strPlusStr).Cat(Optional(time_secfrac, string.Empty), strPlusStr);
// full-date      = date-fullyear "-" date-month "-" date-mday
Parser<char, string> full_date = date_fullyear.Cat(Is('-'), strPlusCh).Cat(date_month, strPlusStr).Cat(Is('-'), strPlusCh).Cat(date_mday, strPlusStr);
// full-time      = partial-time time-offset
Parser<char, string> full_time = partial_time.Cat(time_offset, strPlusStr);

// date-time      = full-date "T" full-time
Parser<char, string> date_time = full_date.Cat(Is('T'), strPlusCh).Cat(full_time, strPlusStr);

// Test the parser.

static void Test(Parser<char, string> parser, string text) {
  IParseResult<string> result = parser(text);

  if (result.IsOk) {
    Console.WriteLine($"Succeed to parse!");
    Console.WriteLine($"parser consumed {result.Consumed} characters.");
    Console.WriteLine($"parser result value = [{string.Join(", ", result.Value)}].");
  } else {
    Console.WriteLine($"Failed to parse!");
    Console.WriteLine($"result.consumed = {result.Consumed}.");// result.consumed = -1.
  }
}

// All of these succeeds
// parser result value = [input string itself]
Test(date_time, "1985-04-12T23:20:50.52Z");
Test(date_time, "1996-12-19T16:39:57+08:00");
Test(date_time, "1996-12-19T16:39:57-08:00");
Test(date_time, "1996-12-19T16:39:57+07:30");
Test(date_time, "1996-12-19T16:39:57-07:30");
```

## Parse as a DateTime object

```C#
using Nar;
using static Nar.Collectors;
using static Nar.Parsers;
using static Nar.StringParsers;

Func<char, string> ch2s = ch => ch.ToString();
Func<char, char, string> chs2s = (ch0, ch1) => new string(new char[] { ch0, ch1 });
Func<string, char, string> strPlusCh = (str, ch) => str + ch;
Func<char, string, string> chPlusStr = (ch, str) => ch + str;
Func<string, string, string> strPlusStr = (str0, str1) => str0 + str1;

Func<TimeOnly, TimeOnly, TimeOnly> sumTimeOnly = (t0, t1) => TimeOnly.FromTimeSpan(t0.ToTimeSpan() + t1.ToTimeSpan());

Parser<char, char> digit = InRange('0', '9');

// date-fullyear  = 4DIGIT
Parser<char, int> date_fullyear = Repeat(digit, Stringify(), 4, 4).Map(int.Parse);
// date-month     = 2DIGIT  ; 01-12
Parser<char, int> date_month = Repeat(digit, Stringify(), 2, 2).Map(int.Parse);
// date-mday      = 2DIGIT  ; 01-28, 01-29, 01-30, 01-31 based on month/year
Parser<char, int> date_mday = Repeat(digit, Stringify(), 2, 2).Map(int.Parse);

// time-hour      = 2DIGIT  ; 00-23
Parser<char, TimeOnly> time_hour = Repeat(digit, Stringify(), 2, 2).Map(int.Parse).Map(val => new TimeOnly(val, 0));
// time-minute    = 2DIGIT  ; 00-59
Parser<char, TimeOnly> time_minute = Repeat(digit, Stringify(), 2, 2).Map(int.Parse).Map(val => new TimeOnly(0, val));
// time-second    = 2DIGIT  ; 00-58, 00-59, 00-60 based on leap second rules
Parser<char, TimeOnly> time_second = Repeat(digit, Stringify(), 2, 2).Map(int.Parse).Map(val => new TimeOnly(0, 0, val));
// time-secfrac   = "." 1*DIGIT
Parser<char, TimeOnly> time_secfrac = Is('.').DiscardLeft(OneOrMore(digit, Stringify())).Map(int.Parse).Map(val => new TimeOnly(0, 0, 0, val));
// time-numoffset = ("+" / "-") time-hour ":" time-minute
Parser<char, TimeSpan> time_numoffset = OneOf("+-").Cat(time_hour.DiscardRight(Is(':')).Cat(time_minute, (hour, minute) => hour.ToTimeSpan() + minute.ToTimeSpan()), (sign, timespan) => sign == '+'? timespan : -timespan);
// time-offset    = "Z" / time-numoffset
Parser<char, TimeSpan> time_offset = Is('Z').Map(_ => TimeSpan.Zero).Alt(time_numoffset);

// partial-time   = time-hour ":" time-minute ":" time-second [time-secfrac]
Parser<char, TimeOnly> partial_time = time_hour.DiscardRight(Is(':')).Cat(time_minute, sumTimeOnly).DiscardRight(Is(':')).Cat(time_second, sumTimeOnly).Cat(Optional(time_secfrac, TimeOnly.FromTimeSpan(TimeSpan.Zero)), sumTimeOnly);
// full-date      = date-fullyear "-" date-month "-" date-mday
Parser<char, DateOnly> full_date = date_fullyear.DiscardRight(Is('-')).Cat(date_month).DiscardRight(Is('-')).Cat(date_mday, ((int year, int month) ym, int day) => new DateOnly(ym.year, ym.month, day));
// full-time      = partial-time time-offset
Parser<char, (TimeOnly time, TimeSpan offset)> full_time = partial_time.Cat(time_offset);

// date-time      = full-date "T" full-time
Parser<char, DateTimeOffset> date_time = full_date.DiscardRight(Is('T')).Cat(full_time, (date, timepart) => new DateTimeOffset(date.ToDateTime(timepart.time), timepart.offset));

// Test the parser.

static void Test(Parser<char, DateTimeOffset> parser, string text) {
  IParseResult<DateTimeOffset> result = parser(text);

  if (result.IsOk) {
    Console.WriteLine($"Succeed to parse!");
    Console.WriteLine($"parser consumed {result.Consumed} characters.");
    Console.WriteLine($"text = {text}. It has {result.Consumed} characters.");
    Console.WriteLine($"parser result value = [{string.Join(", ", result.Value)}].");
  } else {
    Console.WriteLine($"Failed to parse!");
    Console.WriteLine($"result.consumed = {result.Consumed}.");// result.consumed = -1.
  }
}

// All of these succeeds
// parser result value = [input string itself]
Test(date_time, "1985-04-12T23:20:50.52Z");
Test(date_time, "1996-12-19T16:39:57+08:00");
Test(date_time, "1996-12-19T16:39:57-08:00");
Test(date_time, "1996-12-19T16:39:57+07:30");
Test(date_time, "1996-12-19T16:39:57-07:30");
```
