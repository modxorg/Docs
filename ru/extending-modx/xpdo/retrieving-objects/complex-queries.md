---
title: "Сложные запросы: xPDOCriteria и xPDOQuery"
translation: "extending-modx/xpdo/retrieving-objects/complex-queries"
---

## Обзор

`xPDOCriteria` и `xPDOQuery` — основные инструменты для построения **сложных** запросов к базе MODX. Классы живут в пространстве имён `xPDO\Om`; запрос создаётся через `$modx->newQuery('ClassName')`.

## Синтаксис из трёх частей (`CONJ:FIELD:OPERATOR`)

Ключ массива критериев объединяет три части в одной строке: **объединение** (AND/OR), **имя поля** и **оператор**:

```php
$query->where([
    // AND по умолчанию
    'name:LIKE' => "%example%",
    // Явное AND — то же, что по умолчанию
    'menuindex:>=' => 10,
    // OR — запрос будет (условие1 OR условие2)
    'OR:context_key:IN' => ['web', 'mgr'],
]);
```

- **Объединение** — необязательно, по умолчанию `AND`. Префикс `OR:` объединяет условия через логическое ИЛИ.
- **Поле** — любой столбец целевого класса.
- **Оператор** — один из поддерживаемых (`=`, `!=`, `>`, `>=`, `<`, `<=`, `LIKE`, `IN`, `NOT IN`, `BETWEEN`, `NOT BETWEEN` и др.); регистр не важен.

## Поведение LIKE

`LIKE` в xPDO **не** добавляет символы-шаблоны автоматически. Ставьте `%` (или `_`) в значении сами — это соответствует сырому SQL и исключает случайные совпадения:

```php
$query->where([
    // Совпадает с любым именем, содержащим "car"
    'name:LIKE' => "%car%",
]);
```

Без шаблона условие становится точным совпадением (`name LIKE 'car'`).

## Поведение IN

Значение `IN` должно быть **массивом**. xPDO подставляет элементы в SQL и приводит каждый к PHP-типу поля. Пустой массив игнорируется, в журнал пишется предупреждение:

```php
$query->where([
    'id:IN' => [1, 2, 3],
]);

// Пустой массив будет проигнорирован с предупреждением
$query->where([
    'id:IN' => [],
]);
```

Если в массиве смешанные типы, каждый элемент приводится к типу столбца (`int`, `float`, `string` и т. д.).

## Группы условий (`$condGroup` и `$conjunction`)

xPDO поддерживает **вложенные группы условий** через параметр `$condGroup` метода `where()`. Передайте массив групп или используйте `orWhere()` для логики ИЛИ:

```php
$query->where([
    // Группа 1 — условия объединяются через AND (по умолчанию)
    'menuindex:>' => 5,
    'menuindex:<=' => 20,
], xPDO::CONJUNCTION_AND);

// Группа OR — достаточно любого условия
$query->orWhere([
    'class_key' => 'MODX\\Revolution\\modResource',
    'context_key' => 'mgr',
]);
```

## `addDerivativeCriteria`: фильтр при наследовании из одной таблицы

При наследовании из одной таблицы (STI) xPDO добавляет скрытый столбец (обычно `class_key`) для различения дочерних типов. Для таких классов `newQuery()` автоматически вызывает `addDerivativeCriteria()` и добавляет `WHERE`, ограничивающий результат конкретным классом:

```php
// MyBase — родитель STI, MyChild наследует его
$q = $modx->newQuery('MyChild');
// В SQL будет: class_key = 'MyChild'
```

Обычно добавлять это вручную не нужно: метод не даёт запросу по дочернему классу вернуть строки родственного класса.

## Полный пример

```php
$query = $modx->newQuery('modResource');
$query->where([
    'published' => 1,
    'context_key:IN' => ['web', 'mgr'],
    'pagetitle:LIKE' => "%car%",
]);

// Отдельная группа условий на диапазон дат
$dateGroup = $modx->newQuery('modResource');
$dateGroup->where([
    'createdon:>=' => '2024-01-01',
    'createdon:<=' => '2024-12-31',
]);
$query->where($dateGroup);

$collection = $modx->getCollection('modResource', $query);
foreach ($collection as $resource) {
    echo $resource->get('id') . " – " . $resource->get('pagetitle') . "\n";
}
```

## Смотрите также

- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
- [Получение объектов](extending-modx/xpdo/retrieving-objects "Получение объектов")
- [xPDOCriteria](extending-modx/xpdo/class-reference/xpdocriteria "xPDOCriteria")
