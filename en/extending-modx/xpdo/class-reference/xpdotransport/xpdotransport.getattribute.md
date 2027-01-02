---
title: "xPDOTransport.getAttribute"
_old_id: "1932"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.getattribute"
---

## xPDOTransport::getAttribute

Gets an arbitrary manifest attribute by key, or `null` if there is no such key. The signature and version are separate public properties, not attributes.

## Syntax

``` php
mixed getAttribute (string $key)
```

## Example

``` php
$readme = $transport->getAttribute('readme');
```

## See Also

- [xPDOTransport.setAttribute](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.setattribute "xPDOTransport.setAttribute")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")