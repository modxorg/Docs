---
title: "modResource.duplicate"
translation: "extending-modx/core-model/modresource/modresource.duplicate"
description: "Дублировать ресурс вместе с ТВ и группами"
---

## modResource.duplicate

Создаёт копию ресурса со свежим ID. Метод сохраняет `pagetitle`, если не переданы `newName` или `prefixDuplicate`. Поля публикации следуют `publishedMode`. Значения Template Variables и членство в группах ресурсов копируются.

Метод возвращает новый `modResource`. Если копию не удалось сохранить, он возвращает строку лексикона `resource_err_duplicate`. Вне `modX` он возвращает `false`. Метод дублирует дочерние ресурсы рекурсивно, пока не отключено `duplicateChildren`. Рекурсия останавливается, если у пользователя нет политики `add_children`. Если политики `add_children` нет, метод возвращает уже сохранённую копию без потомков.

## Синтаксис

``` php
mixed duplicate ([array $options = array()])
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| `newName` | string | pagetitle для копии |
| `prefixDuplicate` | boolean | добавить к pagetitle префикс из записи лексикона `duplicate_of` |
| `publishedMode` | string | `preserve` (по умолчанию), `publish` или `unpublish` |
| `overrides` | array | значения полей, накладываемые на копию |
| `parent` | int | родитель копии, по умолчанию тот же родитель |
| `preserve_alias` | boolean | оставить исходный alias вместо его пересборки, по умолчанию `false` |
| `preserve_menuindex` | boolean | оставить исходный menuindex вместо дописывания в конец, по умолчанию `false` |
| `global_duplicate_uri_check` | boolean | проверять уникальность alias во всех контекстах, по умолчанию `false` |
| `duplicateChildren` | boolean | дублировать и потомков, по умолчанию `true` |

## Пример

``` php
$resource = $modx->getObject('modResource', array('id' => 5));
$copy = $resource->duplicate(array(
    'newName' => 'foobar copy',
    'publishedMode' => 'unpublish',
));
```

## Смотрите также

- [modResource](extending-modx/core-model/modresource)
- [modResource.getAliasPath](extending-modx/core-model/modresource/modresource.getaliaspath)
