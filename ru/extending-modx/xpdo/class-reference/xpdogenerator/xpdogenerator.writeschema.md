---
title: "xPDOGenerator.writeSchema"
description: "Анализирует существующую базу данных и генерирует из нее XML-схему XPDO."
translation: "extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.writeschema"
---

## xPDOGenerator::writeSchema

Анализирует существующую базу данных и генерирует из нее XML-схему XPDO.

## Синтаксис

```php
boolean writeSchema (
    string $schemaFile,
    [string $package = ''],
    [string $baseClass = ''],
    [string $tablePrefix = ''],
    [boolean $restrictPrefix = false])
```

## Пример

Создайте XML-схему из существующей базы данных. Пятый аргумент (`$restrictPrefix`) ограничивает результат таблицами с префиксом `mydb_`.

```php
$xpdo= new \xPDO\xPDO('mysql:host=localhost;dbname=myolddatabase','username','password', array(xPDO::OPT_TABLE_PREFIX => 'mydb_'));
$manager= $xpdo->getManager();
$generator= $manager->getGenerator();

$xml= $generator->writeSchema('/path/to/my/new/packagename.schema.xml','mypackage', 'xPDO\\Om\\xPDOObject', 'mydb_', true);
```

Схема XML описывает только поля и объекты — совокупные и составные связи в неё не попадают. Их задайте вручную, см. [Определение связей](extending-modx/xpdo/custom-models/defining-a-schema/relationships "Defining Relationships").

## Смотрите также

-   [Generating the Model Code](extending-modx/xpdo/custom-models/generating-the-model "Generating the Model Code")
-   [Creating a Model With xPDO](extending-modx/xpdo/custom-models/defining-a-schema "Creating a Model With xPDO")
-   [xPDOGenerator.parseSchema](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.parseschema "xPDOGenerator.parseSchema")
