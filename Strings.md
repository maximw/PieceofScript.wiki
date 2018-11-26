# Strings
Strings are sequence of UTF-8 characters. 
String constant can by specified by enclosing it in double quotes ".
 
To specify a literal double quote, escape it with a backslash (\\). To specify a literal backslash, double it (\\\\). All other instances of backslash will be treated as a literal backslash: this means that the other escape sequences you might be used to, such as \r or \n, will be output literally as specified rather than having any special meaning.  

#### Conversion to other types and unary operations

Type | Description
--- | ---
 String | -
 Number |  According to [PHP rules](http://php.net/manual/en/language.types.string.php#language.types.string.conversion)
 Boolean | False if empty string "", else True 
 Array | Error 
 Null | Error
 Date | Accorting to [PHP DateTime formats](http://php.net/manual/en/datetime.formats.php)
 ! | True if ecmpy string "", else False 
As array key | As is
***
#### Operations with other types
<code>\<string\>**op1** **\<operation\>** \<type\>**op2**</code>
{|
!Operation \ with:
!String
!Integer
!Float
!Boolean
!Array
!Null
!Date
|-
| +
|Concatenation
|Convert to number and sum
|Convert to number and sum
|Convert to boolean and "||"
|Error
|Error
|Error
|-
| -
|Error
|Convert to number and subtract
|Convert to number and subtract
|Error
|Error
|Error
|Error
|-
|<nowiki>*</nowiki>
|Error
|Convert to number and multiply
|Convert to number and multiply
|Convert to boolean and "&&"
|Error
|Error
|Error
|-
| /
|Error
|Convert to number and divide
|Convert to number and divide
|Error
|Error
|Error
|Error
|-
| ^
|Error
|Convert to number and exponent
|Convert to number and exponent
|Error
|Error
|Error
|Error
|-
| =
|True if strings are equal
|Convert to number and compare
|Convert to number and compare
|Error
|Error
|Error
|Error
|-
| !=
|Lexicographical compare
|Convert to number and compare
|Convert to number and compare
|Error
|Error
|Error
|Error
|-
| >
|Lexicographical compare
|Convert to number and compare
|Convert to number and compare
|Error
|Error
|Error
|Error
|-
| <
|Lexicographical compare
|Convert to number and compare
|Convert to number and compare
|Error
|Error
|Error
|Error
|-
| >=
|Lexicographical compare
|Convert to number and compare
|Convert to number and compare
|Error
|Error
|Error
|Error
|-
| <=
|Lexicographical compare
|Convert to number and compare
|Convert to number and compare
|Error
|Error
|Error
|Error
|-
| <nowiki>||</nowiki>
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|-
| &&
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|-
| !
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|Convert to boolean
|-
|}