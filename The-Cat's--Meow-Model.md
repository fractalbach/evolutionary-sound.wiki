

# The *Cat's Meow* Model

We call to order feline meeting #`REDACTED`. Topic:🐈:📣:🍴.

We are gathered here today to discuss the recent discoveries made by `REDACTED` upon the subject of feline-human interactions.  This study has proven successful in preliminary trials in the collection of edible resources, and has the potential for extended applications.  We are here to discuss these findings.

A certain cat likes to meow whenever she wants food, or to get a certain human's attention for some reason.  The first discovery was that the human is able to hear sound.  The second discovery is that the human responds more to certain sounds than to others.  The third discovery was that the human is more likely to do what you want if they respond positively to the sound. 



~~~
+----------------------+++-------------------------+ 🐈 
|   Operation : Meow          by Anonymous Cat     | 😼
+----------------------+++-------------------------+ 😹 

> ______________________________
>  BEGIN  generate meow 
> ==============================

DEFINE:           Base Meow    <-    sound reproducible by cat.
DEFINE:           Aspect(s)    <-    location(s) in sound.
DEFINE:           Modification <-    change in Base Meow.

READ MEMORY:      Remember a Meow that worked last time.  
                  If none, create something at random
ACTION:           Randomly create an Aspect and Modification
FUNCTION:         (Base Meow, Aspect, Modification) -> (New Meow)
WRITE MEMORY:     Remember the modification.  
                  ready to begin testing New Meow.

> _______________________________
>  BEGIN test human
> ===============================
 
ASK QUESTION:     How does the human respond to our modified meow?

Case 1: Inaudible & Response == None
Result: Either human did not hear, or chose not to respond.
Action: Retry meow, same base.

Case 2: Audible & Response == None
Result: Undefined result.  Observations confirms that human heard meow,
        It is likely that the human chose not to respond.
Action: Retry meow, same Base Meow.

Case 3: Audible & Response == Negative
Result: our response was confirmed audible,
        but the human does not wish us to do this sound.
Action: IF   : ( human actions == cat goals  ) : Retry meow.
        IF   : ( human is misbehaving        ) : Save Modification and Continue.
        ELSE : Save Modification and Retry Meow.

Case 4: Audible & Response == Positive
Result: Human satisfaction levels noticeably increase! 
        Identified a highly useful sound pattern!
Action: Save Modification Pattern
        Detect further human responses.
        IF   : ( human actions == cat goals ) 
        THEN : Save New Meow = Base Meow + Modification 
               Proceed to -> Head Rub Protocol.


~~~