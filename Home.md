Welcome to the parser wiki!

The structure of trees

Parse tree:

    nodes: nonterminals (= syntactic categories)
    leaves: terminals (= tokens) 

Abstract tree:

    nodes: constructor functions
    leaves: atoms (= zero-place constructor functions) 

![](http://www.cse.chalmers.se/edu/year/2015/course/DAT150/lectures/parse.png)
![](http://www.cse.chalmers.se/edu/year/2015/course/DAT150/lectures/abstract.png)

The definition and construction of trees

Parse trees are defined by context-free grammars

    Exp  ::= Exp  "+" Exp ;
    Exp  ::= "2" ;
    Exp  ::= "3" ;

Abstract trees are defined by constructor type signatures

    plus : (Exp, Exp) -> Exp 
    2    : Exp
    3    : Exp
