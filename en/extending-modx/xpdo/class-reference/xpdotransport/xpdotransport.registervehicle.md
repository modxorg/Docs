---
title: "xPDOTransport.registerVehicle"
_old_id: "1931"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.registervehicle"
---

## xPDOTransport::registerVehicle

Registers a vehicle with the transport. A vehicle defines how an artifact is installed or uninstalled — for example, copying a file, running a PHP script, or preserving an existing file.

## Syntax

``` php
void registerVehicle (xPDO\Transport\xPDOTransportVehicle &$vehicle)
```

## Example

Vehicles are usually created by `put()`; a vehicle is not a database object:

``` php
$transport->put($artifact, array(
    'vehicle_class' => \xPDO\Transport\xPDOFileVehicle::class,
));
```

## See Also

- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")