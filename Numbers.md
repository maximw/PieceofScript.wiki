***
#### Conversion to other types and unary operations

Type | Description
--- | ---
 String | As decimal representation of a number 
 Number |  -
 Boolean | False if 0, else True 
 Array | Error 
 Null | Error
 Date | As timestamp with microseconds if case of float
 ! | True if 0, else False 
As array key | As integer key or convert to String key if float
***
#### Operations with other types
<code>\<number\>**op1** **\<operation\>** \<type\>**op2**</code>

operation\type | String | Number | Boolean | Array | Null | Date
--- | --- | --- | --- | --- | --- | --- 
\+| Convert op2 to Number |- |Error |Error |Error |Error
\-|Convert op2 to Number |- |Error |Error |Error |Error 
\*|Convert op2 to Number |- |Error |Error |Error |Error
/ |Convert op2 to Number |- |Error |Error |Error |Error 
^ |Convert op2 to Number |- |Error |Error |Error |Error 
== |Convert op2 to Number |- |Error |Error |Error |Convert op2 to Number
!= |Convert op2 to Number |- |Error |Error |Error |Convert op2 to Number
\> |Convert op2 to Number |- |Error |Error |Error |Convert op2 to Number
\< |Convert op2 to Number |- |Error |Error |Error |Convert op2 to Number
\>= |Convert op2 to Number |- |Error |Error |Error |Convert op2 to Number
\<= |Convert op2 to Number |- |Error |Error |Error |Convert op2 to Number
\|\| |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean
&& |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean

Conversion one of operands to other type means that operation will be evaluating after conversion. 
