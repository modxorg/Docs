---
title: "xPDOTransport.registerVehicle"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.registervehicle"
---

## xPDOTransport::registerVehicle

Регистрирует контейнер в транспорте. Контейнер определяет, как устанавливается или удаляется артефакт: копирование файла, запуск PHP-скрипта или сохранение существующего файла.

## Синтаксис

``` php
void registerVehicle (xPDO\Transport\xPDOTransportVehicle &$vehicle)
```

## Пример

Обычно контейнер создаётся методом `put()`; он не является объектом базы данных:

``` php
$transport->put($artifact, array(
    'vehicle_class' => \xPDO\Transport\xPDOFileVehicle::class,
));
```

## Смотрите также

-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")