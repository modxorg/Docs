---
title: "xPDOTransport.store"
_old_id: "1944"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.store"
---

## xPDOTransport::store

In xPDO 3.2.0 this method is a stub: it ignores `$location`, writes nothing and always returns `false`. To actually save the package, call `writeManifest()` and `pack()`.

## Syntax

``` php
boolean store (string $location)
```

## Example

``` php
// store() does not save anything; use these instead:
$transport->writeManifest();
$transport->pack();
```

## See Also

- [xPDOTransport.writeManifest](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.writemanifest "xPDOTransport.writeManifest")
- [xPDOTransport.pack](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.pack "xPDOTransport.pack")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")