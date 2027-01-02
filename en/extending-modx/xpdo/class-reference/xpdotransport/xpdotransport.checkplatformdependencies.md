---
title: "xPDOTransport.checkPlatformDependencies"
_old_id: "1936"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.checkplatformdependencies"
---

## xPDOTransport::checkPlatformDependencies

Checks the platform requirements in `$dependencies` and returns the unsatisfied ones. Only the `php` key is evaluated; every other key (including `extensions`) is returned as unsatisfied. An empty array means all requirements are met.

## Syntax

``` php
array checkPlatformDependencies (array $dependencies)
```

## Example

``` php
$missing = xPDOTransport::checkPlatformDependencies(array(
    'php' => '>=8.1',
));
```

## See Also

- [xPDOTransport.getDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getdependencies "xPDOTransport.getDependencies")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")