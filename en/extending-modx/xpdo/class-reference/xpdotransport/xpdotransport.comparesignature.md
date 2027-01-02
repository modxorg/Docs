---
title: "xPDOTransport.compareSignature"
_old_id: "1940"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.comparesignature"
---

## xPDOTransport::compareSignature

Compares two package signatures. When the package names match, it returns the result of `version_compare()`: `-1`, `0` or `1`. When the names differ, it returns `false`.

## Syntax

``` php
integer|false compareSignature (string $signature1, string $signature2)
```

## Example


``` php
$result = xPDOTransport::compareSignature('my_package-1.0.0-pl', 'my_package-1.0.0-beta');
```

## See Also

- [xPDOTransport.parseSignature](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.parsesignature "xPDOTransport.parseSignature")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
