---
title: "xPDOTransport.setAttribute"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.setattribute"
---

## xPDOTransport::setAttribute

Задаёт произвольный атрибут манифеста, например `readme`, `license` или `requires`.

## Синтаксис

``` php
void setAttribute (string $key, mixed $value)
```

## Пример

``` php
$transport->setAttribute('readme', 'Прочитайте перед установкой.');
```

## Смотрите также

-   [xPDOTransport.getAttribute](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getattribute "xPDOTransport.getAttribute")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")