Parsing function returns an instant of `RuleNode` class which is a root of an abstract syntax tree.

AST contains two types of nodes:

* `RuleNode` - contains a production `SimpleRule` which can be obtained with `getRule()` function.
* `TokenNode` - contains a matched `Token` which can be obtained with `getToken()` function.

Both node types inherit from `AstNode` abstract class which holds a vector of children of this node.

```c++
const std::vector<std::shared_ptr<const AstNode>> &getChildren() const;
```

# Printing AST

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

# Traversing AST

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

## Defining a visitor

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

Example code [here](https://github.com/ditrytus/noam/blob/develop/examples/ast-visitor-base/astVisitorBase.cpp).

### Returning a result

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

Anothere full example [here](https://github.com/ditrytus/noam/blob/develop/examples/ast-visitor-result/astVisitorResult.cpp).

### Callback visitor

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

Anothere full example [here](https://github.com/ditrytus/noam/blob/develop/examples/ast-callback-visitor/astCallbackVisitor.cpp).

## Executing a visitor

You execute your visitor with `visitAst` function if it does not return a result or with `visitAstResult` if it does.

```c++
visitAst<VisitorWithoutResult>(ast);

auto result = visitAstResult<VisitorWithResult>(ast);
```

If your visitor's constructor accepts parameters you can pass them to the above functions.

```c++
visitAst<ParametrizedVisitor>(ast, myParam1, myParam2, ...);
```
