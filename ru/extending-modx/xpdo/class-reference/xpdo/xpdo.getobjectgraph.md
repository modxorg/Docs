---
title: "xPDO.getObjectGraph"
description: "Извлекает один экземпляр объекта и связанные объекты, определенные графиком, по заданным критериям."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getobjectgraph"
---

## xPDO::getObjectGraph

Извлекает один экземпляр объекта и связанные с ним объекты, описанные графом.

- `$graph` — массив или объект JSON, описывающий отношения от `$className`.
- Критерии — значение первичного ключа, массив значений первичного ключа для объектов с составным первичным ключом или объект `xPDOCriteria`.
- Возвращает `null`, если класс не найден или по критериям объект не найден.

**Горячие модели**
Для `getObjectGraph` нужна модель данных объекта: держите под рукой XML-схему с объектами и их отношениями. Присоединение объекта без описанного отношения завершает метод ошибкой!

## Синтаксис

```php
xPDOObject|null getObjectGraph (string $className, array|str $graph, [xPDOCriteria|array|str|int $criteria = null], [bool|int $cacheFlag = true])
```

## Пример использования шаблонных переменных

### Пример чего НЕ нужно делать

Не используйте `getObjectGraph` для чтения значений TV MODX:

```php
// НЕ ДЕЛАЙ ЭТОГО!!! У TV есть особые методы
$page = $modx->getObjectGraph('modResource', '{"TemplateVarResources":{}}',123);
$output = '';
foreach ($page->TemplateVarResources as $tv) {
    $output .= $tv->get('value');  // или сделать что-то еще с этим значением
}
return $output;
```

**Берегись!**
Один объект может быть присоединён к _коллекции_ связанных объектов, хотя вы запрашивали один.

Такой способ чтения TV иногда даёт странные значения в кодировке JSON, в основном непригодные. Не используйте `getObjectGraph` для значений TV, кроме случаев, когда значения — простой текст или целые числа **и** ни у одной TV нет значения по умолчанию. Значения по умолчанию хранятся в других местах базы данных, поэтому используйте вспомогательную функцию `getTVValue`.

### Используйте вспомогательную функцию getTVValue

Вместо этого используйте `getTVValue` и `setTVValue`:

```php
$page = $modx->getObject('modResource', 123);
return $page->getTVValue('my_tv_name');
// or (faster)
return $page->getTVValue($tvId); // (ID of the TV)
```

## Пример

Получите объект Box с идентификатором 134 вместе с уже загруженными связанными экземплярами BoxColors и Color.

```php
$box = $xpdo->getObjectGraph('Box', array('BoxColors' => array('Color' => array())), 134);
foreach ($box->getMany('BoxColors') as $boxColor) {
    echo $boxColor->getOne('Color')->get('name');
}
```

Тот же пример, использующий параметр `$graph` в формате JSON.

```php
$box = $xpdo->getObjectGraph('Box', '{"BoxColors":{"Color":{}}}', 134);
foreach ($box->getMany('BoxColors') as $boxColor) {
    echo $boxColor->getOne('Color')->get('name');
}
```

**Нет дополнительных запросов**
`getObjectGraph` получает данные из связанных таблиц одним запросом. Для объектов, уже загруженных из `$graph`, вызовы `getMany()` и `getOne()` не создают дополнительных запросов.

## Смотрите также

-   [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
-   [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
-   [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
-   [xPDO.getCollectionGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollectiongraph "xPDO.getCollectionGraph")
-   [xPDO.getIterator](extending-modx/xpdo/class-reference/xpdo/xpdo.getiterator "xPDO.getIterator")
-   [xPDOObject::load](extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/load "xPDOObject::load")
-   [xPDO](extending-modx/xpdo "xPDO")
