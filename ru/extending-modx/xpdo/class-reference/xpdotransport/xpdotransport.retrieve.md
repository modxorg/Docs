---
title: "xPDOTransport.retrieve"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.retrieve"
---

## xPDOTransport::retrieve

Распаковывает архив транспортного пакета, уже находящийся на диске, в целевой каталог. Возвращает полученный объект `xPDOTransport` или `null`, если исходный файл отсутствует или целевой каталог недоступен для записи. `$state` указывает, упакован ли источник; метод ничего не скачивает.

## Синтаксис

```php
xPDOTransport|null retrieve (xPDO &$xpdo, string $source, string $target, [integer $state = xPDOTransport::STATE_PACKED])
```

## Пример

```php
$transport = xPDOTransport::retrieve($xpdo, MODX_CORE_PATH . 'packages/my_package.transport.zip', MODX_CORE_PATH . 'packages/');
```

## Смотрите также

-   [xPDOTransport.unpack](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.unpack "xPDOTransport.unpack")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")