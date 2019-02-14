This is basically playing with the true power of the underlying language.

Now no matter how good a transcompiler (which Scyndi technically is) has been set up, the original code can never be as powerful as the target code. When people ask me if a transcompiler translating to C can match the power of C, my standard reply will always be "When you want to full power of C, use C". 

However, that does not mean Scyndi (and any other transcompiler language for that matter) has to be restricted by its own setups. The "PureCode" instruction was set up to allow you to add functionality of the target language which Scyndi lacks for some reason into your Scyndi code.

This web-based source set to output to JavaScript can maybe explain
~~~Pascal
Program HelloOnWeb

Procedure Main
     PureCode "WebJS","alert(\"Hello World\");"
End
~~~

Well, technically this does what the command replies. If you are translating to web-based JavaScript (Which is the "WebJS" translation module in the Scorpion translation tool) then put the "alert" command in the Main procedure. To make it a bit multi-functional


~~~Pascal
Program HelloOnWeb

Procedure Main
     PureCode "WebJS", "alert(\"Hello World\");"
     PureCode "NodeJS","console.log(\"Hello World\");"
     PureCode "Lua",   "print(\"Hello world\");"
     PureCode "C",     "printf(\"Hello world\");" {There is no C module present in Scyndi yet, but if it was, this is what this could look like}
End
~~~

Now all strings in Scyndi are "multi-line" by default, so you do not really have to bother when you have larger blocks of PureCode

~~~Pascal
Program Demo
Procedure Main
     PureCode "Lua","for i=1,10 do
        print(\"Hello World\")
     end"
end
~~~
This will work

Of course, when you have really really large blocks of code to implement, you may want to write it in a 'pure file', (even if only to have a full syntax highlight, to set it all up properly). Scyndi can handle this!

~~~JavaScript
// importme.js
alert("Hello World");
~~~
~~~Pascal
{ Program.ssf }
Program ImportIt
Begin
    PureCode "WebJS","import:importme.js"
End
~~~

## Scyndi variables in Pure-Code blocks

Of course, where it really gets interesting is when you can use variables and functions declared in Scyndi in a PureCode block, however, there is a little rub. As a transcompiling language, Scyndi has different rules and most of all KEYWORDS than the target languages. If you have a variable called "Interface" in your Scyndi source, you could have a little problem when exporting to Pascal as "Interface" is a keyword in Pascal. In order to prevent all this Scyndi sets up an entirely new set of variables in order to make sure such conflicts are very unlikely to happen. There is no 100% guarantee, but it's not likely. For this Scyndi uses the $C{}C$ tags. They can be used anywhere in the PureCode blocks.

~~~Pascal
Program Demo
Var MyName:String = "Jeroen P. Broks"
Begin
   PureCode "Lua","print('My name is '..$C{MYNAME}C$..'.')"
end
~~~
Now "$C{MYNAME}C$" will be replaced by the variable Scyndi uses to translate any call to this variable. Function calls work just the same.
~~~Pascal
Program Demo
Void Hello()
    WriteLn("Hello World")
end

Void Main()
    PureCode "Lua","$C{HELLO}C$()"
End
~~~
- Important to note is that $C{}C$ tags must ALWAYS BE IN FULL CAPS!
- Undeclared identifiers will simply be ignored, so check your spelling twice! (A warning may pop up during compiling though).
- Since Scyndi does not have full understanding of the target language, it blindly assumes the syntax of PureCode blocks is correct. It does also not make any difference from in-strings, out-of-strings, comments etc.




