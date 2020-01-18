# The Call Stack
_A call stack is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions_ - what function is currently being run and what functions functions are called from within that function, etc. 

- When a function is called, the interpreter adds it to the call stack and then starts to carry out the function
- Any functions that are called by the OG function are added to the call stack 
-When the current function is finished, it is removed from the call stack

**Asynchronous**
Understanding of the call stack is vital to asynchronous programming. 

LIFO - last in first out 
the last function that gets pushed into the stack is the first to be popped out .

Temporarily store  
When a function is called, the function and its parameters/variables are pushed into the call stack to form a stack from 

**Stack overflow**
Stack overflow occurs when there is a function calls itself without an exit point 

# JavaScript error messages & debugging 
## Types of errors 
### Reference errors 
When you try to use a variable that has not yet been declared 

### Syntax errors 
Occurs when you have something that cannot be parsed in terms of syntax, trailing comma, etc. 

### Range errors
manipulating an object with some kind of length and give it an invalid length 

### Type errors 
Occurs when you try to use incompatible types such as number, string, etc 

## Debugging
Easiest form of debugging is console logging the variables you want to check. 


Notes from class 
