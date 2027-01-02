---
title: "xPDOGenerator.parseSchema"
description: "Анализирует XML-схему XPDO и создает из нее классы и файлы карт."
translation: "extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.parseschema"
---

## xPDOGenerator::parseSchema

Анализирует XML-схему XPDO и создает из нее классы и файлы карт.

## Синтаксис

```php
boolean parseSchema (string $schemaFile, [string $outputDir = ''], [array $options = array()])
```

Ключи `$options`:

-   `compile` _(boolean)_ — компилировать сгенерированные классы после вывода.
-   `update` _(integer)_ — какие существующие файлы классов обновлять; здесь значение по умолчанию **`2`** (все), тогда как у `outputClasses()` по умолчанию `1` (только классы платформы).
-   `regenerate` _(integer)_ — какие файлы классов пересобирать (`1` — классы платформы, `2` — все).
-   `namespacePrefix` _(string)_ — префикс, который убирается из сгенерированных путей PSR-4.

## Пример

Создайте файлы карты и класса для схемы XML:

```php
$manager = $xpdo->getManager();
$generator = $manager->getGenerator();
$generator->parseSchema('mypackage.mysql.schema.xml','/path/to/mypackage/model/');
```

## Смотрите также

-   [Generating the Model Code](extending-modx/xpdo/custom-models/generating-the-model "Generating the Model Code")
-   [Creating a Model With xPDO](extending-modx/xpdo/custom-models/defining-a-schema "Creating a Model With xPDO")
-   [xPDOGenerator.writeSchema](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.writeschema "xPDOGenerator.writeSchema")
