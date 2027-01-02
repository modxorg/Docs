---
title: "removeValidationRules"
description: "Удаляет одно или несколько правил проверки из этого экземпляра."
translation: "extending-modx/xpdo/class-reference/xpdoobject/validation/removevalidationrules"
---

## xPDOObject::removeValidationRules()

## Синтаксис

```php
void removeValidationRules ([string $field = null], [array $rules = array()])
```

`$field` очищает все правила поля. Непустой `$rules` удаляет только названные правила. Без аргументов метод очищает все правила объекта.

## Примеры

Удалите все правила из этого объекта Book.

```php
$book = $xpdo->getObject('Book',1);
$book->removeValidationRules();
```
