***
#### Conversion to other types

Type | Description
--- | ---
 String | As decimal representation of a number 
 Number |  -
 Boolean | False is 0, else True 
 Array | Error 
 Null | Error
 Date | As timestamp with microseconds if case of float

***
#### Operations with other types
<code>\<integer\> op1 \<operation\> \<type\> op2</code>

operation\type | String | Integer | Float | Boolean | Array | Null | Date
--- | --- | --- | --- | --- | --- | --- | --- 
\+| Convert op2 to Number |- |Convert to number |Convert to boolean, OR |Error |Error |Error
\-|Error |Convert to number |- |Error |Error |Error |Error 
\*|Error |Convert to number |- |Convert to boolean, AND |Error |Error |Error
/ |Error |Convert to number |- |Error |Error |Error |Error 
^ |Error |Convert to number |- |Error |Error |Error |Error 
= |True if strings are equal |- |Convert to number |Error |Error |Error |Error
!= |Lexicographical |- |Convert to number |Error |Error |Error |Error
\> |Lexicographical |- |Convert to number |Error |Error |Error |Error
\< |Lexicographical |- |Convert to number |Error |Error |Error |Error
\>= |Lexicographical compare |- |Convert to number and compare |Error |Error |Error |Error
\<= |Lexicographical compare |- |Convert to number and compare |Error |Error |Error |Error
\|\| |Convert both to boolean |Convert both to bool |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean
&& |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean
! |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean |Convert to boolean
