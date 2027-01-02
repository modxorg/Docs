---
title: "xPDOTransport.manifestVersion"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.manifestversion"
---

## xPDOTransport::manifestVersion

Возвращает версию структуры манифеста транспорта:

- значение ключа версии, если оно есть;
- `0.2` — массив с контейнерами без ключа версии;
- `0.1` — остальные массивы;
- `false` — аргумент не массив.

## Синтаксис

``` php
string|false manifestVersion (array $manifest)
```

## Пример


``` php
$version = xPDOTransport::manifestVersion($manifest);
```

## Смотрите также

-   [xPDOTransport.writeManifest](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.writemanifest "xPDOTransport.writeManifest")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
