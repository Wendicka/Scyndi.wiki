Variables are declared in "VAR" blocks, or in "VAR" lines. Any variable declared outside the scope of a procedure/function is taken as a global, any variable declared within such a scope as a local. 

NOTE: Any variable used as the key/index variable of a FOR-loop will always be local inside the scope the FOR-instruction creates. This because Lua for example (which is one of the default output languages) always takes it that way, and besides, I would recommend anybody to use locals for that only in order to keep your code clean :P

~~~Pascal
Program HelloWorld
Var
    Hello:String = "Hello"
    World:String = "World"
end

Procedure Main
    WriteLn Hello,World
end
~~~

Now Scyndi has only a few basic types. String, Integer, Float and Boolean. When it comes to Integer and Float Scyndi is by default always set to pick the highest variant that is common. So "Integer" can be seen as an "Int64" (at least on the moment this document was written). Scyndi was most of all designed with easiness in mind and not really for the best hardware performance, although I cannot rule out this may change in future versions.

Now the program below shows a few ways to define a variable
~~~Pascal
Program Demo
Var I:Integer
Begin
   I:=1    {Definition Pascal Style, do not confuse with the declare-and-define setup Go uses!}
   WriteLn I
   I=2     {The more common style, has the same effect as := actually}
   WriteLn I
   I++     {C style +1 form is supported, oh yeah}
   WriteLn I
   I+=1    {This works too}
   WriteLn I
End
~~~
