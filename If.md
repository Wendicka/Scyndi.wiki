The "If" keyword is just easy as pie

~~~Pascal
Program IfIsGood
var a:integer = 1
Begin
   if a==1
      WriteLn "One"
   elseif a==4
      WriteLn "Four"
   else
      WriteLn "Not One or Four"
   end
end
~~~

However this works too:
~~~Pascal
Program IfIsGood
var a:integer = 1
Begin
   if a=1
      WriteLn "One"
   elseif a=4
      WriteLn "Four"
   else
      WriteLn "Not One or Four"
   end
end
~~~

Yes, "==" and "=" have the same effect in Scyndi when checking a boolean expression. And I do hear C-junkies grunt, as they could already conclude that defining a variable inside an if-statement is therefore not possible in Scyndi, and yes, I did it on purpose for two reasons.
1. Not all target language support his, so this was the easier way, anyway
2. This particular behavior of C makes it very easy to write buggy code of which you can never find where it went wrong, and at least now Scyndi is protected against it. It's pretty dirty coding anyway!

Now as you can see, Scyndi does not take brackets in the "if" statement nor the keyword "then"... This can look a bit odd to you, when you want everything in the if statement to be on one line, but as the only altnernative for a new line is the semi-colon in Scyndi, then yes your code can look like THIS:

~~~Pascal
Program IfIsGood
var a:integer = 1
Begin
   if a=1; WriteLn "One"; elseif a=4; WriteLn "Four"; else; WriteLn "Not One or Four"; end
end
~~~


Well and now with a few operators:
~~~Pascal
Program Demo
var a:integer=1
Begin
    if a=1; WriteLn "One"; end
    if not a=1; WriteLn "Not One"; end
    if a!=1; WriteLn "Not one"; end
    if a<>1; Writeln "Not one"; end { Same effect as != }
    if a=1 or a=2; WriteLn "Lower than three"; end
    if a=1 and a=2; WriteLn "Never gonna happen"; end
end
~~~

One note. Scyndi translates as literally as possible when it comes to Boolean expressions, and some languages can get a bit of trouble there.
"a=1 or a=2" is in C handled as "(a=1) or (a=2)" but in Pascal as "a=(1 or a)=2" and that can lead to pretty funny results. If you are writing Scyndi code for multiple targets some care on this can be required. Most target languages follow the way C does it, so mostly there's no danger. ;)
