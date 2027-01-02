---
title: "xPDOTransport.getDependencies"
_old_id: "1934"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.getdependencies"
---

## xPDOTransport::getDependencies

Returns the requirements array from the manifest's `requires` attribute, merged with the optional `$requires` argument. The code does not guarantee which keys are present in that array.

## Syntax

``` php
array getDependencies ([array $requires = array()])
```

## Example

``` php
$deps = $transport->getDependencies();
```

## See Also

- [xPDOTransport.checkDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.checkdependencies "xPDOTransport.checkDependencies")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")