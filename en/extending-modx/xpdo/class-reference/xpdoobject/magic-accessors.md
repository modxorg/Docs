---
title: "Magic accessors"
_old_id: "1874"
_old_uri: "2.x/class-reference/xpdoobject/magic-accessors"
---

## xPDOObject magic accessors

`xPDOObject` implements `__get()`, `__set()` and `__isset()`, so you can read and write fields and loaded related objects as properties.

These accessors work only when the matching hydration options are on:

- `xPDO::OPT_HYDRATE_FIELDS` — exposes fields as readable properties via `__get()`.
- `xPDO::OPT_HYDRATE_RELATED_OBJECTS` — exposes related objects as readable properties via `__get()`.

On a relation, the accessors call these methods:

- Reading a relation through `__get()` calls `getOne()` or `getMany()` and can run a query.
- Writing a relation through `__set()` calls `addOne()` or `addMany()` and adds the object to the relation.

With those options off, `__get()` returns `null` and `__set()` returns `false` without warning. `$object->somefield` then looks like it works but yields nothing.

## Syntax

``` php
mixed __get (string $name)
boolean __set (string $name, mixed $value)
boolean __isset (string $name)
```

## Example

``` php
$modx->setOption(xPDO::OPT_HYDRATE_FIELDS, true);
$resource = $modx->getObject('modResource', 42);
echo $resource->pagetitle;
```

## See Also

- [Hydrating Fields](extending-modx/xpdo/create-xpdo-instance/hydrating-fields "Hydrating Fields")
- [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject")