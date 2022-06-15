# Functional Programming

Functional programming languages are specially designed to handle symbolic computation and list processing applications. Functional programming is based on mathematical functions. Some of the popular functional programming languages include: Lisp, Python, Erlang, Haskell, Clojure, etc.

## Lisp

Lisp (historically LISP) is a family of programming languages with a long history and a distinctive, fully parenthesized prefix notation.

# Syntax and semantics

> Lists

A Lisp list is written with its elements separated by whitespace, and surrounded by parentheses. Expressions are written as lists, using prefix notation. The first element in the list is the name of a function, the name of a macro, a lambda expression or the name of a "special operator". The remainder of the list are the arguments. For example, the function list returns its arguments as a list, so the expression :
```(list 1 2 (quote foo))```
evaluates to the ```list (1 2 foo)``` .

Example : 
```
n! = 1		      if n = 1
n! = n * (n - 1)!     if n > 1

```

The Lisp code : 
```
(defun factorial (N)
  "Compute the factorial of N."
  (if (= N 1)
      1
    (* N (factorial (- N 1)))))
```

Reference : 
> https://en.wikipedia.org/wiki/Lisp_(programming_language)#Syntax_and_semantics

