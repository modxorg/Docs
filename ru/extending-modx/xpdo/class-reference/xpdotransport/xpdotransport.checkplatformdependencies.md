---
title: "xPDOTransport.checkPlatformDependencies"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.checkplatformdependencies"
---

## xPDOTransport::checkPlatformDependencies

Проверяет требования платформы в `$dependencies` и возвращает неудовлетворённые из них. Обрабатывается только ключ `php`; все остальные ключи (включая `extensions`) возвращаются как неудовлетворённые. Пустой массив означает, что все требования выполнены.

## Синтаксис

```php
array checkPlatformDependencies (array $dependencies)
```

## Пример

```php
$missing = xPDOTransport::checkPlatformDependencies(array(
    'php' => '>=8.1',
));
```

## Смотрите также

-   [xPDOTransport.getDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getdependencies "xPDOTransport.getDependencies")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")