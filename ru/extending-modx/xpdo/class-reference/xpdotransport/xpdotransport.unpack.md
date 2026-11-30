---
title: "xPDOTransport.unpack"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.unpack"
---

## xPDOTransport::unpack

Распаковывает архив транспортного пакета в целевой каталог и возвращает манифест, прочитанный из `manifest.php`, или `null`, если прочитать манифест не удалось. Это манифест, а не флаг успеха. Аргумент `$state` указывает, упакован ли архив или уже распакован.

## Синтаксис

```php
array|null unpack (xPDO &$xpdo, string $from, string $to, [integer $state = xPDOTransport::STATE_PACKED])
```

## Пример

```php
xPDOTransport::unpack($xpdo, MODX_CORE_PATH . 'packages/my_package.transport.zip', MODX_CORE_PATH . 'packages/');
```

## Смотрите также

-   [xPDOTransport.retrieve](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.retrieve "xPDOTransport.retrieve")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")