***
#### Conversion to other types

Type | Description
--- | ---
 String | Error 
 Number |  Error
 Boolean | -
 Array | Error 
 Null | Error
 Date | Error

***
#### Operations with other types
<code>\<integer\> op1 \<operation\> \<type\> op2</code>

operation\type | String | Number | Boolean | Array | Null | Date
--- | --- | --- | --- | --- | --- | --- 
\+|Convert op2 to Boolean |Convert op2 to Boolean |- |Error |Error |Error
\-|Error |Error |Error |Error |Error |Error 
\*|Error |Convert op2 to Boolean |- |Error |Error |Error
/ |Error |Error |Error |Error |Error |Error 
^ |Error |Error |Error |Error |Error |Error 
== |Convert op2 to Boolean |Convert op2 to Boolean |Error |Error |Error |Error
!= |Convert op2 to Boolean |Convert op2 to Boolean |Error |Error |Error |Error
\> |Convert op2 to Boolean |Convert op2 to Boolean |Error |Error |Error |Error
\< |Convert op2 to Boolean |Convert op2 to Boolean |Error |Error |Error |Error
\>= |Convert op2 to Boolean |Convert op2 to Boolean |Error |Error |Error |Error
\<= |Convert op2 to Boolean |Convert op2 to Boolean |Error |Error |Error |Error
\|\| |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean
&& |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean
! |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean
