---
title: "xPDOTransport.checkDependencies"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.checkdependencies"
---

## xPDOTransport::checkDependencies

Проверяет требования платформы, объявленные транспортом, и возвращает массив неудовлетворённых зависимостей. Пустой массив означает, что все требования выполнены. Зависимости от пакетов здесь не проверяются — их обрабатывает `modTransportPackage::checkDependencies()`.

## Синтаксис

``` php
array checkDependencies ([array $options = array()])
```

## Пример

``` php
if (empty($transport->checkDependencies())) {
    // все требования выполнены
}
```

## Смотрите также

-   [xPDOTransport.checkPlatformDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.checkplatformdependencies "xPDOTransport.checkPlatformDependencies")
-   [xPDOTransport.getDependencies](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.getdependencies "xPDOTransport.getDependencies")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")