---
title: "modChunk.remove"
translation: "extending-modx/core-model/modchunk/modchunk.remove"
description: "Удалить Chunk, вызвав OnChunkBeforeRemove и OnChunkRemove"
---

## modChunk::remove

Удаляет запись чанка вместе со связанными записями: связями с property set и записями ACL элемента. Исходный файл статического чанка метод не удаляет. Процессор `Element/Chunk/Remove` удаляет файл через `cleanupStaticFiles()`, если включена настройка `static_elements_automate_chunks` и другой чанк не использует тот же файл.

Оба события вызываются только если xPDO-экземпляр чанка — `modX`: `OnChunkBeforeRemove` до удаления, `OnChunkRemove` после успешного удаления. Каждому событию передаются ссылка на `chunk` и массив `ancestors`. Родительская реализация сначала проверяет политику доступа `remove`. При неудачном удалении в журнал пишется `chunk_err_remove`.

## Синтаксис

``` php
boolean remove ([array $ancestors = []])
```

| Параметр | Тип | Описание |
|---|---|---|
| `$ancestors` | `array` | Уже удалённые записи, чтобы составные ссылки не зацикливались. По умолчанию `[]`. |

Метод объявлен в `modChunk` (`core/src/Revolution/modChunk.php`). Родительская реализация: `modAccessibleObject::remove` (`core/src/Revolution/modAccessibleObject.php`).

## Пример

``` php
$chunk = $modx->getObject('modChunk', ['name' => 'MyChunk']);
if ($chunk) {
    $chunk->remove();
}
```

## Смотрите также

- [modChunk](extending-modx/core-model/modchunk)
- [OnChunkBeforeRemove](extending-modx/plugins/system-events/onchunkbeforeremove)
- [OnChunkRemove](extending-modx/plugins/system-events/onchunkremove)
