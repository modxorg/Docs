---
title: "xPDOTransport.manifestVersion"
_old_id: "1943"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.manifestversion"
---

## xPDOTransport::manifestVersion

Returns the structure version of a transport manifest array:

- the version key, when present;
- `0.2` — an array with vehicles but no version key;
- `0.1` — other arrays;
- `false` — the argument is not an array.

## Syntax

``` php
string|false manifestVersion (array $manifest)
```

## Example


``` php
$version = xPDOTransport::manifestVersion($manifest);
```

## See Also

- [xPDOTransport.writeManifest](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.writemanifest "xPDOTransport.writeManifest")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
