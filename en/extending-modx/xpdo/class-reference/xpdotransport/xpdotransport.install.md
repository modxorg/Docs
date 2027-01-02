---
title: "xPDOTransport.install"
description: "Install vehicles in the package into the sponsor xPDO instance."
_old_id: "1303"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.install"
---

## xPDOTransport::install

Installs vehicles from the package into the sponsor xPDO instance.

Returns `true` if at least one vehicle was installed. A vehicle that fails does not stop the process unless `ABORT_INSTALL_ON_VEHICLE_FAIL` (`abort_install_on_vehicle_fail`) is set. `writePreserved()` runs before the method returns. Options include `PACKAGE_ACTION`, which defaults to `ACTION_INSTALL`; see [Creating a Build Script](extending-modx/transport-packages/build-script "Creating a Build Script").

## Syntax

``` php
boolean install ([array $options = array ()])
```

## Example

Installs a transport package:

``` php
$transport->install();
```

## See Also

- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")