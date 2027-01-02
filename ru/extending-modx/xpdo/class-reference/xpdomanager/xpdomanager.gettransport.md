---
title: "xPDOManager.getTransport"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.gettransport"
---

## xPDOManager::getTransport

Возвращает экземпляр [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport") для этого соединения. Класс общий для всех драйверов и задаётся опцией `xPDOTransport.class` (по умолчанию `xPDOTransport`). Объекты транспорта упаковывают модели и связанные файлы в транспортные архивы и устанавливают их.

## Синтаксис

```php
xPDOTransport|null getTransport ()
```

## Пример

```php
$manager = $xpdo->getManager();
$transport = $manager->getTransport();
```

## Смотрите также

-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")