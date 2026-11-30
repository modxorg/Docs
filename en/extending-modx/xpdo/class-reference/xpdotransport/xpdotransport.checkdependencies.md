---
title: "xPDOTransport.checkDependencies"
_old_id: "1935"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.checkdependencies"
---

## xPDOTransport::checkDependencies

Checks the platform requirements declared by the transport and returns an array of unsatisfied dependencies. An empty array means all requirements are met. Package dependencies are not checked here — MODX handles them in `modTransportPackage::checkDependencies()`.

## Syntax

``` php
array checkDependencies ([array $options = array()])
```

## Example

``` php
if (empty($transport->checkDependencies())) {
    // all requirements met
}
```

## See Also

- [xPDOTransport.checkPlatformDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.checkplatformdependencies "xPDOTransport.checkPlatformDependencies")
- [xPDOTransport.getDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getdependencies "xPDOTransport.getDependencies")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")