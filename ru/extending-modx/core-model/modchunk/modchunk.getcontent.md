---
title: "modChunk.getContent"
translation: "extending-modx/core-model/modchunk/modchunk.getcontent"
description: "Получить исходный необработанный контент для чанка"
---

## modChunk::getContent

Возвращает исходный контент чанка с необработанными тегами. См. [Парсинг MODX тегов](extending-modx/parsing-tags).

## Синтаксис

``` php
string getContent ([array $options = array()])
```

| Параметр | Тип | Описание |
|---|---|---|
| `$options` | `array` | Необязательный. Ключ `content` задаёт контент вместо чтения сохранённого, но только пока контент ещё не установлен. По умолчанию `[]`. |

Метод унаследован от `modElement` (`core/src/Revolution/modElement.php`). `modChunk` его не объявляет. Для статического чанка метод читает исходный файл и, если файл отличается от сохранённого контента, записывает его обратно через `save()`. Запись выполняется только для экземпляров, загруженных из БД (`!isNew()`).

## Пример

``` php
$chunk = $modx->getObject('modChunk',array('name' => 'MyChunk'));
if ($chunk) {
  $content = $chunk->getContent();
}
```

## Смотрите также

- [modChunk](extending-modx/core-model/modchunk)
- [modChunk.setContent](extending-modx/core-model/modchunk/modchunk.setcontent)
- [Парсинг MODX тегов](extending-modx/parsing-tags)
