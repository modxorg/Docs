---
title: "xPDOTransport::__construct"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.construct"
---

## xPDOTransport::__construct

Создаёт экземпляр транспорта. Сигнатура определяет пакет, а путь — это каталог, который содержит (или будет содержать) архив транспорта.

## Синтаксис

``` php
__construct (xPDO &$xpdo, string $signature, string $path, [array $options = array()])
```

-   `$signature` — сигнатура пакета в виде `vendor-package-1.0.0-pl`.
-   `$path` — каталог, из которого читается или в который записывается архив транспорта.

## Пример

``` php
$transport = new \xPDO\Transport\xPDOTransport($xpdo, 'my_package-1.0.0-pl', MODX_CORE_PATH . 'packages/');
```

В xPDO 3.2.0 `xPDOManager::getTransport()` не принимает аргументов, поэтому с его помощью нельзя создать транспорт с сигнатурой и путём.

## Смотрите также

-   [xPDOManager.getTransport](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.gettransport "xPDOManager.getTransport")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")