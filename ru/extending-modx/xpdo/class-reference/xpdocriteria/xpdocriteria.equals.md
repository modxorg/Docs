---
title: "xPDOCriteria.equals"
description: "Сравнивает эти критерии с другим объектом."
translation: "extending-modx/xpdo/class-reference/xpdocriteria/xpdocriteria.equals"
---

## xPDOCriteria::equals

Сравнивает критерии с другим объектом. Возвращает `true`, если у него те же SQL и привязки, иначе `false`.

## Синтаксис

```php
boolean equals (mixed $obj)
```

## Пример

```php
if ($criteriaA->equals($criteriaB)) {
    // одинаковые SQL и привязки
}
```

## Смотрите также

-   [xPDOCriteria](extending-modx/xpdo/class-reference/xpdocriteria "xPDOCriteria")