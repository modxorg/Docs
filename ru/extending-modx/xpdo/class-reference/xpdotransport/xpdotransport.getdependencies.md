---
title: "xPDOTransport.getDependencies"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getdependencies"
---

## xPDOTransport::getDependencies

Возвращает массив требований из атрибута `requires` манифеста, объединённый с необязательным аргументом `$requires`. Какие именно ключи присутствуют в этом массиве, кодом не гарантируется.

## Синтаксис

```php
array getDependencies ([array $requires = array()])
```

## Пример

```php
$deps = $transport->getDependencies();
```

## Смотрите также

-   [xPDOTransport.checkDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.checkdependencies "xPDOTransport.checkDependencies")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")