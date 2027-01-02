---
title: "xPDOTransport.setAttribute"
_old_id: "1933"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.setattribute"
---

## xPDOTransport::setAttribute

Sets an arbitrary manifest attribute, such as `readme`, `license` or `requires`.

## Syntax

``` php
void setAttribute (string $key, mixed $value)
```

## Example

``` php
$transport->setAttribute('readme', 'Read this before installing.');
```

## See Also

- [xPDOTransport.getAttribute](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getattribute "xPDOTransport.getAttribute")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")