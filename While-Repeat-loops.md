Scyndi has no support for the jump instruction, neither is this instruction planned! You simply don't need it!

So looping is the key here.
In this page I'll limit myself to While and Repeat loops. For loops have their own chapter.

~~~Pascal
Program ForAWhile
Var a:Integer
Begin
    a:=0
    While a<=10
        var o:string = "Odd"
        var b:integer
        b = a mod 2
        if b = 0
           o = "Even"
        end
        WriteLn a,o
        a++
    end
end
{ Scyndi's premature state makes that modulo calculation takes a bit of the longer way around in the current version. Sorry! }
~~~

And there's also the repeat/until statement
~~~Pascal
Program ForAWhile
Var a:Integer
Begin
    a:=0
    Repeat 
        var o:string = "Odd"
        var b:integer
        b = a mod 2
        if b = 0
           o = "Even"
        end
        WriteLn a,o
        a++
    Until a>10
end
~~~


In stead of "Until" you can also use the keyword "Forever" in order to cause an infinite loop.