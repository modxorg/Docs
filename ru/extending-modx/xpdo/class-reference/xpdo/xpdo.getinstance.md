---
title: "xPDO.getInstance"
description: "Получает или создаёт экземпляр xPDO по идентификатору."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getinstance"
---

## xPDO::getInstance

Возвращает существующий экземпляр из `xPDO::$instances` по `$id`. Если `$id` не передан, используется первый доступный экземпляр; если экземпляров нет, генерируется новый идентификатор.

Новый объект создаётся через `new xPDO(...)` при `$forceNew = true` или когда экземпляра с таким id нет. Переданный для существующего экземпляра `$config` объединяется с его конфигурацией. Если получить корректный экземпляр не удалось, выбрасывается `xPDOException`.

## Синтаксис

``` php
static xPDO getInstance ([string $id = null], [array $config = null], [boolean $forceNew = false])
```

- `$id` — идентификатор экземпляра в `xPDO::$instances`.
- `$config` — массив настроек для нового экземпляра либо дополнительные параметры, объединяемые с настройками существующего.
- `$forceNew` — если `true`, всегда создаётся новый экземпляр, даже если такой id уже используется.

## Пример

``` php
$xpdo = xPDO::getInstance();
$xpdo2 = xPDO::getInstance('my-instance', array('cache_db' => false), true);
```

## Смотрите также

- [Подключения к базе данных](extending-modx/xpdo/create-xpdo-instance/connections)
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
