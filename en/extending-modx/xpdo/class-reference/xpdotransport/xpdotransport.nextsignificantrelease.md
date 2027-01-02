---
title: "xPDOTransport.nextSignificantRelease"
_old_id: "1938"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.nextsignificantrelease"
---

## xPDOTransport::nextSignificantRelease

Given a version, returns the next significant release: the last component is dropped and the preceding one is incremented. `satisfies()` uses it internally for `~` and `.*` constraints.

## Syntax

``` php
string nextSignificantRelease (string $version)
```

## Example

``` php
$next = xPDOTransport::nextSignificantRelease('1.2.3'); // '1.3'
```

## See Also

- [xPDOTransport.satisfies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.satisfies "xPDOTransport.satisfies")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")