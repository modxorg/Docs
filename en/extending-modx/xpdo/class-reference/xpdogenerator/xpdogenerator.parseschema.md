---
title: "xPDOGenerator.parseSchema"
description: "Parses an XPDO XML schema and generates classes and map files from it."
_old_id: "1276"
_old_uri: "2.x/class-reference/xpdogenerator/xpdogenerator.parseschema"
---

## xPDOGenerator::parseSchema

Parses an XPDO XML schema and generates classes and map files from it.

## Syntax

``` php
boolean parseSchema (string $schemaFile, [string $outputDir = ''], [array $options = array()])
```

`$options` keys:

-   `compile` _(boolean)_ — compile the generated classes after output.
-   `update` _(integer)_ — which existing class files to update; **defaults to `2` here** (all), while `outputClasses()` defaults to `1` (platform classes only).
-   `regenerate` _(integer)_ — which class files to regenerate (`1` = platform classes, `2` = all).
-   `namespacePrefix` _(string)_ — prefix stripped from generated PSR-4 paths.

## Example

Generate the map and class files for an XML schema:

``` php
$manager = $xpdo->getManager();
$generator = $manager->getGenerator();
$generator->parseSchema('mypackage.mysql.schema.xml','/path/to/mypackage/model/');
```

## See Also

- [Generating the Model Code](extending-modx/xpdo/custom-models/generating-the-model "Generating the Model Code")
- [Creating a Model With xPDO](extending-modx/xpdo/custom-models/defining-a-schema "Creating a Model With xPDO")
- [xPDOGenerator.writeSchema](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.writeschema "xPDOGenerator.writeSchema")
