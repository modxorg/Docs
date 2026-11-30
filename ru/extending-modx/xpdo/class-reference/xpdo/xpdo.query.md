---
title: "xPDO.query"
description: "Выполняет инструкцию SQL, возвращая набор результатов в виде объекта PDOStatement."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.query"
---

## xPDO::query

**Совет.** Подходит для отчётов: не нужно описывать запрос в синтаксисе xPDO.

## Синтаксис

```php
\PDOStatement|false query (string $statement)
```

> `$statement`

Оператор SQL для подготовки и выполнения. Данные внутри запроса должны быть [правильно экранированы](http://php.net/manual/en/pdo.quote.php).

## Примеры

### Выберите одну запись

Обычно данные из встроенных таблиц MODX извлекают через [getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject") или [getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection"). Здесь показан запрос для одной строки:

```php
$result = $modx->query("SELECT * FROM modx_users WHERE id=1");
if (!is_object($result)) {
   return 'No result!';
}
else {
   $row = $result->fetch(PDO::FETCH_ASSOC);
   return 'Result:' .print_r($row,true);
}
```

`PDO::FETCH_ASSOC` возвращает ассоциативный массив:

```php
Array
(
    [id] => 1
    [username] => my_user
    [password] => xxxxxxxxxxxxxxxxxxx
    // ...
)
```

Без него результат содержит как ассоциативные, так и числовые ключи:

```php
Array
(
    [id] => 1
    [0] => 1
    [username] => my_user
    [1] => my_user
    [password] => xxxxxxxxxxxxxxxxxxxxxxx
    [2] => xxxxxxxxxxxxxxxxxxxxx
    // ...
)
```

### Объединение методов в цепочку

`query()` возвращает `PDOStatement`, поэтому методы PDO можно вызывать цепочкой:

```php
$row = $modx->query("SELECT * FROM cms_users WHERE id=1")->fetch();
```

При ошибке `query()` возвращает `false`; если запрос может не выполниться, проверьте результат перед цепочкой.

### Выбор нескольких записей

PDO загружает строки по одной, поэтому результат нельзя вывести сразу — его перебирают циклом:

```php
$results = $xpdo->query("SELECT * FROM some_table");
while ($r = $results->fetch(PDO::FETCH_ASSOC)) {
        print_r($r); exit;
}
```

### Цитирование входов

Для запросов на основе пользовательского ввода [экранируйте](http://php.net/manual/en/pdo.quote.php) входные строки:

```php
$username = $modx->quote($username);
$sql = "SELECT * FROM modx_users WHERE username = $username";
$result = $modx->query($sql);
$row = $result->fetch(PDO::FETCH_ASSOC);
return print_r($row,true);
```

Второй аргумент `quote()` задаёт тип параметра:

-   `PDO::PARAM_INT` — целые числа;
-   `PDO::PARAM_STR` — строки (по умолчанию).

```php
$id = $modx->quote(1, PDO::PARAM_INT);
$sql = "SELECT * FROM cms_users WHERE id = $id";
$result = $modx->query($sql);
$row = $result->fetch(PDO::FETCH_ASSOC);
return print_r($row, true);
```

### Выбор коллекции

Запрос для нескольких строк; для таблиц MODX обычно используют [getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection"):

```php
$output = '';
$sql = "SELECT * FROM modx_users";
foreach ($modx->query($sql) as $row) {
    $output .= $row['username'] .'<br/>';
}
return $output;
```

`fetchAll()` возвращает массив записей:

```php
$output = '';
$sql = "SELECT * FROM modx_users";
$result = $modx->query($sql);
$data = $result->fetchAll(PDO::FETCH_ASSOC);
return $data;
```

### Fetch Style

В <http://php.net/manual/en/pdostatement.fetch.php> перечислены константы, определяющие формат результата:

-   `PDO::FETCH_ASSOC`: возвращает массив с ключами — именами столбцов из набора результатов.
-   `PDO::FETCH_BOTH` (по умолчанию): возвращает массив с ключами — именами и номерами столбцов, нумерация с 0.
-   `PDO::FETCH_BOUND`: возвращает `TRUE` и присваивает значения столбцов переменным PHP, привязанным через `PDOStatement::bindColumn()`.
-   `PDO::FETCH_CLASS`: возвращает новый экземпляр запрошенного класса, сопоставляя столбцы с именованными свойствами. Если `fetch_style` включает `PDO::FETCH_CLASSTYPE` (например, `PDO::FETCH_CLASS | PDO::FETCH_CLASSTYPE`), имя класса берётся из значения первого столбца.
-   `PDO::FETCH_INTO`: обновляет существующий экземпляр запрошенного класса, сопоставляя столбцы с именованными свойствами.
-   `PDO::FETCH_LAZY`: объединяет `PDO::FETCH_BOTH` и `PDO: FETCH_OBJ`, создавая имена переменных объекта по мере доступа.
-   `PDO::FETCH_NUM`: возвращает массив с ключами — номерами столбцов, начиная с 0.
-   `PDO::FETCH_OBJ`: возвращает анонимный объект со свойствами, соответствующими именам столбцов.


### Подготовленные заявления

-   <http://php.net/manual/en/pdo.prepare.php>
-   <http://php.net/manual/en/pdostatement.execute.php>

## Смотрите также

-   [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
-   [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
-   [xPDO.getObjectGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getobjectgraph "xPDO.getObjectGraph")
-   [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
-   [xPDO.getCollectionGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollectiongraph "xPDO.getCollectionGraph")
-   [xPDO.getIterator](extending-modx/xpdo/class-reference/xpdo/xpdo.getiterator "xPDO.getIterator")
-   [xPDO](extending-modx/xpdo "xPDO")
