CSS Grid Layout 

a 2-dimensional system, meaning it can handle both columns and rows,

Regex 

**Anchors - ^ and $**
^ - starts with 
$ ends with 

**Qualifies - * + ? and {} **

* matches a string followed by zero or more 
+ matchs a string that is followed by one or more 
? matches a string followed by zero or one
{} matches a string followed by a specific amount - example {2} matches 2

**Or operator = | or []**
both operate the same 

**Character classes - \d\w\s and .**

\d matches a single character that is a digit 
\w matches a word character
\s matches a whitespace character 
. matches any character
\D matches a single =non-digit character 
MUST ESCAPE THESE WITH a \ 

**Group and capturing = ()**
() - parentheses create a capturing group with a value
(?:) - using ?: disables the capturing group 
?<foo>bc - using ?<foo> we put a name to the group 

**Bracket expressions - []**

[abc} - matches a string that has either a or ab or ac 
[a-c] = same as above 

**Greedy and lazy match**

<.+?> - matches any character on or more times inside < and  > 

**Boundaries - \b and \B**

\b \b perfors a whole words only search

\B \B matches only if the pattern is fully surrounded by word charaters 





