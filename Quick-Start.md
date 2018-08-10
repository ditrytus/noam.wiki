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

There are two additional namespaces `noam::literals` and `noam::utils`. It is explicitly mentioned if a discussed type is defined in one of them 

# Grammars

## Very quick introduction

Context-free grammars are defined as a set of production rules that combine different symbols. There are 2 types of symbols:
1. Terminal - strings that actually appear in your language that you are gonna define;
2. Non-terminal - intermediate symbols that don't appear in the language itself but are used to build production rules.

Let's start with a simple example. Let's define a language that will contain all strings that consist of altering letters `a` and `b`. It can start with either `a` or `b` but it always have to have the same number of `a`'s and `b`'s. Examples of strings in that language would be: `ab`, `ba`, `abab`, `baba`, `abadab` and so on.

`a` and `b` are our terminal symbols. Let's introduce 3 non-terminal symbols that will help us construct rules for our grammar: `<S>` which will be our start symbol and additional symbols `<AB>`, `<BA>`. We can define production rules for our language using introduced symbols:

```
<S> ::= <AB>
<S> ::= <BA>
<AB> ::= ab
<AB> ::= ab<AB>
<BA> ::= ba
<BA> ::= ba<BA>
```

`<S>` is our start symbols. Having `<S>` we can substitute it using any of the rules that have `<S>` at the beginning. Using `<S> ::= <BA>` will give us `<BA>`. Now let's follow the rule `<BA> ::= ba<BA>`. We will get `ba<BA>` as a result. Since `b` and `a` are terminal symbols, we don't substitute them with anything, we only substitute non-terminal symbols. We have another `<BA>` symbol left so let's follow the rule `<BA> ::= ba`. It will give us the string `baba` as the result. There are no more non-terminal symbols to substitute so `baba` is the final result of our substitution.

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

`Terminal`, `NonTerminal` and `RegexTerminal` classes represent a different kind of symbols. All take a string as a parameter to their constructor and that string identifies the symbol.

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

### Regex terminals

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

### Empty terminals

`Terminal::empty()` is a special kind of terminal which is equivalent to `Terminal e {""};` and it matches an empty string. Currently it is only supported by `LLParser` and it might be helpful to resolve conflicts in grammars to make them compatible with `LL` algorithm.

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

### Start token and rule

`LALR` algorithm that is used by default requires that a grammar starts with a rule that substitutes start non-terminal symbol with exactly one other non-terminal symbol. Start symbol should not appear in any other rule.

```
<START> ::= <S>
```

`LALRParser` class automatically adds a required start rule and introduces `__START__` non-terminal symbol. You should not use `__START__` symbol in your grammar definition.

Start rule substitutes `__START__` non-terminal with a first non-terminal of a first rule defined by user. So for grammar:

```c++
Grammar grammar = {
    R(S >> AB),
    R(S >> BA),
    R(AB >> a + b | a + b + AB),
    R(BA >> b + a | b + a + BA)
}
```

Added rule will be equivalent to `"__START__"_N >> S`.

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

# Abstract Syntax Trees

Parsing function returns an instant of `RuleNode` class which is a root of an abstract syntax tree.

AST contains two types of nodes:

* `RuleNode` - contains a production `SimpleRule` which can be obtained with `getRule()` function.
* `TokenNode` - contains a matched `Token` which can be obtained with `getToken()` function.

Both node types inherit from `AstNode` abstract class which holds a vector of children of this node.

```c++
const std::vector<std::shared_ptr<const AstNode>> &getChildren() const;
```

## Printing AST

`noam::utils` namespace contains `toString(...)` template function that can print an entire AST in an ASCII art fashion

```c++
Grammar grammar = {
    S >> AB | BA,
    AB >> a + b | a + b + AB,
    BA >> b + a | b + a + BA
};

auto parseAbLang = createDefaultParseFunc(grammar);

auto ast = parseAbLang("ababab");

cout << toString(ast) << endl;
```

Will give the following output:

```
<S> ::= <AB>
|  
+- <AB> ::= ab<AB>
   |  
   |- a ~ "a"
   |  
   |- b ~ "b"
   |  
   +- <AB> ::= ab<AB>
      |  
      |- a ~ "a"
      |  
      |- b ~ "b"
      |  
      +- <AB> ::= ab
         |  
         |- a ~ "a"
         |  
         +- b ~ "b"
```

Every node of the tree represents either a specific rule that was used to produce an input string or a token that was matched.

Here, we can see that rules used to produce string `ababab` from left to right are: `<S> ::= <AB>`, `<AB> ::= ab<AB>`, `<AB> ::= ab<AB>`, `<AB> ::= ab`.

## Traversing AST

The whole point of having an object representation of AST is to execute your logic on it. Noam provides an infrastructure that allows to traverse AST using a visitor design pattern. AST's can be interpreted in a different way according to the semantics of a language you defined so it is up to you define an appropriate visitor class.

By default AST is traversed in a depth-first manner starting from the root. For each node 3 methods are executed:

* `preVisit` - when a visitor first enters a node but haven't visited any of this node's children.
* `visit` - after `postVisit` of every child, which means that it will be executed as many times as this node has children.
* `postVisit` - when a visitor lives a given node, after all children are visited.

Let's number nodes in a previous example and see the order in which the nodes will be passed to a visitor (read from top to bottom):

```
preVisit(1);
(1) <S> ::= <AB>
|  
+- preVisit(2);
   (2) <AB> ::= ab<AB>
   |  
   |  preVisit(3);
   |- (3) a ~ "a"
   |  postVisit(3);
   |  
   visit(2);
   |  
   |  preVisit(4) 
   |- (4) b ~ "b"
   |  postVisit(4)
   |  
   visit(2);
   |  
   +- preVisit(5)
      (5) <AB> ::= ab<AB>
      |  
      |  preVisit(6)
      |- (6) a ~ "a"
      |  postVisit(6)
      |  
      visit(5);
      |  
      |  preVisit(7)
      |- (7) b ~ "b"
      |  postVisit(7)
      |  
      visit(5);
      |  
      +- preVisit(8)
         (8) <AB> ::= ab
         |
         |  preVisit(9)
         |- (9) a ~ "a"
         |  postVisit(9)
         |
         visit(8);
         |
         |  preVisit(10);
         +- (10) b ~ "b"
            postVisit(10);

         visit(8);
         postVisit(8);

      visit(5);
      postVisit(5);
   
   visit(2);
   postVisit(2);

visit(1);
postVisit(1);
```

Note that `visit` is not executed for `TokenNode`s because they don't have children.

### Defining a visitor

Any class can be an AST visitor as long as it has at least one of the following member functions:

```c++
void preVisit(const TokenNode& node);

void visit(const TokenNode& node);

void postVisit(const TokenNode& node);

void preVisit(const RuleNode& node);

void visit(const RuleNode& node);

void postVisit(const RuleNode& node);
```

All above declarations are optional. If a given member function is missing it will not cause an error.

Noam provides a convenient `AstVisitorBase` class that declares all the above functions as `virtual` and with an empty definition.

#### Returning a result

If your visitor calculates a result which you want to retrieve you need to publicly subclass an abstract template class `ResultVisitor` and implement 

```c++
template <typename Result>
class ResultVisitor {
public:
    typedef Result resultType;

    virtual Result getResult() const = 0;
};
```

Here is an example of a simple visitor that will count all the nodes in AST:

```c++
class NodeCounter : public ResultVisitor<int> {
public:
    NodeCounter() : count(0) {}

    void preVisit(const RuleNode &node) override {
        count++;
    }

    void preVisit(const TokenNode &node) override {
        count++;
    }

    int getResult() const override {
        return count;
    }

private:
    int count;
};

int result = visitAstResult<NodeCounter>(ast);
```

#### Callback visitor

Another way of define a visitor is to use `AstCallbacksBuilder` and `AstCallbacksVisitor`. They allow to define an implementation as a chain of callbacks to functors or lambda expressions:

```c++
AstCallbacksBuilder builder;
builder
    .For(b)
    .PostVisit([&](const TokenNode& node){
        cout << "POST VISIT TokenNode" << endl;
    })
    .For(AB >> a + b + AB)
    .Visit([&](const RuleNode& node){
        cout << "VISIT RuleNode" << endl;
    });

visitAst<AstCallbacksVisitor>(ast, builder);
```

`AstCallbacksVisitor` invokes a callback for a specific `Terminal` or `SimpleRule`. You can define multiple callbacks for the same part of grammar and they all will be executed in order they were defined. You can repeat a `SimpleRule` from your grammar hat you need a callback for or you can store it in a variable and reuse it both places:

```c++
auto callbackRule = AB >> a + b + AB;

Grammar grammar = {
    S >> AB | BA,
    R(AB >> a + b),
    R(callbackRule)
    BA >> b + a | b + a + BA
};

AstCallbacksBuilder builder;
builder
    .For(b)
    .PostVisit([&](const TokenNode& node){
        cout << "POST VISIT TokenNode" << endl;
    })
    .For(callbackRule)
    .Visit([&](const RuleNode& node){
        cout << "VISIT RuleNode" << endl;
    });
```

### Executing a visitor

You execute your visitor with `visitAst` function if it does not return a result or with `visitAstResult` if it does.

```c++
visitAst<VisitorWithoutResult>(ast);

auto result = visitAstResult<VisitorWithResult>(ast);
```

If your visitor's constructor accepts parameters you can pass them to the above functions.

```c++
visitAst<ParametrizedVisitor>(ast, myParam1, myParam2, ...);
```

# Punctuation

Some `Terminal` symbols can exist only for the sake of creating an unambiguous syntax structures. For example parenthesis (`(`, `)`) in an arithmetic expressions are necessary to determine an order of operations but after parsing an expression into an abstract syntax tree they are no longer necessary.

Such terminals can be marked as punctuation and they will be by default excluded from an AST generated by a parsing function.

You can define a punctuation terminals using a mixin `Punctuation<Terminal>` class:

```c++
Punctuation<Terminal> openPar {"("}
```

or use `_P` literal from `noam::literals`:

```c++
auto openPar = "("_P;
```

Let's look at a following example:

```c++
auto CONTENT = "C"_N;
auto BRACKETS = "B"_N;

auto text = R"([^\(\)]+)"_Tx;

Grammar grammar = {
    R(CONTENT >> text | BRACKETS | CONTENT + CONTENT),
    R(BRACKETS >> "("_P + CONTENT + ")"_P)
};

auto parse = createDefaultParseFunc(grammar);
``` 

The above grammar will match any text optionally enclosed with possibly nested parenthesis. Compare an ASTs of 2 similar inputs that differ only with a parenthesis:

#### 1

```c++
auto ast = parse("Lorem (ipsum dolor)");
cout << toString(ast) << endl;
```

output:
```
<C> ::= <C><C>
|  
|- <C> ::= [^\(\)]+
|  |  
|  +- [^\(\)]+ ~ "Lorem"
|  
+- <C> ::= <B>
   |  
   +- <B> ::= (<C>)
      |  
      +- <C> ::= <C><C>
         |  
         |- <C> ::= [^\(\)]+
         |  |  
         |  +- [^\(\)]+ ~ "ipsum"
         |  
         +- <C> ::= [^\(\)]+
            |  
            +- [^\(\)]+ ~ "dolor"
```

#### 2

```c++
auto ast = parse("(Lorem ipsum) dolor");
cout << toString(ast) << endl;
```

output:
```
<C> ::= <C><C>
|  
|- <C> ::= <B>
|  |  
|  +- <B> ::= (<C>)
|     |  
|     +- <C> ::= <C><C>
|        |  
|        |- <C> ::= [^\(\)]+
|        |  |  
|        |  +- [^\(\)]+ ~ "Lorem"
|        |  
|        +- <C> ::= [^\(\)]+
|           |  
|           +- [^\(\)]+ ~ "ipsum"
|  
+- <C> ::= [^\(\)]+
   |  
   +- [^\(\)]+ ~ "dolor"
```

Note that both trees don't contain `TokenNode`s with `(` or `)` and they are differ in structure.

Use punctuation to exclude terminals irrelevant for your AST.

## Disable punctuation

`createDefaultParseFunc` excludes punctuation by using an `ExcludePunctuation<BottomUpRightToLeftAstBuilder>>` mixin class. If for some reason you want to build full AST for a grammar that had punctuation symbols already defined build parsing function like this:

```c++
auto parseWithP = createParseFunc<LALRParser, IgnoreWhitespace<TerminalsLexer>, BottomUpRightToLeftAstBuilder>(grammar);
auto ast = parseWithP("(Lorem ipsum) dolor");
cout << toString(ast) << endl;
```
output:
```
<C> ::= <C><C>
|  
|- <C> ::= <B>
|  |  
|  +- <B> ::= (<C>)
|     |  
|     |- ( ~ "("
|     |  
|     |- <C> ::= <C><C>
|     |  |  
|     |  |- <C> ::= [^\(\)]+
|     |  |  |  
|     |  |  +- [^\(\)]+ ~ "Lorem"
|     |  |  
|     |  +- <C> ::= [^\(\)]+
|     |     |  
|     |     +- [^\(\)]+ ~ "ipsum"
|     |  
|     +- ) ~ ")"
|  
+- <C> ::= [^\(\)]+
   |  
   +- [^\(\)]+ ~ "dolor"

```