---
title: "getFKClass"
description: "Get the name of a class related by foreign key to a specified field key."
_old_id: "1173"
_old_uri: "2.x/class-reference/xpdoobject/metadata-accessors/getfkclass"
---

## xPDOObject::getFKClass()

Returns the class linked to field `$k` by a foreign key. Use it for one-to-one relations with the current object.

## Syntax

``` php
string|false|null getFKClass (string $k)
```

## Examples

Get the name of the class related to the field 'book' on the object 'myChapter':

``` php
$chapter = $xpdo->getObject('myChapter',12);
echo $chapter->getFKClass('book');
// prints "myBook"
```