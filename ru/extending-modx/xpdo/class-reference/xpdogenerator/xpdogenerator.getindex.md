---
title: "xPDOGenerator.getIndex"
translation: "extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.getindex"
---

## xPDOGenerator::getIndex

Возвращает определение индекса в виде строки XML-атрибута. В генераторе MySQL `PRI` превращается в `pk`, `UNI` — в `unique`, `MUL` — в `index`; для неизвестного значения возвращается пустая строка.

## Синтаксис

```php
string getIndex (mixed $index)
```

## Пример


```php
$generator = $manager->getGenerator();
$index = $generator->getIndex($indexName);
```

## Смотрите также

-   [writeSchema](extending-modx/xpdo/class-reference/xpdogenerator/xpdogenerator.writeschema "writeSchema")
-   [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator")
