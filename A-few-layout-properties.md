A basic Scyndi program can look like this:

~~~Pascal
Program HelloWorld

Procedure Main
    WriteLn "Hello World"
End
~~~

- Scyndi is case INSENSITIVE. So "End" is the same as "end" and the same as "END" or whatever.
- The Main procedure is very much the equivalent to the "int main(void)" function in C, however it doesn't take parameters, and it doesn't return stuff.
- Now in Scyndi a procedure or function always starts a scope, and keywords like "If" and "While" etc, also will do so, and you can end them all with the "End" command.
- As you can see Scyndi does NOT require a semi-colon after each line, as each line starts a new instruction. If you put multiple instructions on one line, a semi-colon will be required.
- In a program the procedure "Main" start can also be replaced with "Begin", as a kind of a wink to Pascal which was a bit of the basis on which I designed Scyndi. So this will have the same effect
~~~Pascal
Program Hello World
Begin
     WriteLn "Hello World"
End
~~~
- Alternatively some keywords have alternatives. "Procedure" can also be written as "Proc" for short, and (with a wink to the C language) the "void" will also function as a procedure. For functions which do have to return a value, the official keyword is "Function", but "Func" can also be used for short or "Def" (with a wink to old BASIC versions and Python).

