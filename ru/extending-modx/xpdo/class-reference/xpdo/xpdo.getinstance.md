---
title: "xPDO.getInstance"
description: "Получает или создаёт экземпляр xPDO по идентификатору."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getinstance"
---

## xPDO::getInstance

Возвращает экземпляр из `xPDO::$instances` по `$id`. Без `$id` берётся первый доступный экземпляр; если экземпляров нет, генерируется новый идентификатор.

`new xPDO(...)` создаёт объект при `$forceNew = true` или когда экземпляра с таким id нет. Для существующего экземпляра переданный `$config` объединяется с его конфигурацией. Если корректный экземпляр получить не удалось, выбрасывается `xPDOException`.

MODX переопределяет фабрику: `modX::getInstance()` создаёт экземпляры `modX` (`index.php`, `manager/index.php`).

## Синтаксис

``` php
static xPDO getInstance ([string $id = null], [array|ContainerInterface|null $config = null], [boolean $forceNew = false])
```

- `$id` — идентификатор экземпляра в `xPDO::$instances`.
- `$config` — контейнер сервисов (`ContainerInterface`) или массив настроек для нового экземпляра; с конфигурацией существующего экземпляра объединяется только массив.
- `$forceNew` — если `true`, всегда создаётся новый экземпляр, даже если такой id уже используется.


## Пример

``` php
$xpdo = xPDO::getInstance();
$xpdo2 = xPDO::getInstance('my-instance', array('cache_db' => false), true);
```

## Смотрите также

- [Подключения к базе данных](extending-modx/xpdo/create-xpdo-instance/connections)
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
