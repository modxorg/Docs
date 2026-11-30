---
title: "xPDOGenerator.getIndex"
_old_id: "1910"
_old_uri: "2.x/class-reference/xpdogenerator/xpdogenerator.getindex"
---

## xPDOGenerator::getIndex

Returns the index definition as an XML attribute string. In the MySQL generator, `PRI` becomes `pk`, `UNI` becomes `unique`, `MUL` becomes `index`; an unrecognized value produces an empty string.

## Syntax

``` php
string getIndex (mixed $index)
```

## Example


``` php
$generator = $manager->getGenerator();
$index = $generator->getIndex($indexName);
```

## See Also

- [writeSchema](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.writeschema "writeSchema")
- [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator")
