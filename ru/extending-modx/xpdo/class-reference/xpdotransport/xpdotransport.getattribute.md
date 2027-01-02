---
title: "xPDOTransport.getAttribute"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getattribute"
---

## xPDOTransport::getAttribute

Возвращает произвольный атрибут манифеста по ключу или `null`, если такого ключа нет. Сигнатура и версия — отдельные публичные свойства, а не атрибуты.

## Синтаксис

```php
mixed getAttribute (string $key)
```

## Пример

```php
$readme = $transport->getAttribute('readme');
```

## Смотрите также

-   [xPDOTransport.setAttribute](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.setattribute "xPDOTransport.setAttribute")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")