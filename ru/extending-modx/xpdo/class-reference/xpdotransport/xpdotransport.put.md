---
title: "xPDOTransport.put"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.put"
---

## xPDOTransport::put

Добавляет артефакт в транспорт. Для файлового контейнера передайте массив с ключами `source` и `target`; `target` вычисляется при установке пакета. Атрибуты задают класс контейнера: укажите `vehicle_class`, чтобы упаковать файлы или подключить собственный контейнер (см. [Создание скрипта сборки](extending-modx/transport-packages/build-script "Создание скрипта сборки")).

## Синтаксис

``` php
mixed put (mixed $artifact, [array $attributes = array()])
```

## Пример

``` php
$transport->put(array(
    'source' => MODX_CORE_PATH . 'components/my_package/model/myclass.class.php',
    'target' => 'return MODX_CORE_PATH . "components/my_package/model/";',
), array(
    'vehicle_class' => \xPDO\Transport\xPDOFileVehicle::class,
));
```

## Смотрите также

-   [Создание скрипта сборки](extending-modx/transport-packages/build-script "Создание скрипта сборки")
-   [xPDOTransport.get](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.get "xPDOTransport.get")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")