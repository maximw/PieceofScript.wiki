## Variables related
**toBool**($var) <i>Boolean</i> - conversion to Boolean

**toNumber**($var) <i>Number</i> - conversion to Number

**toString**($var) <i>String</i> - conversion to String

**toDate**($var) <i>Date</i> - conversion to Date

**unset**($var) <i>Null</i> - удаляет переменную из контекста или элемент из массива.

**similar**($var, $sample) <i>Boolean</i> - возвращает <i>true</i>, если аргементы имеют одинаковый тип, если <i>$var</i> - массив, то все строковые ключи, которые есть в <i>$sample</i>, должны быть в <i>$var</i>, при этом типы соответсвующих элементов должны совпадать. Другими словами, элементы массива <i>$var</i> являются подмножеством элементов <i>$sample</i>.

<b>identical</b>($var, $sample) <i>Boolean</i> - аналог <i>similar()</i>, с дополнительным обрантым условием, в случае массивов, все строковые ключи в <i>$var</i> должны быть и в <i>$sample</i>. Другими словами элементы массива <i>$var</i> равны элементам массива <i>$sample</i> с точностью до типа элемента.

## Numbers related
**round**($number, $precision = 0) <i>Number</i> - обычное округление до нужной точности.
**floor**($number, $precision = 0) <i>Number</i> - округление вниз до нужной точности.
**ceil**($number, $precision = 0) <i>Number</i> - округление вверх до нужной точности.
**max**($number1, $number2, ... $numberN) <i>Number</i> - максимальное из переданных чисел.
**min**($number1, $number2, ... $numberN) <i>Number</i> - минимальное из переданных чисел.

<h4>Работа со строками:</h4>
<b>length</b>($string) <i>Number</i> - длина строки в кодировке UTF-8.
<b>regex</b>($string, $regex) <i>Boolean</i> - проверка строки на <a href="http://php.net/manual/en/pcre.pattern.php">регулярное выражение</a>.
<b>regexMatch</b>($string, $regex) <i>Array</i> - вернет массив совпадений с группами регулярки <i>$regex</i>.


<h4>Обработка массивов:</h4>
<b>size</b>($array) <i>Number</i> - количество элементов массива.
<b>keys</b>($array) <i>Array</i> - список ключей массива.
<b>slice</b>($array, $offset, $length) <i>Array</i> - часть массива от $offset длиной $length (<a href="http://php.net/manual/en/function.array-slice.php">подробнее</a>).

<h4>Обработка дат:</h4>
<b>dateFormat</b>($date, $format) <i>String</i> - форматирование даты (<a href="http://php.net/manual/en/datetime.formats.php">подробнее</a>).

<h4>Генерация случайных тестовых данных:</h4>
<b>Random\Date</b>($min, $max, $withTime) <i>Date</i> - случайная дата от $min до $max включительно, если $withTime = true, то будет и случайное время, иначе полночь.
<b>Random\Choice</b>($value1, $weight1, $value2, $weight2,...  $valueN, $weightN) - можно передать любое четное количество аргументов, вернет $valueN c вероятностью  $weightN / "сумма всех весов"
<b>Faker\Integer</b>($min, $max) <i>Number</i> - случайное целое от $min до $max включительно
<b>Faker\Char</b>($min, $max) <i>String</i> - случайный символ от $min до $max включительно
<b>Faker\String</b>($min, $max) <i>String</i> - случайную строку из символов a-z дилной от $min до $max включительно
<b>Faker\Name</b>() <i>String</i> - случаное имя
<b>Faker\Email</b>() <i>String</i> - случайный email