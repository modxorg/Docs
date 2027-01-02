---
title: "xPDOGenerator.getTableName"
_old_id: "1900"
_old_uri: "2.x/class-reference/xpdogenerator/xpdogenerator.gettablename"
---

## xPDOGenerator::getTableName

Returns the table name derived from `$string` by stripping `$prefix`, not by applying it. When `$prefixRequired` is true and the prefix is absent, an empty string is returned.

## Syntax

``` php
string getTableName (string $string, [string $prefix = ''], [boolean $prefixRequired = false])
```

## Example

``` php
$generator = $manager->getGenerator();
$table = $generator->getTableName('MyVendor\\MyPackage\\MyModel', 'my_');
```

## See Also

- [getClassName](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.getclassname "getClassName")
- [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator")
