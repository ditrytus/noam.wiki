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

All the types and functions are included in the ``noam`` namespace. Optionally you can use it in your code file:

```c++
using namespace noam;
```

# Grammars

## Very quick introduction

Context-free grammars are defined as a set of production rules that combine different symbols. There are 2 types of symbols:
1. Terminal - strings that actually appear in your language that you are gonna define;
2. Non-terminal - intermediate symbols that don't appear in the language itself but are used to build production rules.

Let's start with a simple example. Let's define a language that will contain all the strings that consist of altering letters ``a`` and ``b``. It can start with either ``a`` or ``b`` but it always have to have the same number of ``a``'s and ``b``'s. Examples of strings in that language would be: ``ab``, ``ba``, ``abab``, ``baba``, ``abadan`` and so on.

``a`` and ``b`` are our terminal symbols. Let's introduce 3 non-terminal symbols that will help us construct rules for our grammar: ``<S>`` which will be our start symbol and additional symbols ``<AB>``, ``<BA>``. We can define production rules for our language using introduced symbols:

```
<S> ::= <AB>
<S> ::= <BA>
<AB> ::= ab
<AB> ::= ab<AB>
<BA> ::= ba
<BA> ::= ba<BA>
```

``<S>`` is our start symbols. Having ``<S>`` we can substitute it using any of the rules that have ``<S>`` at the beginning. Using ``<S> ::= <BA>`` will give us ``<BA>``. Now let's follow the rule ``<BA> ::= ba<BA>``. We will get ``ba<BA>`` as a result. Since ``b`` and ``a`` are our terminal symbols, we don't substitute them with anything, we only substitute non-terminal symbols. We have another ``<BA>`` symbol left so let's follow the rule ``<BA> ::= ba``. It will give us the string ``baba`` as the result. There are no more non-terminal symbols to substitute so ``baba`` is the final result of our substitution.

To sum it up, if we start with symbol ``<S>`` and follow rules of our grammar ``<S> ::= <BA>``, ``<BA> ::= ba<BA>``, ``<BA> ::= ba``