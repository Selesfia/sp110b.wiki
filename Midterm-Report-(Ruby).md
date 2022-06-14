# What is Ruby?

Ruby is a highly popular programming language that’s used for lots of things, from web app development to data analysis. It’s also very user-friendly compared to other programming languages, and it’s fairly easy to learn if you’re willing to put in the work. Ruby has similar syntax to that of many programming languages like C and Java, so it is easy for Java and C programmers to learn. It supports mostly all the platforms like Windows, Mac, Linux. Ruby was invented by Yukihiro Matsumoto (also known as Matz in the Ruby community) in the mid 1990’s in Japan.

# What is Ruby Compiler?

It is something that goes from Ruby source code to native machine code, which can run on your processor and machine. The process could be via some sort of intermediate system. This compilation can be done ahead of time such as a traditional compiler for a language like c where you give a file and it will generate an executable for you or it could be done just in time like being compiled as your program runs for example in java. 

![](https://github.com/Selesfia/sp110b/blob/master/1.png)

And some of these compiler form a family tree.

![](https://github.com/Selesfia/sp110b/blob/master/2.png)

> Rubinius and JRuby were 2 projects in their own rights, but work was taken from them and integrated into TruffleRuby. From Rubinius, TruffleRuby takes the core library implemented in Ruby and from JRuby, TruffleRuby took the parser, encodings, regular expression to produce TruffleRuby. So those three took that kind of fork.

> LRBB prototyped some ideas but then fed into YARV MJIT. RTL MJIT was the first version of MJITs that used a different architecture to YARV MJIT, both of these generated C code as their back end. So RTL MJIT fed into YARV MJIT. LLRB and  RTL MJIT are now discontinued, but the author of RTL MJIT building another just in time compiler with an MRI called MIR MJIT.

# Deep Dive into Hokstad

![](https://github.com/Selesfia/sp110b/blob/master/3.png)

Hokstad is a compiler from Ruby code ahead of time down to our machine code and we can use these process flow diagrams to understand what these compilers do. Hokstad takes Ruby source code, scans it, and produce tokens that goes through a parser, which produces an AST(Abstract Syntax Tree). That is a data structure for representing programs and goes through a pre-processor and it goes into a generator which generate machine code and it talks to register cache in order to do that. Registers are bits of memory inside processor haedware that can store value. It generates assembly code, and the system assembler and linker runs to produce an actual executable. Hokstad is the simplest Ruby compiler.

# Deep Dive into Rubinius

![](https://github.com/Selesfia/sp110b/blob/master/4.png)

In Rubinus you have your Ruby code lexed in the same way to produce a stream of tokens and the parsed. This uses a sub project to Rubinius called Rubinius Melbourne and produces a c++ data structure that is an AST, and then converted using another Rubinius library to a Ruby data structure. Then it compiled down to a bytecode. This gives us a bytecode format, like YARVs bytecode that runs in Rubinius interpreter. When a method been called a certain number of times, it reached a compilation threshold. Then it asynchronously starts the compilation process. It gets translated into LLVM, LLVM IR which is a version of the pseudo machine code. This talks to some processes like the inliner which takes method that are called in the Ruby code and insert them into the core site directly. It then runs a series of LLVM optimization passes and there is some custom LLVM passes as well. Rubinius team extended LLVM to write special optimizations which understood how Ruby worked and therefore particularly useful for optimizing Ruby. Then it is generated to machine code by LLVM and install code within the process. If the optimization is proven valid, it can deoptimize back to another interpreter and then back into the main interpreter. The uncommon interpreter is designed to recover from code needing to be interpreted again.

# Simple Ruby Code

> puts "Hello World". Output : `Hello World`
> while loop. # Ruby program to illustrate 'while' loop
	
```
# variable x
x = 4
	
# using while loop
# here conditional is x i.e. 4
while x >= 1
	
# statements to be executed
puts "Linux"
x = x - 1
	
# while loop ends here
end
```
Output : 
```
Linux
Linux
Linux
Linux
```
<p>To download Ruby on Linux type `sudo apt install ruby-full` on terminal.</p>
<p>[Ruby](https://www.ruby-lang.org/en/downloads/)</p>

Reference :
<p>https://developer.oracle.com/ruby/what-is-ruby/</p>
<p>https://www.youtube.com/watch?v=Zg-1_7ed0hE</p>
<p>https://www.geeksforgeeks.org/ruby-tutorial/</p>