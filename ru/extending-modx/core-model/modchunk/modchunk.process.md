---
title: "modChunk.process"
translation: "extending-modx/core-model/modchunk/modchunk.process"
description: "Отрендерить Chunk с заданными свойствами и вернуть вывод"
---

## modChunk::process

Отрисовывает чанк и возвращает результат.

1. `modElement::process` объединяет переданные свойства с сохранёнными свойствами и property set, применяет входной фильтр и загружает контент.
2. Парсер ищет в теле теги `[[...]]`. Каждое свойство доступно как плейсхолдер `[[+key]]`. Обход повторяется не более `parser_max_iterations` раз, по умолчанию 10. `parser_max_iterations` не является системной настройкой. Подробнее: [Парсинг MODX тегов](extending-modx/parsing-tags).
3. Выполняется выходной фильтр.
4. Результат кэшируемого чанка попадает в кэш элементов на время запроса. Повторный вызов с тем же тегом использует этот результат.

## Синтаксис

``` php
string process ([array|string $properties = null, string $content = null])
```

| Параметр | Тип | Описание |
|---|---|---|
| `$properties` | `array` или `string` | Объединяются со свойствами чанка и property set перед отрисовкой, переданные значения перекрывают сохранённые. По умолчанию `null`. |
| `$content` | `string` или `null` | Подменяет сохранённый контент чанка на этот вызов, но только если контент ещё не установлен. Значения не из строки игнорируются. По умолчанию `null`. |

Метод объявлен в `modChunk` (`core/src/Revolution/modChunk.php`) и переопределяет `modElement::process` (`core/src/Revolution/modElement.php`).

## Пример

``` php
$chunk = $modx->getObject('modChunk', ['name' => 'MyChunk']);
$chunk->setContent('<p>Hello, [[+name]]!</p>');
echo $chunk->process([
    'name' => 'staff',
]);
```

## Смотрите также

- [modChunk](extending-modx/core-model/modchunk)
- [modChunk.getContent](extending-modx/core-model/modchunk/modchunk.getcontent)
- [modChunk.setContent](extending-modx/core-model/modchunk/modchunk.setcontent)
- [Парсинг MODX тегов](extending-modx/parsing-tags)
