---
title: "xPDOTransport.satisfies"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.satisfies"
---

## xPDOTransport::satisfies

Проверяет версию по ограничению с операторами семантических версий: `>=`, `<`, `~` и `*`. Несколько ограничений разделяются запятой: `1.*` эквивалентно `>=1,<2`.

## Синтаксис

```php
boolean satisfies (string $version, string $constraint)
```

## Пример

```php
if (xPDOTransport::satisfies($installed, '>=1.0.0')) {
    // constraint met
}
```

## Смотрите также

-   [xPDOTransport.nextSignificantRelease](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.nextsignificantrelease "xPDOTransport.nextSignificantRelease")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
