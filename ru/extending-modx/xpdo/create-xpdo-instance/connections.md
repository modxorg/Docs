---
title: "Подключения к базе данных"
translation: "extending-modx/xpdo/create-xpdo-instance/connections"
---

## Подключения xPDO к базе данных

Подключение к базе данных в xPDO задаётся в конструкторе. Один экземпляр xPDO держит одно подключение, но вы можете создать сколько угодно экземпляров xPDO. Сигнатура конструктора такая:

``` php
function __construct($dsn, $username= '', $password= '', $options= array(), $driverOptions= null)
```

Допустим, вы хотите подключиться к локальной базе `test` на порту 3306 с кодировкой utf-8:

``` php
$dsn = 'mysql:host=localhost;dbname=test;port=3306;charset=utf8';
$xpdo = new \xPDO\xPDO($dsn,'username','password');
```

Чтобы проверить подключение, добавьте строку:

``` php
echo $o=($xpdo->connect()) ? 'Connected' : 'Not Connected';
```

xPDO создаёт объект PDO и подключается к базе только тогда, когда соединение действительно нужно. Благодаря подключению по требованию кэш xPDO работает и без соединения с БД, если все данные уже в кэше.

Подробнее о параметрах см. на странице [Конструктор xPDO](extending-modx/xpdo/create-xpdo-instance "The xPDO Constructor").

После подключения вам нужно [загрузить пакет](extending-modx/xpdo/custom-models/loading-package "Loading Packages").

### Пример подключения

``` php
<?php

define('MODX_CORE_PATH', '/path/to/revo/core/');
define('MODX_CONFIG_KEY','config');
require_once MODX_CORE_PATH . 'model/modx/modx.class.php';

// Критерии для внешней базы данных
$host = 'localhost';
$username = 'your_username';
$password = 'your_password';
$dbname = 'your_database';
$port = 3306;
$charset = 'utf8';

$dsn = "mysql:host=$host;dbname=$dbname;port=$port;charset=$charset";
$xpdo = new \xPDO\xPDO($dsn, $username, $password);

// Проверка подключения
echo $o = ($xpdo->connect()) ? 'Connected' : 'Not Connected';

// Запросы к внешней базе данных:
$results = $xpdo->query("SELECT id FROM some_table");
$recordCount = $results->rowCount();
print $recordCount;
```

## Несколько подключений _(xPDO 2.2+)_

Начиная с xPDO 2.2 можно задать несколько подключений с разными атрибутами, в том числе только для чтения. Это нужно для схем master/slave, а не для выбора конкретного узла БД.

Один или несколько узлов доступны только для чтения, хотя бы один — для записи (mutable). Запросите начальное подключение только для чтения: xPDO сам переключится на соединение для записи, когда вы сохраните объект в БД.

### xPDO::OPT\_CONNECTIONS

Чтобы задать дополнительные подключения, передайте массив конфигураций соединений в `$options` конструктора xPDO. Каждый массив задаёт те же параметры, что и конструктор. Пример с несколькими подключениями только для чтения:

``` php
$xpdo = new \xPDO\xPDO('mysql:host=127.0.0.1:19570;dbname=xpdotest;charset=utf8', 'username', 'password', array(
    xPDO::OPT_CONN_MUTABLE => true,
    xPDO::OPT_CONN_INIT => array(xPDO::OPT_CONN_MUTABLE => false),
    xPDO::OPT_CONNECTIONS => array(
            array(
                'dsn' => 'mysql:host=127.0.0.1:19571;dbname=xpdotest;charset=utf8',
                'username' => 'username',
                'password' => 'password',
                'options' => array(
                    xPDO::OPT_CONN_MUTABLE => false,
                ),
                'driverOptions' => array(),
            ),
            array(
                'dsn' => 'mysql:host=127.0.0.1:19572;dbname=xpdotest;charset=utf8',
                'username' => 'username',
                'password' => 'password',
                'options' => array(
                    xPDO::OPT_CONN_MUTABLE => false,
                ),
                'driverOptions' => array(),
            ),
        ),
));
```

### xPDO::OPT\_CONN\_MUTABLE

Опция задаёт, доступно ли соединение только для чтения или и для записи. Укажите её в `$options` конструктора или в `options` каждого дополнительного соединения.

### xPDO::OPT\_CONN\_INIT

Опция задаёт критерии, по которым xPDO выбирает начальное соединение. В схемах master/slave типичное значение (задаётся один раз в основных опциях) инициализирует соединение только для чтения (immutable).

``` php
xPDO::OPT_CONN_INIT => array(xPDO::OPT_CONN_MUTABLE => false)
```


xPDO берёт соединение, у которого опция равна `false`. Если после инициализации соединения только для чтения потребуется запись, xPDO выберет новое соединение для записи и закэширует его для следующих операций в том же цикле выполнения.

## Смотрите также

[Конструктор xPDO](extending-modx/xpdo/create-xpdo-instance "The xPDO Constructor")
[PDO::\_\_construct()](http://www.php.net/manual/en/pdo.construct.php)
