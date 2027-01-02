---
title: "xPDOTransport.put"
_old_id: "1927"
_old_uri: "2.x/class-reference/xpdotransport/xpdotransport.put"
---

## xPDOTransport::put

Adds an artifact to the transport. For a file vehicle, pass an array with `source` and `target`; `target` is evaluated when the package is installed. The attributes select the vehicle class — set `vehicle_class` to pack files or to use a custom vehicle (see [Creating a Build Script](extending-modx/transport-packages/build-script "Creating a Build Script")).

## Syntax

``` php
mixed put (mixed $artifact, [array $attributes = array()])
```

## Example

``` php
$transport->put(array(
    'source' => MODX_CORE_PATH . 'components/my_package/model/myclass.class.php',
    'target' => 'return MODX_CORE_PATH . "components/my_package/model/";',
), array(
    'vehicle_class' => \xPDO\Transport\xPDOFileVehicle::class,
));
```

## See Also

- [Creating a Build Script](extending-modx/transport-packages/build-script "Creating a Build Script")
- [xPDOTransport.get](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.get "xPDOTransport.get")
- [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")