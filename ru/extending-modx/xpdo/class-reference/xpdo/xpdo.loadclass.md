---
title: "xPDO.loadClass"
description: "Включите класс по полному имени."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.loadclass"
---

## xPDO::loadClass

> [!WARNING]
> `loadClass()` устарел начиная с xPDO 3.0. Используйте автозагрузку Composer или `addPackage()` с PSR-4.
>
> Устаревание объявлено в исходниках (в докблоке метода); вызовов `deprecated()` в коде нет.

Включает файл `.class.php` класса через `include_once`. Если файл не найден, возвращает `false` и записывает предупреждение. Экземпляр класса не создаётся.

## Синтаксис

```php
string|boolean loadClass (string $fqn, [ $path = ''], [ $ignorePkg = false], [ $transient = false])
```

`$fqn` (полное имя) должно быть в формате:

> dir_a.dir_b.dir_c.classname

который будет переводить на:

> XPDO_CORE_PATH/om/dir_a/dir_b/dir_c/dbtype/classname.class.php

### Совет

-   Имя включаемого файла должно заканчиваться на **.class.php**.
-   Путь к модели должен заканчиваться косой чертой!

## Пример

```php
$xpdo->loadClass('myBox','/my/path/to/model/');
```

```php
if (!$xpdo->loadClass('myBox','/my/path/to/model/',true,true)) {
    die('Could not load class myBox!');
}
$Box = new myBox();
```

## Смотрите также

-   [xPDO](extending-modx/xpdo "xPDO")
-   [modX.getService](extending-modx/modx-class/reference/modx.getservice "modX.getService") — включит класс и создаст его экземпляр.
