# Evolutionary Sound Wiki

This project is evolving, just like the algorithms that will be used within it!

The overarching goal of the *Evolutionary Sound* Project is to explore the interactions between human and machine in the context of sound, music, and composition.

The Tools will be designed to run in the web browser. 



## Goals

1. Set of tools for sound production
2. Evolutionary algorithms to combine sounds and create new ones
3. Build Server to share sounds and optimize techniques
4. Explore cluster analysis (specifically: finding patterns.)

## Learning Roadmap

Make use of all the available features from the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API).  Learn how they work and include them in some way into the project.

- [ ] Understand the Audio Context and the Audio Nodes
- [ ] Audio Sources
- [ ] Audio Effect Filters
- [ ] Audio Destinations
- [ ] Analysis and Visualizations with [AnalyserNode](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode)
- [ ] Splitting and merging audio channels
- [ ] Audio spatialization
- [ ] Offline/background audio processing
- [ ] .
- [ ] .
- [ ] .



## Components

1. Interfaces
2. ....
3. ....
4.  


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

READ MEMORY:      Remember a Meow that worked last time.  If none, create something at random
ACTION:           Randomly create an Aspect and Modification
FUNCTION:         (Base Meow, Aspect, Modification) -> (New Meow)
WRITE MEMORY:     Remember the modification.  We are now ready to begin testing New Meow.

> _______________________________
>  BEGIN test human
> ===============================
 
ASK QUESTION:     How does the human respond to our modified meow?

Case 1: Inaudible & Response == None
Result: No response.  Either the human does not hear the sound, or has chosen to not respond.
Action: Retry meow, same base.

Case 2: Audible & Response == None
Result: Unclear response.  We know from observation that human heard meow, but chose not to respond.
Action: Retry meow, same base.

Case 3: Audible & Response == Negative
Result: our response was confirmed audible, human does not wish us to do this sound.
Action: IF   : ( current human and cat goals are aligned ) : Retry meow.
        IF   : ( human is misbehaving and needs alert    ) : Save Modification and Continue.
        ELSE : Save Modification and Retry Meow.

Case 4: Audible & Response == Positive
Result: Human satisfaction levels noticeably increase! Identified a highly useful sound pattern!
Action: Save Modification Pattern
        Detect further human responses.
        IF   : ( human actions == cat goals ) : Save New Meow = Base Meow + Modification 
                                              : Proceed to -> Head Rub Protocol.


~~~