Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data 

### Pure functions** 
return the same results if give the same arguments and 
does not cause any observable side effects. 
Do not use global objects that are not passes as a parameter.
Do not modify global objects 
Do not read external files 
They are stable, consistent and predicable and easier to test. 

### Immutability
When data is immutable, its state cannot change after it’s created. If you want to change an immutable object, you can't. Instead you create a new object with a new value. 

### Referential Transparency

If a function consistently yields the same results for the same input, it is referentially transparent 
Pure functions + immutable data = referential transparency  

Functions as first-class entities 
The idea of functions as first-class entities is that functions are also treated as values and used as data.
Functions as first-class entities can:
* refer to it from constants and variables
* pass it as a parameter to other functions
* return it as result from other functions

### Higer order functions 
A function that either: 
* Takes one ore more functions as arguments or 
* returns a function as its result 

 