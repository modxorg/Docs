---
title: "xPDOTransport.retrieve"
_old_id: "1941"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.retrieve"
---

## xPDOTransport::retrieve

Unpacks a transport archive already on disk into the target directory. Returns the resulting `xPDOTransport` object, or `null` when the source file is missing or the target is not writable. `$state` indicates whether the source is packed; nothing is downloaded.

## Syntax

``` php
xPDOTransport|null retrieve (xPDO &$xpdo, string $source, string $target, [integer $state = xPDOTransport::STATE_PACKED])
```

## Example

``` php
$transport = xPDOTransport::retrieve($xpdo, MODX_CORE_PATH . 'packages/my_package.transport.zip', MODX_CORE_PATH . 'packages/');
```

## See Also

- [xPDOTransport.unpack](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.unpack "xPDOTransport.unpack")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")