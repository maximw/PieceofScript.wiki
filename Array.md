Arrays are very similar to [PHP Arrays](http://php.net/manual/en/language.types.array.php)

In case of integer or _[a-z][a-z0-9]*_ string keys, dot-notation can be used to access array element:
`$post.comments.10`
Also the _array[key]_ syntax is possible.
`$post["comments string"][$i + 1]`