---
title: "xPDO.getOption"
description: "Получает значение параметра конфигурации xPDO по ключу."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getoption"
---

## xPDO::getOption

Получает значение параметра конфигурации xPDO по ключу.

## Синтаксис

```php
mixed getOption (string $key [, array|null $options [, mixed $default [, boolean $skipEmpty]]] )
```

-   `$key`: ключ настройки или опции для загрузки. Также может быть массивом ключей — в этом случае возвращается массив значений.
-   `$options`: источник настройки или опции. Либо null (который пытается найти ключ в основной конфигурации), либо массив параметров.
-   `$default`: значение, которое возвращается, если ключ не найден.
-   `$skipEmpty`: если установлено значение `true`, `$default` также будет возвращено, если значение `$key's` является пустой строкой. Добавлено в xPDO 2.2.1 / MODX 2.2.0-rc2.


## Примеры

Получить префикс таблицы:

```php
$tablePrefix = $xpdo->getOption(xPDO::OPT_TABLE_PREFIX);
```

Взять параметр из переданного массива; если его там нет, проверить `$xpdo->config`; если и там нет, вернуть `false`:

```php
$mySetting = $xpdo->getOption('my_setting',$myConfig,false);
```

## Смотрите также

-   [xPDO.setOption](extending-modx/xpdo/class-reference/xpdo/xpdo.setoption "xPDO.setOption")
-   [xPDO](extending-modx/xpdo "xPDO")
