To specify a Boolean literal, use case-insensitive constants _true_ or _false_.

***
#### Conversion to other types and unary operations

Type | Description
--- | ---
 String | Error 
 Number |  Error
 Boolean | -
 Array | Error 
 Null | Error
 Date | Error
! | -
As array key | Error

***
#### Operations with other types
<code>\<boolean\>**op1** **\<operation\>** \<type\>**op2**</code>

operation\type | String | Number | Boolean | Array | Null | Date
--- | --- | --- | --- | --- | --- | --- 
\+|Error |Error |Error |Error |Error |Error
\-|Error |Error |Error |Error |Error |Error 
\*|Error |Error |Error |Error |Error |Error
/ |Error |Error |Error |Error |Error |Error 
^ |Error |Error |Error |Error |Error |Error 
== |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
!= |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
\> |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
\< |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
\>= |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
\<= |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
\|\| |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean
&& |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean |Convert op2 to Boolean

