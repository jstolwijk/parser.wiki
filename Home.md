Welcome to the parser wiki!

The definition and construction of trees

Parse trees are defined by context-free grammars

    Exp  ::= Exp  "+" Exp ;
    Exp  ::= "2" ;
    Exp  ::= "3" ;

Abstract trees are defined by constructor type signatures

    plus : (Exp, Exp) -> Exp 
    2    : Exp
    3    : Exp
