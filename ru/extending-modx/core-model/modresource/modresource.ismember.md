---
title: "modResource.isMember"
translation: "extending-modx/core-model/modresource/modresource.ismember"
description: "Проверить, входит ли ресурс в одну или несколько групп ресурсов"
---

## modResource::isMember

Проверяет, входит ли ресурс в одну или несколько групп ресурсов.

## Синтаксис

``` php
boolean isMember (string|array $groups [, boolean $matchAll = false])
```

| Параметр | Описание |
| --- | --- |
| `$groups` | Имя группы ресурсов или массив имён групп ресурсов |
| `$matchAll` | `true` — требовать членства во всех группах массива; `false` (по умолчанию) — достаточно членства хотя бы в одной. `$matchAll` влияет только для массива `$groups`. |

## Пример

Получить объект ресурса:

``` php
$resource = $modx->getObject('modResource', array('id' => 2));
```

Проверить членство в группе ресурсов 'Marketing':

``` php
$resource->isMember('Marketing');
```

Проверить членство в группе 'Marketing' или 'Finances':

``` php
$resource->isMember(array('Marketing', 'Finances'));
```

Проверить членство одновременно в обеих группах 'Marketing' и 'Finances':

``` php
$resource->isMember(array('Marketing', 'Finances'), true);
```

## Смотрите также

- [modResource](extending-modx/core-model/modresource)
