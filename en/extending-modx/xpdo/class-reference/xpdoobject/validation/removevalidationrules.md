---
title: "removeValidationRules"
description: "Remove one or more validation rules from this instance."
_old_id: "1205"
_old_uri: "2.x/class-reference/xpdoobject/validation/removevalidationrules"
---

## xPDOObject::removeValidationRules()

## Syntax

``` php
void removeValidationRules ([string $field = null], [array $rules = array()])
```

`$field` clears every rule for that field. Add a non-empty `$rules` to remove only the named rules. Call the method without arguments to clear all rules on the object.

## Examples

Remove all rules from this Book object.

``` php
$book = $xpdo->getObject('Book',1);
$book->removeValidationRules();
```