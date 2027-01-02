---
title: "xPDOGenerator.getTableName"
translation: "extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.gettablename"
---

## xPDOGenerator::getTableName

Возвращает имя таблицы, полученное из `$string` путём снятия префикса `$prefix`, а не его применения. Если `$prefixRequired` истинно и префикс отсутствует, возвращается пустая строка.

## Синтаксис

```php
string getTableName (string $string, [string $prefix = ''], [boolean $prefixRequired = false])
```

## Пример

```php
$generator = $manager->getGenerator();
$table = $generator->getTableName('MyVendor\\MyPackage\\MyModel', 'my_');
```

## Смотрите также

-   [getClassName](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.getclassname "getClassName")
-   [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator")
