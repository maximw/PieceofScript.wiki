## Variables related
**toBool**($var) <i>Boolean</i> - conversion to Boolean

**toNumber**($var) <i>Number</i> - conversion to Number

**toString**($var) <i>String</i> - conversion to String

**toDate**($var) <i>Date</i> - conversion to Date

**unset**($var) <i>Null</i> - remove variable from context or removes element of array.

**similar**($var, $sample) <i>Boolean</i> - return <i>true</i>, if arguments are the same scalar type. If <i>$var</i> is an Array, all the string keys in <i>$sample</i>, have to exists in <i>$var</i> with the same type.

<b>identical</b>($var, $sample) <i>Boolean</i> - more strict <i>similar()</i>, with additional backward condition that all string keys in <i>$var</i> have to exists in <i>$sample</i>. In other words, all the elements of <i>$var</i> have pair in <i>$sample</i> with the same type.

## Numbers related
**round**($number, $precision = 0) <i>Number</i> - обычное округление до нужной точности.

**floor**($number, $precision = 0) <i>Number</i> - округление вниз до нужной точности.

**ceil**($number, $precision = 0) <i>Number</i> - округление вверх до нужной точности.

**max**($number1, $number2, ... $numberN) <i>Number</i> - максимальное из переданных чисел.

**min**($number1, $number2, ... $numberN) <i>Number</i> - минимальное из переданных чисел.

## String related

<b>length</b>($string) <i>Number</i> - return string length in UTF-8 encoding.

<b>regex</b>($string, $regex) <i>Boolean</i> - проверка строки на <a href="http://php.net/manual/en/pcre.pattern.php">регулярное выражение</a>.

<b>regexMatch</b>($string, $regex) <i>Array</i> - вернет массив совпадений с группами регулярки <i>$regex</i>.

**toLower**($string) <i>String</i> - Makes a string lowercase in UTF-8 encoding

**toUpper**($string) <i>String</i> - Makes a string lowercase in UTF-8 encoding

**replaceString**($searchFor, $replaceWith, $inString) <i>String</i> - Replace $searchFor with $replaceWith in $inString

**findString**($searchFor, $inString, $offset) <i>Number</i> or _Boolean_ - Find position $searchFor in $inString from $offset position, or false if not found.

## Array related

<b>size</b>($array) <i>Number</i> - returns array size

<b>keys</b>($array) <i>Array</i> - return array keys

<b>slice</b>($array, $offset, $length) <i>Array</i> - return _$length_ elements of array started from $offset  (<a href="http://php.net/manual/en/function.array-slice.php">details</a>).

<h4>Обработка дат:</h4>
<b>dateFormat</b>($date, $format) <i>String</i> - format Date (<a href="http://php.net/manual/en/datetime.formats.php">details</a>).

<h4>Random and Faker:</h4>
<b>Random\Date</b>($min, $max, $withTime) <i>Date</i> - случайная дата от $min до $max включительно, если $withTime = true, то будет и случайное время, иначе полночь.

<b>Random\Choice</b>($value1, $weight1, $value2, $weight2,...  $valueN, $weightN) - можно передать любое четное количество аргументов, вернет $valueN c вероятностью  $weightN / "сумма всех весов"

<b>Faker\Integer</b>($min, $max) <i>Number</i> - случайное целое от $min до $max включительно

<b>Faker\Char</b>($min, $max) <i>String</i> - случайный символ от $min до $max включительно

<b>Faker\String</b>($min, $max) <i>String</i> - случайную строку из символов a-z дилной от $min до $max включительно

<b>Faker\Name</b>() <i>String</i> - случаное имя

<b>Faker\Email</b>() <i>String</i> - случайный email
