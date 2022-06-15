# The six steps of the compiler

![](https://github.com/Selesfia/sp110b/blob/master/11.png)

6 Steps : 
- Lexical analysis -> is the first phase when compiler scans the source code
Ex : 
x = y + 10
```
X | identifier
= | Assignment operator
Y | identifier
+ | Addition operator
10 | Number
```
- Syntax analysis -> discovering structure in text
Ex : 
```(a+b)*c```

![](https://github.com/Selesfia/sp110b/blob/master/12.png)

- Semantic analysis -> checks the semantic consistency of the code
```
float x = 20.2;
float y = x*30;
```
- Intermediate code generator -> after compiling, generate intermediate code for the target machine
Ex : 
```total = count + rate * 5```
The intermediate code : 
```
t1 := int_to_float(5) 
t2 := rate * t1 
t3 := count + t2
total := t3
```
- Code optimizer -> removes unnecessary code line and arranges the sequence of statements
Ex : 
```
a = intofloat(10)
b = c * a
d = e + b
f = d
```
Become : 
```
b =c * 10.0
f = e+b
```
- Code Generator -> gets inputs from code optimization phases and produces the page code or object code as a result
Ex : 
a = b + 60.0. Translated to registers : 
```
MOVF a, R1
MULF #60.0, R2
ADDF R1, R2
```


Reference :
> https://www.slideshare.net/ccckmit/8-128033149
? https://www.guru99.com/compiler-design-phases-of-compiler.html#:~:text=Six%20phases%20of%20compiler%20design%20are%201%29%20Lexical,analysis%20is%20all%20about%20discovering%20structure%20in%20text