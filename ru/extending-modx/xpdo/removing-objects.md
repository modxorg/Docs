---
title: "Удаление Объектов"
translation: "extending-modx/xpdo/removing-objects"
---

## xPDOObject.remove()

При удалении объекта xPDO удаляет его строку из базы данных — см. [удаление](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove "удаление"):

```php
$box = $xpdo->getObject('Box',134);

if ($box->remove() == false) {
   echo 'An error occurred while trying to remove the box!';
}
```

`remove()` возвращает `true` или `false`. Ошибки пишутся в `$xpdo->log`.

Также удаляются **составные связанные объекты** этого объекта.

## xPDO.removeCollection($class, $criteria)

`removeCollection()` удаляет несколько объектов.

[xPDO class reference](extending-modx/xpdo/class-reference/xpdo/xpdo.removecollection)

## Примеры

Из modSessionHandler:

```php
public function gc($max)
{
    $maxtime = time() - $this->gcMaxLifetime;

    return $this->modx->removeCollection(modSession::class, ["{$this->modx->escape('access')} < {$maxtime}"]);
}
```

**Внимание**
Осторожно! Если вы не указали критерии правильно, можно удалить всю таблицу базы данных!

### Оба параметра обязательны

Оба параметра обязательны: тип объекта и массив селекторов. Чтобы удалить всё из таблицы, передайте `array()` вторым параметром — совпадут и будут удалены все записи.

```php
$modx->removeCollection('objectName', array());
```

### Не удаляет составные объекты

`removeCollection()`, в отличие от `remove()`, не удаляет составные связанные объекты автоматически.
