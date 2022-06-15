# Grammar Theory

The core of higher-order languages is "grammar theory"
- Use generation rules (eg: BNF, EBNF, etc.) to describe the grammar of programs
- Write parsing programs according to the generation rules and convert them into grammars.
- The act of "interpreter" or "compiler" a grammar

![](https://github.com/Selesfia/sp110b/blob/master/10.png)

# Interpreter and Compiler
Interpreter use the program to interpret the syntax tree and perform corresponding actions according to the node type. Meanwhile Compiler write a program to convert the syntax tree into an assembly language (or object code).

# Semantic Theory
Using the generation rules BNF and EBNF to describe the grammar of the program, what is generated is a tree. The action of compiling or interpreting (literal translation) the syntax tree, the compilation is faster than the literal translation.
Lexical Level: Using Regular Expressions (RE: Regular Expression)
Statement Hierarchy: Using Context-free Grammar (CFG)

# Example of BNF Grammar
```
 S  := '-' FN |
        FN
  FN := DL |
        DL '.' DL
  DL := D |
        D DL
  D  := '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
```
S is the start symbol, FN produces a fractional number, DL is a digit list, while D is a digit. To produce a number, start with the start symbol S. Then replace the S symbol with one of its productions using the plain FN production and replace S by FN. Next is to replace the FN symbol with one of its productions. We want a fractional number, so we choose the production that creates two decimal lists with a '.' between them, and after that we keep choosing replacing a symbol with one of its productions once per line in the example below:
```
DL . DL
D . DL
3 . DL
3 . D DL
3 . D D
3 . 1 D
3 . 1 4
```

# Example of EBNF Grammar
The above BNF Grammar can be written as : 
```
S := '-'? D+ ('.' D+)?
D := '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
```



Reference :
> https://www.slideshare.net/ccckmit/7-73472909
> https://www.garshol.priv.no/download/text/bnf.html