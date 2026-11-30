---
title: "xPDOGenerator.getDefault"
_old_id: "1902"
_old_uri: "2.x/class-reference/xpdogenerator/xpdogenerator.getdefault"
---

## xPDOGenerator::getDefault

Returns a ready XML attribute for a field's default value — ` default="…"` — or an empty string when the value is `null`. Used when emitting class and map files.

## Syntax

``` php
string getDefault (mixed $value)
```

## Example


``` php
$generator = $manager->getGenerator();
$default = $generator->getDefault('0');
```

## See Also

- [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator")
