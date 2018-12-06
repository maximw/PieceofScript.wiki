Arrays are very similar to [PHP Arrays](http://php.net/manual/en/language.types.array.php)

In case of non-negative integer or _/[a-z][a-z0-9\_]*/i_-string keys, dot-notation can be used to access array element:
`$array.element.10`

Also the _array[key]_ syntax is possible.
`$array["element name"][$i + 1]`

***
#### Conversion to other types and unary operations

Type | Description
--- | ---
 String | Error
 Number |  Error
 Boolean | If empty array True, else False 
 Array | - 
 Null | Error
 Date | Error
 ! | If empty array True, else False
As array key | Error
***
#### Operations with other types
<code>\<array\>**op1** **\<operation\>** \<type\>**op2**</code>

operation\type | String | Number | Boolean | Array | Null | Date
--- | --- | --- | --- | --- | --- | --- 
\+|Error |Error |Error |[Array merge](http://php.net/manual/en/function.array-merge.php) |Error |Error
\-|Error |Error |Error |Error |Error |Error 
\*|Error |Error |Error |Error |Error |Error
/ |Error |Error |Error |Error |Error |Error 
^ |Error |Error |Error |Error |Error |Error 
== |Error |Error |Error |Error |Error |Error
!= |Error |Error |Error |Error |Error |Error
\> |Error |Error |Error |Error |Error |Error
\< |Error |Error |Error |Error |Error |Error
\>= |Error |Error |Error |Error |Error |Error
\<= |Error |Error |Error |Error |Error |Error
\|\| |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean
&& |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean |Convert both to Boolean

Conversion one of operands to other type means that operation will be evaluating after conversion. 
