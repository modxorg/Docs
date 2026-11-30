---
title: "getCollectionGraph"
translation: "extending-modx/xpdo/retrieving-objects/graphs"
---

## Overview

`getCollectionGraph()` загружает связанные объекты по JSON-хэшу во втором аргументе: метод присоединяет связанные таблицы. Хэш можно вложить, чтобы получить объекты связанных объектов:

```php
$posts = $modx->getCollectionGraph('BlogPost', '{"Comments":{}}');
foreach ($posts as $post) {
    foreach ($post->Comments as $comment) {
        /* ...делаем что-то с каждым комментарием... */
    }
}
// ИЛИ, присоединяясь к связанным объектам связанных объектов
$TFR = $modx->getCollectionGraph('TrackingformsResources', '{ "Resources":{ "MassUnit":{}, "VolumeUnit":{} } }', 123 );
```

Имена таблиц в запросе xPDO берёт из псевдонимов модели — например, `trackingforms_resources`, `resources` и `unit`.

Не задавайте ограничение для `getCollectionGraph` через `xPDOQuery`: лимит считает выбранные строки, а не объекты верхнего уровня (например, `BlogPost`). Результат может оказаться неожиданным.

## Пример сниппета

Пример загружает несколько связанных объектов. В XML-схеме **Zip** могут быть описаны агрегатные отношения `TZ`, `ST` и `CT`.

```php
<?php
$out = false;
$xpdo->setPackage('sw_zipCode', MODX_BASE_PATH.'wsw/model/', 'sw_');
$collection= $xpdo->getCollectionGraph('Zip', '{"TZ":{},"ST":{},"CT":{}}', $lookupZip);
foreach ($collection as $obj)
{
    if (is_object($obj))
    {
        $out = $obj->toArray();                      // 'Zip'
        $out['timezone'] = $obj->TZ->get('tzname');
        $out['state'] = $obj->ST->get('statename');
        $out['county'] = $obj->CT->get('countyname');
    }
}
return $out;
?>
```


Если фильтровать результат через `$xpdo->newQuery()` и в присоединяемых классах есть одинаковые поля, например `id`, xPDO не вернёт результат. Добавьте к имени поля префикс класса: `myClassName.id`.

### Вызов сниппета

```php
[[!zipCollectionGraph?lookupZip=`32117`]]
```

### Вывод

```php
Array
(
    [id] => 32117
    [city] => Daytona Beach
    [areacode] => 386
    [lat] => 29.233
    [lon] => -81.0479
    [sw_county_id] => 1800
    [sw_states_id] => 15
    [sw_timezones_id] => 4
    [timezone] => Eastern
    [state] => Florida
    [county] => Volusia
)
```

### Эквивалент MySQL

```php
$xpdo->setPackage('sw_zipCode', MODX_BASE_PATH.'wsw/model/', 'sw_');
$collection= $xpdo->getCollectionGraph('Zip', '{"TZ":{},"ST":{},"CT":{}}', $lookupZip);
```

В MySQL:

```sql
SELECT *
FROM `sw_zips` AS Z
LEFT JOIN `sw_county` AS CT ON CT.`id` = Z.`sw_county_id`
LEFT JOIN `sw_states` AS ST ON ST.`id` = Z.`sw_states_id`
LEFT JOIN `sw_timezones` AS TZ ON TZ.`id` = Z.`sw_timezones_id`
WHERE Z.`id` = 32117
```

### Схема

Схема упрощена для примера:

```xml
<model package="sw_zipCode" version="3.0" baseClass="xPDO\Om\xPDOObject" platform="mysql" defaultEngine="MyISAM">
<object class="City" table="city" extends="xPDOSimpleObject">
    <field key="cityname" dbtype="varchar" precision="50" phptype="string" null="false"/>
</object>
<object class="Cityzip" table="cityzip" extends="xPDOSimpleObject">
    <field key="city" dbtype="int" precision="10" phptype="integer" null="false"/>
    <field key="zip" dbtype="int" precision="5" phptype="integer" null="false"/>
</object>
<object class="County" table="county" extends="xPDOSimpleObject">
    <field key="countyname" dbtype="varchar" precision="35" phptype="string" null="true" index="index"/>
</object>
<object class="States" table="states" extends="xPDOSimpleObject">
    <field key="statename" dbtype="varchar" precision="40" phptype="string" null="false" index="index"/>
    <field key="abbrv" dbtype="char" precision="2" phptype="string" null="false"/>
</object>
<object class="Timezones" table="timezones" extends="xPDOSimpleObject">
    <field key="tzname" dbtype="varchar" precision="20" phptype="string" null="true" index="index"/>
</object>
<object class="Zip" table="zips" extends="xPDOSimpleObject">
    <field key="city" dbtype="varchar" precision="50" phptype="string" null="true"/>
    <field key="areacode" dbtype="int" precision="3" phptype="integer" null="true"/>
    <field key="lat" dbtype="float" phptype="float" null="true"/>
    <field key="lon" dbtype="float" phptype="float" null="true"/>
    <field key="sw_county_id" dbtype="int" precision="4" phptype="integer" null="false" index="pk"/>
    <field key="sw_states_id" dbtype="int" precision="2" phptype="integer" null="false" index="pk"/>
    <field key="sw_timezones_id" dbtype="int" precision="2" phptype="integer" null="false" index="pk"/>

    <aggregate alias="TZ" class="Timezones" local="tz_id" foreign="id" cardinality="one" owner="foreign" />
    <aggregate alias="ST" class="County" local="sw_county_id" foreign="id" cardinality="one" owner="foreign" />
    <aggregate alias="CT" class="States" local="sw_states_id" foreign="id" cardinality="one" owner="foreign" />
</object>
</model>
```


## Другой пример

Частый случай — страницы MODX и их TV. Фильтрация по TV иногда не работает: значения в базе хранятся не так, как вы ожидаете. Пример:

```php
$criteria = $modx->newQuery('modResource');
$criteria->where(['parent' => 12]);
$pages = $modx->getCollectionGraph(
    'modResource',
    '{"TemplateVarResources":{"TemplateVar":{}}}',
    $criteria
);

foreach ($pages as $page) {
    foreach ($page->TemplateVarResources as $tv) {
        // Делаем действия с TV
        $tv->TemplateVar->get('name');
        $tv->get('value');
    }
}
```

## Комментарии

1. Соединение задаётся через [Создание экземпляра xPDO](extending-modx/xpdo/create-xpdo-instance "Создание экземпляра xPDO"), включая [гидратацию полей](extending-modx/xpdo/create-xpdo-instance/hydrating-fields "Hydrating Fields").
2. Сверьте имя пакета в схеме с пакетом соединения и учтите префикс таблиц в базе данных.
3. Отношения смотрят от главной таблицы — здесь `Zip`. Доступ к ним идёт через псевдонимы, указанные в схеме.

## Дополнительные примечания

При проблемах с xPDO проверьте два места:

- Сначала схему. Пройдите отношения снизу вверх и посмотрите, где ошибка.
- Затем результат: часто проблема в том, что вы его не понимаете.
    - Если объект представляет одну сущность (например, пользователя), базовые отношения должны быть 1:1 или «многие» на другой стороне (`$this->user`).
    - Для «многие ко многим» (пользователи и группы), вероятно, понадобится отдельный цикл, чтобы отфильтровать вложенное отношение.
    - Агрегатные отношения обычно единичные: удаление никак не влияет на связанные данные.
    - Композитные отношения обычно множественные: удаление удаляет и все дочерние отношения.
    - Имена в схеме должны читаться: `Cityhaszips` понятнее, чем `Cityzip`.
    - Не используйте одно имя класса в нескольких местах схемы: это сбивает с толку при написании кода.
    - xPDO быстрый. Если запросы заняли много времени, проверьте схему.
    - Стройте отношения вокруг первичных ключей, где это возможно.
    - Проверьте JSON-хэш: `{" TZ ": {}," ST ": {}," CT ": {}}`.
