---
title: "xPDOTransport.parseSignature"
_old_id: "1939"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.parsesignature"
---

## xPDOTransport::parseSignature

Parses a package signature into two elements: the name and the version. Dashes before the numeric version are part of the name; the release suffix (such as `pl`) stays in the version. MODX extracts the release separately.

## Syntax

``` php
array parseSignature (string $signature)
```

## Example

``` php
$parts = xPDOTransport::parseSignature('my_vendor-my_package-1.0.0-pl');
// ['my_vendor-my_package', '1.0.0-pl']
```

## See Also

- [xPDOTransport.compareSignature](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.comparesignature "xPDOTransport.compareSignature")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")