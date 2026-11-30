---
title: "xPDOManager.getTransport"
_old_id: "1899"
_old_uri: "2.x/class-reference/xpdomanager/xpdomanager.gettransport"
---

## xPDOManager::getTransport

Returns the [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport") instance for this connection. The class is shared by all drivers and is selected through the `xPDOTransport.class` option (default `xPDOTransport`). Transport objects package models and related files into transport archives and install them.

## Syntax

``` php
xPDOTransport|null getTransport ()
```

## Example

``` php
$manager = $xpdo->getManager();
$transport = $manager->getTransport();
```

## See Also

- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
- [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")