---
title: "xPDO.getInstance"
description: "Get or create an xPDO instance by identifier."
---

## xPDO::getInstance

Returns an instance from `xPDO::$instances` by `$id`. With no `$id`, the first available instance is reused; if no instance exists, a new id is generated.

`new xPDO(...)` creates an object when `$forceNew = true` or when no instance exists for that id. For an existing instance, the passed `$config` is merged into its configuration. If a valid instance cannot be retrieved, the method throws an `xPDOException`.

MODX overrides this factory: `modX::getInstance()` creates `modX` instances (`index.php`, `manager/index.php`).

## Syntax

``` php
static xPDO getInstance ([string $id = null], [array|ContainerInterface|null $config = null], [boolean $forceNew = false])
```

- `$id` — identifier of the instance in `xPDO::$instances`.
- `$config` — a service container (`ContainerInterface`) or a configuration array for a new instance; only an array is merged into an existing instance's configuration.
- `$forceNew` — when `true`, always create a new instance even if that id is already in use.


## Example

``` php
$xpdo = xPDO::getInstance();
$xpdo2 = xPDO::getInstance('my-instance', array('cache_db' => false), true);
```

## See Also

- [Database Connections](extending-modx/xpdo/create-xpdo-instance/connections "Database Connections")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
