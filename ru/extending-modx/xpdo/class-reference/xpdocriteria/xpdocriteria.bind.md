---
title: "xPDOCriteria.bind"
description: "Связывает значения с критериями."
translation: "extending-modx/xpdo/class-reference/xpdocriteria/xpdocriteria.bind"
---

## xPDOCriteria::bind

Связывает значения с критериями по значению или по ссылке. Метод меняет привязки на месте и ничего не возвращает. После этого критерии можно подготовить и выполнить.

## Синтаксис

```php
void bind ([array $bindings = array()], [boolean $byValue = true], [boolean $cacheFlag = false])
```

## Пример

```php
$criteria->bind(array(':id' => 42));
```

## Смотрите также

-   [xPDOCriteria.toSQL](extending-modx/xpdo/class-reference/xpdocriteria/xpdocriteria.tosql "xPDOCriteria.toSQL")
-   [xPDOCriteria](extending-modx/xpdo/class-reference/xpdocriteria "xPDOCriteria")