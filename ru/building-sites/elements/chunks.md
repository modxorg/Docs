---
title: "Чанки"
sortorder: "3"
translation: "building-sites/elements/chunks"
---

Чанк — переиспользуемый статический текст: строка контактов или подпись об авторском праве. Логики в чанке нет. Чанк может вызывать [сниппет](extending-modx/snippets "Сниппеты").

## Создание

Создайте чанк в дереве элементов: **Элементы** → **Чанки** → **Создать чанк**.

![](chunk_example.jpg)

## Использование

Вызовите чанк по имени в шаблоне или в содержимом ресурса:

``` php
[[$chunkName]]
```

MODX заменяет этот тег содержимым чанка.

Свойства передают так. Чанк `intro`:

> Привет, `[[+name]]`. У тебя есть `[[+messageCount]]` сообщений.

``` php
[[$intro? &name=`George` &messageCount=`12`]]
```

> Привет, George. У тебя есть 12 сообщений.

Плейсхолдеры можно взять из [переменной шаблона](building-sites/elements/template-variables "Переменные шаблона"):

``` php
[[!$intro? &name=`[[*usersName]]` &messageCount=`[[*messageCount]]`]]
```

Или поставить теги ресурса прямо в чанк:

``` php
Привет, [[*usersName]]. У тебя есть [[*messageCount]] сообщений.
```

## Смотрите также

- [modChunk](extending-modx/core-model/modchunk "modChunk")