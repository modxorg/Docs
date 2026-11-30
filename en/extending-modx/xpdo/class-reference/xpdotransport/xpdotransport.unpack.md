---
title: "xPDOTransport.unpack"
_old_id: "1942"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.unpack"
---

## xPDOTransport::unpack

Unpacks a transport archive into the target directory and returns the manifest array read from `manifest.php`, or `null` if the manifest cannot be read. This is the manifest, not a success flag. The `$state` argument indicates whether the archive is packed or already unpacked.

## Syntax

``` php
array|null unpack (xPDO &$xpdo, string $from, string $to, [integer $state = xPDOTransport::STATE_PACKED])
```

## Example

``` php
xPDOTransport::unpack($xpdo, MODX_CORE_PATH . 'packages/my_package.transport.zip', MODX_CORE_PATH . 'packages/');
```

## See Also

- [xPDOTransport.retrieve](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.retrieve "xPDOTransport.retrieve")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")