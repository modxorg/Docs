---
title: "xPDOTransport.get"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.get"
---

## xPDOTransport::get

Загружает контейнер из распакованного транспортного пакета. Подключает файл полезной нагрузки и присваивает его результат `$vehicle->payload`. Опции `vehicle_class`, `vehicle_package` и `vehicle_package_path` задают класс контейнера (см. [Создание скрипта сборки](extending-modx/transport-packages/build-script "Создание скрипта сборки")). Возвращает объект контейнера или `null`, если загрузить его не удалось.

## Синтаксис

``` php
xPDOTransportVehicle|null get (string $objFile, [array $options = array()])
```

## Пример

``` php
$vehicle = $transport->get('my_package/model/my_package/myclass.class.php');
```

## Смотрите также

-   [xPDOTransport.put](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.put "xPDOTransport.put")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
