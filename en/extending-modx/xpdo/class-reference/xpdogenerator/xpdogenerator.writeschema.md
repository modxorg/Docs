---
title: "xPDOGenerator.writeSchema"
description: "Parses an existing database and generates a XPDO XML schema from it."
_old_id: "1277"
_old_uri: "2.x/class-reference/xpdogenerator/xpdogenerator.writeschema"
---

## xPDOGenerator::writeSchema

Parses an existing database and generates a XPDO XML schema from it.

## Syntax

``` php
boolean writeSchema (
  string $schemaFile,
  [string $package = ''],
  [string $baseClass = ''],
  [string $tablePrefix = ''],
  [boolean $restrictPrefix = false])
```

## Example

Generate the XML schema from an existing database. The fifth argument (`$restrictPrefix`) limits the result to tables prefixed with `mydb_`.

``` php
$xpdo= new \xPDO\xPDO('mysql:host=localhost;dbname=myolddatabase','username','password', array(xPDO::OPT_TABLE_PREFIX => 'mydb_'));
$manager= $xpdo->getManager();
$generator= $manager->getGenerator();

$xml= $generator->writeSchema('/path/to/my/new/packagename.schema.xml','mypackage', 'xPDO\\Om\\xPDOObject', 'mydb_', true);
```

Note: generating the XML schema doesn't generate the aggregate and composite relationships - just the field and object definitions. You'll need to specify those relationships yourself. See [Defining Relationships](extending-modx/xpdo/custom-models/defining-a-schema/relationships) for more details.

## See Also

- [Generating the Model Code](extending-modx/xpdo/custom-models/generating-the-model "Generating the Model Code")
- [Creating a Model With xPDO](extending-modx/xpdo/custom-models/defining-a-schema "Creating a Model With xPDO")
- [xPDOGenerator.parseSchema](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.parseschema "xPDOGenerator.parseSchema")
