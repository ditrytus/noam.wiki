# Introduction

Noam is a c++ library for making simple parsers in run-time. There are a few stages to create your own parser:

0. Add Noam to your project.
1. Define a grammar for a language you want to parse.
2. (Optional) Pick a lexer that will change your input string into a stream of tokens.
3. (Optional) Pick a parsing algorithm you want to use.
4. (Optional) Pick an algorithm to construct your AST.
5. Combine all the above into a parsing function.
6. Parse the input string using a parsing function and obtain a constructed AST.
7. (Optional) Execute your custom logic against AST using a visitor pattern.

# Include headers and namespaces

```c++
#include "noam.h"
```

All the types and functions are included in the `noam` namespace. Optionally you can use it in your code file:

```c++
using namespace noam;
```

# Grammars

## Very quick introduction

Context-free grammars are defined as a set of production rules that combine different symbols. There are 2 types of symbols:
1. Terminal - strings that actually appear in your language that you are gonna define;
2. Non-terminal - intermediate symbols that don't appear in the language itself but are used to build production rules.

Let's start with a simple example. Let's define a language that will contain all the strings that consist of altering letters `a` and `b`. It can start with either `a` or `b` but it always have to have the same number of `a`'s and `b`'s. Examples of strings in that language would be: `ab`, `ba`, `abab`, `baba`, `abadan` and so on.

`a` and `b` are our terminal symbols. Let's introduce 3 non-terminal symbols that will help us construct rules for our grammar: `<S>` which will be our start symbol and additional symbols `<AB>`, `<BA>`. We can define production rules for our language using introduced symbols:

```
<S> ::= <AB>
<S> ::= <BA>
<AB> ::= ab
<AB> ::= ab<AB>
<BA> ::= ba
<BA> ::= ba<BA>
```

`<S>` is our start symbols. Having `<S>` we can substitute it using any of the rules that have `<S>` at the beginning. Using `<S> ::= <BA>` will give us `<BA>`. Now let's follow the rule `<BA> ::= ba<BA>`. We will get `ba<BA>` as a result. Since `b` and `a` are our terminal symbols, we don't substitute them with anything, we only substitute non-terminal symbols. We have another `<BA>` symbol left so let's follow the rule `<BA> ::= ba`. It will give us the string `baba` as the result. There are no more non-terminal symbols to substitute so `baba` is the final result of our substitution.

To sum it up, if we start with symbol `<S>` and follow rules of our grammar `<S> ::= <BA>`, `<BA> ::= ba<BA>`, `<BA> ::= ba` we will get a string `baba`. And that is how grammars define a language. Just by mechanically following substitution rules you can get a different string. We say that a string belongs to the language defined by a grammar if there is a way to produce that string using the grammar rules.

The notation used above is called Backus-Naur Form (BNF) and it allows to combine rules that start with the same non-terminal symbol using a pipe `|` symbol.

```
<S> ::= <AB> | <BA>
<AB> ::= ab | ab<AB>
<BA> ::= ba | ba<BA>
```

The above grammar defines the exact same language as before. `|` means that you can substitute non-terminal symbol with any of the alternatives.

Noam tries to mimic BNF in grammar definition by introducing a set of classes, overloaded operators and literals.

## Define symbols

`Terminal`, `NonTerminal` and `RegexTerminal` classes represent a different kind of symbols. All takes a string as a parameter to their constructor and that string identifies the symbol.

Example:
```c++
Terminal a{"a"};
Terminal b{"b"};
NonTerminal S{"S"};
NonTerminal AB{"AB"};
NonTerminal BA{"BA"};
```

### Symbols identity

*Note:* Variable name you will give to the symbol is irrelevant. As long as two symbols are of the same type AND have the same string they will be treated as the same symbol.

```c++
Terminal a{"a"};
Terminal b{"a"};

bool comp1 = a == b; //comp1 will be true

NonTerminal A{"a"};

bool comp2 = a == A; //comp2 will be false
```

### Symbol literals

Namespace `noam::literals` contain a handy user-defined literals that make it easier to define symbols.

`_T` - terminal
`_N` - non-terminal.

```c++
using namespace noam::literals;

auto a = "a"_T,
     b = "b"_T;
auto S = "S"_N,
     AB = "AB"_N,
     BA = "BA"_N;
```

### Regex symbols

`Terminal` symbol will be matched against an input string using it's exact value. In some cases that is not convenient if you want to treat a whole family of strings as the same terminal in your grammar. To achieve that you can use `RegexTerminal` with matching `_Tx` user-defined literal.

```c++
//using only Terminal
Terminal zero{"0"};
Terminal one{"1"};
Terminal twi{"2"};
Terminal three{"3"};
Terminal four{"4"};
Terminal five{"5"};
Terminal six{"6"};
Terminal seven{"7"};
Terminal eight{"8"};
Terminal nine{"9"};

NonTerminal digit{"DIGIT"};

Grammar grammar {
    ...
    R(digit >> one | two | three | four | five | six | seven | eight | nine | zero)
    ...
};
```
```c++
//with RegexTerminal
RegexTerminal digit{"\d"};
```
```c++
//using literal
auto digit = R"\d"_Tx;
```

#### Remarks

Regular expressions are matched during the tokenization process where an input string is broken down into individual tokens. Regex is always matched to the beginning of the remaining input that still needs to be divided. Every regex is thus prefixed with a beginning of string operator `^`.

Make sure to always use a non-eager (`.?`) version of operators (`.`) to avoid matching too many characters.

*Note:* make sure that multiple defined regular expressions won't match the same input because an order in which they will be tried is not guaranteed.

#### Matching precedence

To avoid a collision in a situation where one of defined terminals would match one of the defined regex terminals, terminals are matched before regular expressions.

Having the following symbols:

```c++
auto digit = R"\d"_Tx;
auto answer = "41"_T;
```

The following string `23412` will be broken down into: `digit ~ "2"`, `digit ~ "3"`, `answer ~ "41"`, `digit ~ "2"`.

## Define rules

Let's look at a look at a production rule's anatomy.

```
<AB> ::= ab | ab<AB>
----     ------
head     substitution
```

Every rule consists of a non-terminal symbol called head and a set of substitutions. Each substitution is an ordered list of symbols. Noam introduces the following classes to define rules:

* `SimpleRule` - rule that has only one substitution
* `AlternativeRule` - rule that has more than one substitution alternative.
* `Substitution` - a collection of strings to which a non-terminal symbol can be substituted.

And a set of overloaded operator:

```c++
SimpleRule operator >> (const NonTerminal& nonTerminal, const Substitution& substitution);

Substitution operator + (const Symbol& a, const Symbol& b);
Substitution& Substitution::operator + (const Symbol& other);

AlternativeRule operator | (const SimpleRule& simpleRule, const Substitution& substitution);
AlternativeRule& AlternativeRule::operator | (const Substitution& substitution);
```

Which allow to define rules like this:

```c++
SimpleRule rule1 = AB >> a + b + AB;
AlternativeRule rule2 = BA >> b + a | b + a + BA;
```

## Creating a grammar

Each `AlternativeRule` is actually equivalent to a set of `SimpleRule`s. Every parsing algorithm operates only on a `SimpleRule`s, so every `AlternativeRule` gets converter to `SimpleRule`s anyway using the `simplify()` method.

`Grammar` is a collection of `AlternativeRule`s. And `SimpleGrammar` is a collection of `SimpleRule`s. `Grammar` class exists only for convenience of defining a grammar using `AlternativeRule`s and is always eventually converted to `SimpleGrammar` before used in an actual parsing.

Consider the following example:

```c++
Grammar grammar = {
    S >> AB | BA,
    AB >> a + b | a + b + AB,
    BA >> b + a | b + a + BA
};

SimpleGrammar sGrammar = {
    S >> AB,
    S >> BA,
    AB >> ab,
    AB >> a + b + AB,
    BA >> b + a
    BA >> b + a + BA    
};

//grammar and sGrammar define the exact same language
```
### Mixing `SimpleRule`s and `AlternativeRule`s

`Grammar` can contain `SimpleRule`s too. To be able to initialize it with a list initializer like shown above a function `R` is introduced that converts a `SimpleRule` to an `AlternativeRule`. List initializer requires all the elements to be of the same type. An `R` function is introduced to shorten the code as much as possible.

```c++
AlternativeRule R(const SimpleRule& simpleRule);
```

```c++
Grammar grammar = {
    R(S >> AB),
    R(S >> BA),
    AB >> a + b | a + b + AB,
    BA >> b + a | b + a + BA
}
```

The following overload of `R` return identical `AlternativeRule` that was given as a parameter.

```c++
AlternativeRule R(const AlternativeRule& simpleRule);
```

This overload is introduced for consistency so that every rule in the `Grammar`'s list initializer can have it without worrying of an actual type of the rule.

```c++
Grammar grammar = {
    R(S >> AB),
    R(S >> BA),
    R(AB >> a + b | a + b + AB),
    R(BA >> b + a | b + a + BA)
}
```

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

# Parsing

## Create a parse function

TODO