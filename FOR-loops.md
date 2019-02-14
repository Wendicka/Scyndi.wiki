Scyndi supports FOR, FORU and FOREACH loops, although the latter is part of a part that is not yet fully functional in Scyndi, so I'll get into the deep of that once that has reached my satisfaction!


Regular For-Loops may have a kind of an odd syntax in Scyndi, but it works ;)
~~~Pascal
Program OneTillTen
Begin
 For i,1,10
     WriteLn i
 end
End
~~~

The basic syntax is as follows:
~~~
For <indexvariable>,<Start Value>,<End Value>,[ <Step Value> ]
~~~
The index variable is declared by "FOR" as a local integer, and can only be used inside the FOR loop. 1 is the start value in the example above,ten the end value, so basically the code above will show the numbers one till ten (When no step value is given, Scyndi will just assume it to be 1).

FORU means "FOR UNTIL", and although its syntax is the same as FOR, there is a slight difference.
~~~Pascal
Program FORU_TEST
Begin
  Foru i,1,10
       WriteLn i
  End
End
~~~

This will list the numbers from 1 till 9 and not till 10, as the loop ends immediately when 'i' passes 10. Yes, this can be useful ;)