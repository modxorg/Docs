---
title: "xPDOTransport.install"
description: "Установите vehicles в упаковке в экземпляр xPDO спонсора."
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.install"
---

## xPDOTransport::install

Устанавливает контейнеры пакета в экземпляр xPDO спонсора.

Возвращает `true`, если установлен хотя бы один контейнер. Отказ отдельного контейнера не прерывает установку, если не задан флаг `ABORT_INSTALL_ON_VEHICLE_FAIL` (`abort_install_on_vehicle_fail`). Перед возвратом вызывается `writePreserved()`. Среди опций — `PACKAGE_ACTION`, по умолчанию `ACTION_INSTALL`; см. [Создание скрипта сборки](extending-modx/transport-packages/build-script "Создание скрипта сборки").

## Синтаксис

```php
boolean install ([array $options = array ()])
```

## Пример

Устанавливает транспортный пакет:

```php
$transport->install();
```

## Смотрите также

-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
