# GCC

GCC stands for GNU Compiler Collection; GDB is the GNU debugger.

# How to Install GCC Compiler and Run C Codes in VSCode

1. Download the GCC compiler [here](https://www.bing.com/ck/a?!&&p=30ed3216fdf9ea7999000f125a8b48861e2d045344d2b12f804a56b862e2aa81JmltdHM9MTY1NTI4MTMyMyZpZ3VpZD1jMmEwMDllNy1jYzUyLTQ2NWItYjNkNC00YjA1NTQxYzY5ODAmaW5zaWQ9NTE3OA&ptn=3&fclid=3c121a58-ec84-11ec-9312-2074bf8c3ba9&u=a1aHR0cHM6Ly9zb3VyY2Vmb3JnZS5uZXQvcHJvamVjdHMvbWluZ3cv&ntb=1) and then install it.
2. Choose your installation directory.
3. Check the package for GNU C compiler (mingw32-gcc-bin), after that go to Installation and click apply change.

![](https://github.com/Selesfia/sp110b/blob/master/8.png)

4. Open VSCode, and create your workspace. Download [C/C++](https://github.com/Selesfia/sp110b/blob/master/6.png) and [code runner](https://github.com/Selesfia/sp110b/blob/master/7.png) extension at VSCode.
5. Create file [Test.c](https://github.com/Selesfia/sp110b/blob/master/Test.c) and try to run the code. If it's not working then it's because you haven't add the path variable. Go to Edit The System Environment Variables on Windows. 
6. Go to Environment Variables -> path -> Edit > Add the MingW file path address(for me it's "C:\MinGW\bin")  -> Click OK.

![](https://github.com/Selesfia/sp110b/blob/master/5.png)

Reference :
> https://www.bing.com/videos/search?q=gcc+in+visual+studio+code&docid=608009344739472228&mid=4795BAD34B38AB26AF964795BAD34B38AB26AF96&view=detail&FORM=VIRE