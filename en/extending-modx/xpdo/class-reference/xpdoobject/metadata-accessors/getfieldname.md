---
title: "getFieldName"
description: "Gets a field name as represented in the database container."
_old_id: "1172"
_old_uri: "2.x/class-reference/xpdoobject/metadata-accessors/getfieldname"
---

## xPDOObject::getFieldName()

Returns the field's name as it appears in the database: qualified by the object's table name or by `$alias`, and properly quoted.

## Syntax

``` php
string|null getFieldName (string $k, [string $alias = null])
```

## Examples

``` php
$document = $modx->getObject('modResource',1);
echo $document->getFieldName('editedby');
// prints `site_content`.`editedby`
```