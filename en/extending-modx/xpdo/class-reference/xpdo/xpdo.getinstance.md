---
title: "xPDO.getInstance"
description: "Get or create an xPDO instance by identifier."
---

## xPDO::getInstance

Returns an existing instance from `xPDO::$instances` by its `$id`. When `$id` is omitted, the first available instance is reused; if there are none, a new id is generated.

A new `xPDO` object is created via `new xPDO(...)` with `$forceNew = true` or when no instance exists for that id. `$config` passed for an existing instance is merged into its configuration. Throws an `xPDOException` if a valid instance cannot be retrieved.

## Syntax

``` php
static xPDO getInstance ([string $id = null], [array $config = null], [boolean $forceNew = false])
```

- `$id` — identifier of the instance in `xPDO::$instances`.
- `$config` — configuration array for a new instance, or options merged into an existing one.
- `$forceNew` — when `true`, always create a new instance even if that id is already in use.

## Example

``` php
$xpdo = xPDO::getInstance();
$xpdo2 = xPDO::getInstance('my-instance', array('cache_db' => false), true);
```

## See Also

- [Database Connections](extending-modx/xpdo/create-xpdo-instance/connections "Database Connections")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
