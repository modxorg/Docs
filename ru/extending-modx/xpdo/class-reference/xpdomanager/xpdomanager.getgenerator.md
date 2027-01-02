---
title: "xPDOManager.getGenerator"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.getgenerator"
---

## xPDOManager::getGenerator

Возвращает экземпляр [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator"), специфичный для драйвера, для текущего соединения.

- Класс разбирает схемы в классы и выполняет обратное проектирование схем из таблиц.
- Если класс генератора не удалось загрузить, xPDO записывает ошибку в журнал; отсутствующий класс вызывает `Error`, а не возвращает `null`.

## Синтаксис

```php
xPDOGenerator getGenerator ()
```

## Пример

```php
$manager = $xpdo->getManager();
$generator = $manager->getGenerator();
$generator->parseSchema($schemaFile, $outputDir);
```

## Смотрите также

-   [xPDOGenerator](extending-modx/xpdo/class-reference/xpdogenerator "xPDOGenerator")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")