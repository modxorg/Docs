---
title: "xPDOManager.removeObjectContainer"
description: "Удаляет таблицу, если она существует."
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removeobjectcontainer"
---

## xPDOManager::removeObjectContainer()

Удаляет таблицу, если она существует.

Работает, только если для таблицы есть класс xPDO и его пакет загружен. MODX не удалит таблицу, которую не описал слой ORM.

## Синтаксис

```php
boolean removeObjectContainer (string $className)
```

## Примеры

Удаление таблицы объекта `Person`:

```php
$manager = $xpdo->getManager();
$manager->removeObjectContainer('Person');
```

## Альтернативы

После удаления или переименования базовых классов xPDO может потребоваться ручной запрос `DROP TABLE`.

```php
$removed = $modx->exec('DROP TABLE IF EXISTS your_table');
if ($removed === false && $modx->errorCode() !== '' && $modx->errorCode() !== PDO::ERR_NONE) {
    print 'Не удалось удалить таблицу! ОШИБКА: ' . print_r($modx->pdo->errorInfo(),true);
}
else {
    print 'Таблица успешно удалена.';
}
```
