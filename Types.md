# Strings
Strings are sequence of UTF-8 characters. 
String constant can by specified by enclosing it in double quotes ".
 
To specify a literal double quote, escape it with a backslash (\\). To specify a literal backslash, double it (\\\\). All other instances of backslash will be treated as a literal backslash: this means that the other escape sequences you might be used to, such as \r or \n, will be output literally as specified rather than having any special meaning.  


## Conversion

### To boolean
Empty string is converted to _false_, non-empty string to _true_ 

### To integer or float
According [PHP rules](http://php.net/manual/en/language.types.string.php#language.types.string.conversion)  

### To date
Accorting to [PHP DateTime formats](http://php.net/manual/en/datetime.formats.php).

### To array

## Operations

When string is the first operand

    | Operation | String | Integer | Float | Boolean | Array | Null | Date |
    |------------|------------|------------|------------|------------|
    | FOLLOW | 1 | Alice | Bob | Alice follows Bob |
    | FOLLOWED_BY | 2 | Bob | Alice | Bob is followed by Alice |
    | BLACKLIST | 4 | Alice | Bob | Alice add Bob to black list |
    | BLACKLISTED_BY | 8 | Bob | Alice | Bob is added to black list by Alice |
    | FOLLOW_REQUEST | 16 | Alice | Bob | Alice request Bob's permission to follow him |
    | FOLLOW_REQUESTED_BY | 32 | Bob | Alice | Bob got request from Alice to follow him |
