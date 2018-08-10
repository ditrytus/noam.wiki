# Parsing

## Creating a parsing function

After you defined your `Grammar` you can create a parsing function that will generate AST for a given string using `createParseFunc`:

```c++
template<typename Parser, typename Lexer, typename AstBuilder>
auto createParseFunc(SimpleGrammar grammar);
```

It combines algorithms for parsing, tokenization and constructing AST with provided grammar and returns a function object that takes `string` as an input and returns AST as a result.

| Parameter | Possible Types | Description |
| --- | --- | --- |
| `Parser` | `LALRParser`, `LLParser` | Parsing algorithms that will be used |
| `Lexer` | `TerminalsLexer`, `IgnoreWhitespace<>` (mixin) | Lexer that will be used to tokenize imput |
| `AstBuilder` | `BottomUpRightToLeftAstBuilder`, `TopDownLeftRightAstBuilder`,  `ExcludePunctuation<>` (mixin),  | The way AST will be constructed. Depends on the used parsing algorithm type. |

Example usage:

```c++
Grammar grammar = {
    S >> AB | BA,
    AB >> a + b | a + b + AB,
    BA >> b + a | b + a + BA
};

auto parseAbLang = createParseFunc<LALRParser, TerminalsLexer, BottomUpRightToLeftAstBuilder>(grammar);

auto ast = parseAbLang("ababab");
```

In most cases you will want to use `LALRParser` with `IgnoreWhitespace<TerminalsLexer>` and `ExcludePunctuation<BottomUpRightToLeftAstBuilder>`. There is a `createDefaultParseFunc` function that uses the above combination as default, so you can shorten the above example to:

```c++
Grammar grammar = {
    S >> AB | BA,
    AB >> a + b | a + b + AB,
    BA >> b + a | b + a + BA
};

auto parseAbLang = createDefaultParseFunc(grammar);

auto ast = parseAbLang("ababab");
```
### Parser and AST builder algorithms compatibility

The way AST constructed depends on the parsing algorithm used. Different parsing algorithms generate individual AST nodes in different order so you must use the appropriate AST builder.

| Parsing algorithm | AST order | AST Builder |
| --- | --- | --- |
| `LALRParser` | Bottom-Up, Right-Left | `BottomUpRightToLeftAstBuilder` |
| `LLParser` | Top-Down, Left-Right | `TopDownLeftRightAstBuilder` |

### Parsing algorithms limitations

Different parsing algorithms can handle only certain types of grammars. Different phenomena can occur in production rules and not all of them are handled by different algorithms. For example not all non-terminal symbols can be substituted with only terminals (which is necessary to finish production):

```c++
Grammar grammar = {
    S >> AB | BA,
    AB >> a + b + AB,
    BA >> b + a + BA
};
```

In the above modified example it is only possible to follow `<AB> ::= a + b + <AB>` forever, which makes this grammar impossible to parse.

Other example: some grammars might contain ambiguous derivations:

```c++
Grammar grammar = {
    S >> AB1 | AB2
    AB1 >> a + b,
    AB2 >> a + b
};
```

It is not obvious which rule should be followed to get result `ab`.

Grammars can contain obvious errors but some other more obvious phenomena can be not supported by certain algorithms. For example, left recursion is not supported by `LLParser`:

```c++
Grammar grammar = {
    S >> AB,
    AB >> AB + a + b | a + b
};
```

More on different types of conflicts in grammars [here](https://en.wikipedia.org/wiki/LL_parser).

Below is a handy but not comprehensive table showing what phenomena are supported by which algorithm implementation:

| Phenomenon | `LLParser` | `LALRParser` |
| --- | --- | --- |
| First/First Conflict | NO | YES |
| First/Follow Conflict | NO | YES |
| Empty Terminal | YES | NO* |

*This is due to simplified LALR implementation, not because of the algorithm itself. Support for empty terminal in LALR might be introduced in the future.

### Parsing errors

If a given string does not belong to a parsed language, a parsing function will throw a `ParsingException` on first encountered error.

```c++
Grammar grammar = {
    S >> AB | BA,
    AB >> a + b | a + b + AB,
    BA >> b + a | b + a + BA
};

auto parseAbLang = createDefaultParseFunc(grammar);

try {
    auto ast = parseAbLang("ababbab");
} catch (const ParsingException& e) {
    cout << e.what() << endl;
}
```

Above code will give the following output:

```
unexpected token b ~ "b"
```

#### Position of error

`ParsingException` has `getPosition()` function that will give you an index of a character where an error was encountered.

Using the example above this code:

```c++
cout << e.getPosition() << endl;
```

will give:

```
4
```

If your input has multiple lines and you would like to get a line and column number for an error you can use `calculateTextPosition` function from `noam::utils` namespace which returns `TextPosition` structure.

```c++
using namespace noam::utils;

try {
    auto ast = parseAbLang("ababbab");
} catch (const ParsingException& e) {
    TextPosition texPos = calculateTextPosition(
        "ababbab",
        e.getPosition());
    cout << "Line: " << texPos.line
         << ", Column: " << texPos.column
         << endl;
}
```

will output:

```
Line: 0, Column: 4
```

#### Formatting error message

`pretty` function will generate a string that will contain a formatted exception:

```
std::string pretty(const ParsingException& e, const std::string& input);
```
```c++
using namespace noam::utils;

try {
    auto ast = parseAbLang("ababbab");
} catch (const ParsingException& e) {
    cout << pretty(e, "ababbab") << endl;
}
```
will show:
```
at line: 1 col: 5: parsing error: unexpected token b ~ "b"
ababbab
    ^
```

`Token`s are printed in form `[SYMBOL] ~ [EXACT MATCH]`. `Terminal` symbols will always have symbol identical with the exact match but for `RegexTerminal` those can differ for example: `\d ~ "7"`.