---
title: "modResource.canPreviewResource"
translation: "extending-modx/core-model/modresource/modresource.canpreviewresource"
description: "Проверить, что цель предпросмотра существует и не удалена"
---

## modResource.canPreviewResource

Проверяет, что цель предпросмотра существует и не удалена.

Первый барьер — проверка нулевого ID `strpos($targetId, 0) === 0`: при совпадении этой проверки метод пишет в журнал `resource_err_preview_no_zero_id` и возвращает `false`. В текущей реализации целое `0` интерпретируется как NUL-байт, поэтому эта проверка не срабатывает для ID, записанного с ведущей цифрой `0`.

Затем цель загружается и должна существовать и не быть удалённой. Иначе метод пишет `resource_err_preview_target_not_found` или соответствующее сообщение `*_deleted` и возвращает `false`.

Каждый неудачный путь пишет в журнал ошибок сообщение лексикона `resource_err_preview_*`. `$sourceId` только определяет, какое именно сообщение будет записано. Предпросмотр самим собой — когда `$sourceId` равен `$targetId` или не передан вовсе — получает собственные записи.

В ядре его вызывает только `getPreviewUrl()`.

## Синтаксис

``` php
boolean canPreviewResource (int|string $targetId [, int|string|null $sourceId = null])
```

- `$targetId` _(int|string)_ ID ресурса, который будут предпросматривать
- `$sourceId` _(int|string|null)_ ID ресурса, с которого запросили предпросмотр, по умолчанию `null`

## Пример

``` php
$resource = $modx->getObject('modResource', array('id' => 5));
if ($resource->canPreviewResource(5)) {
    $url = $resource->getPreviewUrl();
}
```

## Смотрите также

- [modResource](extending-modx/core-model/modresource)
- [modResource.getPreviewUrl](extending-modx/core-model/modresource/modresource.getpreviewurl)
