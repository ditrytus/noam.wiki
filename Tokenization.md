# Tokenization

Tokenization is a process of splitting a string of input character into smaller chunks that are called tokens. Each token should match a terminal symbol in the grammar. A stream of tokens is later used by the parser to figure out the original production rules that were used to produce an original string.

`Token` class represents a matched token, and it holds a reference to a matched `Terminal` and exact matched `std::string` value. It is useful for `RegexTerminal`s where matched value is different than the literal that is defining a symbol.

Noam provides a simple lexer implementation under a `TerminalLexer` class. It takes every terminal symbol from the grammar and tries to match it with the beginning of the rest of an input string. After a successful match, a new token is added to the result and an iterator of an input string is advanced by the number of matched characters.

`TerminalLexer` matches `Terminal`s in the following order:
* `Terminal`s ordered descending by a length and than alphabetically - this is to ensure that if one terminal starts with an another shorter terminal, the longer will take precedence.
* `RegexTerminal`s in an undefined order - this requires to make sure that no two regular expressions would match the same input because that would give a non-deterministic tokenization result.

## Ignoring white-space

In most cases we want to ignore white-spaces in our grammar and use them only as hint in tokenization process.

`IgnoreWhitespace` is a template mixin class that can be used like a decorator for `TerminalLexer` class to achieve the above behavior.

Consider the following grammar:

```c++
auto word = R"\w."_Tx;
auto S = "S"_N;

Grammar g = {
    R(S >> word | word + S)
};
```

Using this grammar with `IgnoreWhitespace<TerminalLexer>` will cause the following input:

```
Lorem ipsum dolor
Consecteur sit amet
```

to be tokenized to as: `Lorem`, `ipsum`, `dolor`, `Consecteur`, `sit`, `amet`. Even though original input has ` ` and `\n` symbols that were not defined as terminals, tokenization will not return an error.

`IgnoreWhitespace<TerminalLexer>` also divides tokens along white spaces so a following grammar:

```c++
auto word = "lorem"_T;
auto S = "S"_N;

Grammar g = {
    R(S >> word | word + S)
};
```

 would cause an error for an input `lor em` because it would treat `lor` and `em` as a separate strings to match.

Drawback of using `IgnoreWhitespace<TerminalLexer>` is that you can't use white spaces in terminal symbols. Especially yoy can't give new-line any special meaning in your language. For example if you wanted to have your grammar to define a set of expressions, each in a separate line, you would have to introduce separator other than new line, like `;`.