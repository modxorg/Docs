---
title: "modResource.save"
translation: "extending-modx/core-model/modresource/modresource.save"
description: "Сохранить ресурс и обновить зависящие от него URI"
---

## modResource.save

Записывает ресурс в базу данных. Новая запись получает `createdon` от текущего времени и `createdby` от вошедшего пользователя, если они ещё пусты.

При включённых `friendly_urls` метод пересчитывает `uri`, когда он пуст или когда изменилось влияющее на него поле: `alias`, `alias_visible`, `parent`, `context_key`, `content_type`, `isfolder`, `uri_override`. После успешного сохранения, если изменилось одно из этих полей, метод обновляет URI потомков рекурсивно. Задайте `refreshURIs` в `true` перед вызовом метода, чтобы принудительно запустить это обновление. Независимо от `friendly_urls` метод распространяет изменённый `context_key` на все дочерние ресурсы после успешного сохранения.

Сам метод событий не вызывает. Проверка политики доступа `save` выполняется в `modAccessibleObject::save()`. Процессоры менеджера вызывают `OnBeforeDocFormSave` и `OnDocFormSave` вокруг своих вызовов.

## Синтаксис

``` php
boolean save ([boolean $cacheFlag = null])
```

- `$cacheFlag` _(boolean)_ передаётся родительской реализации для управления кэшированием сохранённого объекта, по умолчанию `null`

## Пример

``` php
$resource = $modx->getObject('modResource', array('id' => 5));
$resource->set('pagetitle', 'foobar');
$resource->save();
```

## Смотрите также

- [modResource](extending-modx/core-model/modresource)
- [modResource.getAliasPath](extending-modx/core-model/modresource/modresource.getaliaspath)
- [modResource.clearCache](extending-modx/core-model/modresource/modresource.clearcache)
