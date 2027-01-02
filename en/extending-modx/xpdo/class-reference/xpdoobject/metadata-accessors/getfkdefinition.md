---
title: "getFKDefinition"
description: "Get a foreign key definition for a relation alias from the schema."
_old_id: "1174"
_old_uri: "2.x/class-reference/xpdoobject/metadata-accessors/getfkdefinition"
---

## xPDOObject::getFKDefinition()

Returns the foreign-key definition for relation alias `$alias` from the schema. Use it to resolve classes in one-to-many relations with the current object.

## Syntax

``` php
array|null getFKDefinition (string $alias)
```

## Examples

Get the FK definition of a User who just edited the Document.

``` php
$document = $modx->getObject('modResource',1);
$fkdef = $document->getFKDefinition('EditedBy');
print_r($fkdef);

/* Outputs:
Array (
  [class] => MODX\Revolution\modUser
  [local] => editedby
  [foreign] => id
  [cardinality] => one
  [owner] => foreign
  [type] => aggregate
) */
```
