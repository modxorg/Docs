---
title: "xPDOTransport.nextSignificantRelease"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.nextsignificantrelease"
---

## xPDOTransport::nextSignificantRelease

Возвращает следующий значимый релиз для указанной версии: последняя компонента отбрасывается, предыдущая увеличивается. `satisfies()` использует его внутренне для ограничений `~` и `.*`.

## Синтаксис

```php
string nextSignificantRelease (string $version)
```

## Пример

```php
$next = xPDOTransport::nextSignificantRelease('1.2.3'); // '1.3'
```

## Смотрите также

-   [xPDOTransport.satisfies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.satisfies "xPDOTransport.satisfies")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")