Wouldn't it be easier, and maybe even more efficient if Scyndi could just interface with the target language?

Well as a matter of fact it can, however due to a few errors in the original setup (sorry), it only works fine if you translate the source to the language in mind only.

Of course you can use a "PureCode" to make a call to "alert" when you want a popup text in a JavaScript output program, but is that the most efficient way to go? It would in the translation force you to make a function calling another function. Mesa not like. And mesa don't have to.

~~~Pascal
Program AlertImport

Import "alert" Void Alert String

Procedure Main
     Alert "Hello World" { Now this line will translate to >> alert("Hello World"); << }
End
~~~

Yes, it's that easy! Let's break it down...

"Import" tells Scyndi to import an identifier from the target language. The string next will contain the identifier itself... Please note you can do it as a simple word, but, especially when the target language is case sensitive (which most languages unfortunately are) that will make spook things up, so a constant string works best. Then "Void" is the equivalent of "Procedure" so Scyndi now knows that it's a procedure, next the name of the Scyndi function, and "String" means that it takes one parameter which is a string. An identifier name for that parameter is not required, since JavaScript already has that.

Another example

~~~Pascal
Program Demo

PureCode "WebJS","function sum(a,b,c) { return a+b+c }"
Import "sum" Function Sum:Integer Integer,Integer,Integer
Var U:Integer
Begin
    U = Sum(1,2,3)
    WriteLn U
End
~~~

Can we also do variables?
~~~Pascal
Program Demo
PureCode "WebJs","let a=1"
Import "a" VAR A:Integer
Begin
   WriteLn A
   A = 20
   WriteLn A
End
~~~

Cool enough?