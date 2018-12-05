Dates is wrapped PHP [DateTime](http://php.net/manual/en/class.datetime.php)

#### Conversion to other types and unary operations

Type | Description
--- | ---
 String | According to date_format_string in config 
 Number |  As timestamp
 Boolean | True 
 Array | Error 
 Null | Error
 Date | -
 ! | False 
As array key | According to date_format_key in config

#### Operations with other types
<code>\<Date\>**op1** **\<operation\>** \<type\>**op2**</code>

operation\type | String | Number | Boolean | Array | Null | Date
--- | --- | --- | --- | --- | --- | --- 
\+|Convert op |- |Error |Error |Error |Error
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
