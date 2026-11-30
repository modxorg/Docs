---
title: "xPDOTransport.store"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.store"
---

## xPDOTransport::store

В xPDO 3.2.0 это заглушка: аргумент `$location` игнорируется, ничего не записывается и всегда возвращается `false`. Чтобы действительно сохранить пакет, вызовите `writeManifest()` и `pack()`.

## Синтаксис

``` php
boolean store (string $location)
```

## Пример

``` php
// store() ничего не сохраняет; используйте вместо него:
$transport->writeManifest();
$transport->pack();
```

## Смотрите также

-   [xPDOTransport.writeManifest](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.writemanifest "xPDOTransport.writeManifest")
-   [xPDOTransport.pack](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.pack "xPDOTransport.pack")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")