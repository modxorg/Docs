---
title: "remove"
description: "Удаляет постоянный экземпляр объекта навсегда."
translation: "extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove"
---

## xPDOObject::remove()

Удаляет строку этого объекта и все строки, связанные с ним отношениями `composite`.

## Синтаксис

``` php
boolean remove ([array $ancestors = array ()])
```

Метод сам заполняет `$ancestors`, чтобы разорвать циклические ссылки. Передавайте его только при удалении нескольких объектов, которые ссылаются друг на друга.

## Композиции удаляются первыми

Перед удалением своей строки метод обходит `_composites`. Для отношения с `cardinality="many"` он вызывает `getMany()` и `remove()` для каждого найденного объекта, для `cardinality="one"` — `getOne()` и `remove()`. Он обрабатывает каждый найденный объект так же, поэтому удаление идёт до самого низа дерева.

Метод **не** обходит отношения `aggregate`. Объекты, которые только ссылаются на этот объект через `aggregate`, остаются в базе.

> [!CAUTION]
> У `modResource` пять композитных отношений, и одно из них — `Children`:
>
> | Псевдоним | Класс | Внешний ключ |
> | --- | --- | --- |
> | `Children` | `MODX\Revolution\modResource` | `parent` |
> | `TemplateVarResources` | `MODX\Revolution\modTemplateVarResource` | `contentid` |
> | `ResourceGroupResources` | `MODX\Revolution\modResourceGroupResource` | `document` |
> | `Acls` | `MODX\Revolution\modAccessResource` | `target` |
> | `ContextResources` | `MODX\Revolution\modContextResource` | `resource` |
>
> Поэтому `remove()` у одного ресурса удаляет всё поддерево дочерних ресурсов вместе со значениями TV, назначениями групп ресурсов, правами и настройками контекста, принадлежащими каждому ресурсу этого поддерева. Чтобы вывести ресурс из дерева, не потеряв его, установите `deleted` и `published` и переместите его в корзину вместо удаления. Смотрите [Удаление объектов](extending-modx/xpdo/removing-objects).

## Возвращает false без первичного ключа

У нового объекта ещё нет первичного ключа, и `remove()` не строит для него INSERT. Метод сразу возвращает `false` — без запроса и без сообщения в логе.

## Примеры

Удалить один объект, у которого нет композитных отношений:

``` php
$snippet = $modx->getObject('modSnippet', 12);

if (!$snippet->remove()) {
    return 'The snippet was not removed.';
}
```

Переместить дочерние ресурсы в корзину вместо удаления дерева:

``` php
$resource = $modx->getObject('modResource', 5);

foreach ($resource->getMany('Children') as $child) {
    $child->set('deleted', true);
    $child->set('published', false);
    $child->save();
}
```

## Смотрите также

- [Удаление объектов](extending-modx/xpdo/removing-objects)
- [save](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save)
