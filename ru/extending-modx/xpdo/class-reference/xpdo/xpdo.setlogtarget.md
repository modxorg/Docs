---
title: "xPDO.setLogTarget"
description: "Устанавливает цель журнала для вызовов xPDO::_log()."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.setlogtarget"
---

## xPDO::setLogTarget

Устанавливает цель журнала для вызовов `xPDO::_log()` и возвращает прежнюю цель.

Значения `$target`:

-   `ECHO` — выводит сообщение в стандартный поток вывода.
-   `HTML` — выводит сообщение в стандартный поток вывода с HTML-форматированием.
-   `FILE` — записывает сообщение в файл журнала.
-   Массив с ключом `target`, равным одной из перечисленных целей. Для `'target' => 'FILE'` добавьте ключ `options` с массивом, содержащим `filename` и/или `filepath`.
-   `ARRAY`: добавляет отформатированное сообщение в `options.var` (массив или объект `ArrayAccess`).
-   `ARRAY_EXTENDED`: добавляет в `options.var` массив с ключами `content` и `level`.

`ARRAY` и `ARRAY_EXTENDED` обрабатываются самим `xPDO::_log()`; в лексиконе системной настройки MODX перечислены только `FILE`, `HTML` и `ECHO`.


## Синтаксис

```php
mixed setLogTarget ([string|array $target = 'ECHO'])
```

## Примеры

```php
$xpdo->setLogTarget('HTML');
```

```php
$xpdo->setLogLevel(xPDO::LOG_LEVEL_WARN);
$xpdo->setLogTarget(array(
   'target' => 'FILE',
   'options' => array(
       'filename' => 'install.' . strftime('%Y-%m-%dT%H:%M:%S')
    )
));
```

## Смотрите также

-   [xPDO](extending-modx/xpdo "xPDO")
-   [xPDO.log](extending-modx/xpdo/class-reference/xpdo/xpdo.log)
