Noam is a c++ library for making simple parsers in run-time. There are a few stages to create your own parser:

0. Include [[Headers and Namespaces|Headers and Namespaces]]
1. [[Define a grammar|Grammars]] for a language you want to parse.
2. (Optional) Select [[Punctuation|Punctuation]] symbols that will be excluded from [[AST|Abstract Syntax Trees]].
3. (Optional) Decide if you want to ignore white-spaces or not in [[Tokenization|Tokenization]] process.
4. (Optional) Pick a [[parsing algorithm|Parsing]] you want to use.
5. (Optional) Pick an [[algorithm to construct an AST|Parsing]].
6. Combine all the above into a [[parsing function|Parsing]].
7. Parse the input string using a [[parsing function|Parsing]] and obtain a constructed [[AST|Abstract Syntax Trees]].
8. (Optional) Execute your custom logic against [[Abstract Syntax Tree|Abstract Syntax Trees]] using a visitor pattern.

You can also check [[Examples|Examples]] for more help and ideas.