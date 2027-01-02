---
title: "xPDOTransport.get"
_old_id: "1926"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.get"
---

## xPDOTransport::get

Loads a vehicle from an unpacked transport package. Includes the payload file and assigns its result to `$vehicle->payload`. The options `vehicle_class`, `vehicle_package` and `vehicle_package_path` select the vehicle class (see [Creating a Build Script](extending-modx/transport-packages/build-script "Creating a Build Script")). Returns the vehicle object, or `null` if it cannot be loaded.

## Syntax

``` php
xPDOTransportVehicle|null get (string $objFile, [array $options = array()])
```

## Example

``` php
$vehicle = $transport->get('my_package/model/my_package/myclass.class.php');
```

## See Also

- [xPDOTransport.put](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.put "xPDOTransport.put")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
