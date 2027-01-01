---
title: "modChunk.setContent"
translation: "extending-modx/core-model/modchunk/modchunk.setcontent"
description: "Установить содержимое чанка"
---

## modChunk::setContent

Устанавливает содержимое чанка. Возвращает `true`, только если сохранённое содержимое изменилось.

## Синтаксис

``` php
boolean setContent ($content [, array $options = array()])
```

| Параметр | Тип | Описание |
|---|---|---|
| `$content` | `mixed` | Новое значение для поля `content`. |
| `$options` | `array` | Игнорируется. |

Метод унаследован от `modElement` (`core/src/Revolution/modElement.php`).

## Пример

``` php
$chunk->setContent('<h2>Hello!</h2>');
```

## Смотрите также

- [modChunk](extending-modx/core-model/modchunk)
- [modChunk.getContent](extending-modx/core-model/modchunk/modchunk.getcontent)
