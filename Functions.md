Scyndi uses two kinds of functions. Functions and procedures. Functions must return a value, and procedures may not. Now Scyndi is not very strict itself whether or not a function has returned a value, but target languages can be. Procedures cannot return a value.

The syntax to declare a procedure
1. Procedure \<Procedurename> \<parameter1>:\<type1>[....]
2. Proc \<Procedurename> \<parameter1>:\<type1>[....]
3. Void \<Procedurename> \<parameter1>:\<type1>[....]

Whether you use "Procedure","Proc" or "Void" doesn't matter at all, Scyndi will recognize them all the same.

~~~Pascal
Program f

procedure Sum3 a:integer, b:integer, c:integer
    var d
    d:=a+b+c
    writeln d
end

procedure main
    Sum3 1,2,3
end
~~~

And now as a function. The syntax is almost the same as a procedure, only now a type for the function name is required, and a "return" statement.
1. Function \<FuncName>:\<FuncType> \<para1>:\<paratype1>[....]
2. Func \<FuncName>:\<FuncType> \<para1>:\<paratype1>[....]
3. Def \<FuncName>:\<FuncType> \<para1>:\<paratype1>[....]

~~~Pascal
Program f

Function Sum3:Integer a:integer, b:Integer, c:integer
     var d
     d:=a+b+c
     return d
end

procedure main
    WriteLn Sum3(1,2,3)
end
~~~


Scyndi DOES accept optional parameters (yes, even when the target language doesn't).
~~~Pascal
Program f
rogram f

procedure Sum3 a:integer, b:integer=0, c:integer=0
    var d
    d:=a+b+c
    writeln d
end

procedure main
    Sum3 1
    Sum3 1,2
    Sum3 1,2,3
end
~~~


Infinite parameters are supported as well (although not fully stable)
~~~Pascal
Program Yeah

Procedure sum a:...integer
    var d:integer = 0
    foreach a,i
        d += a[i]
    end
end

begin
  sum 1,2,3,4
end
~~~
Not yet the most recommended approach (unless you work with purecode in which is works pretty well), and also mind that the foreach syntax is not yet fully set, so it can change a lot.
