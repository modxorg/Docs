---
title: "xPDO.setPackageMeta"
description: "Register package metadata from a metadata file."
_old_id: "1829"
_old_uri: "2.x/class-reference/xpdo/xpdo.setpackagemeta"
---

## xPDO::setPackageMeta

Reads the `metadata.{platform}.php` file of a package and registers its PSR-4 prefix with the Composer autoloader.

The metadata envelope has `version`, `namespace`, `namespacePrefix`, and `class_map`. It is used only when the schema version is `3.0` or higher; older versions fall back to the legacy class-map layout. `setPackageMeta()` does not read `namespace`: the PSR-4 prefix comes from `namespacePrefix`.


## Syntax

``` php
boolean setPackageMeta (string $pkg, [string $path = ''], [string|null $namespacePrefix = null])
```

## Example

``` php
$xpdo->setPackageMeta('MODX\\Revolution', MODX_CORE_PATH . 'src/', 'MODX\\');
```

## See Also

- [xPDO.addPackage](extending-modx/xpdo/class-reference/xpdo/xpdo.addpackage "xPDO.addPackage")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
