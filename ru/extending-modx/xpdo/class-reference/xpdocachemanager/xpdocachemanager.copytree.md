---
title: "xPDOCacheManager.copyTree"
description: "Рекурсивно копирует дерево каталогов из исходного каталога в целевой каталог."
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.copytree"
---

## xPDOCacheManager::copyTree

Рекурсивно копирует дерево каталогов в целевой каталог. Параметры:

-   `new_folder_permissions` - разрешения для новых каталогов в цели. По умолчанию значение зависит от umask (`0755` при umask `022`).
-   `new_file_permissions` - разрешения для новых файлов, если `copy_preserve_permissions` равно `false`. По умолчанию значение зависит от umask (`0644` при umask `022`). Также передаётся четвёртым аргументом `copyTree()` — в `copyFile()` четвёртый аргумент задаёт `new_folder_permissions`.
-   `copy_exclude_items` - массив имён файлов, которые нужно пропустить.
-   `copy_exclude_patterns` - массив или строка шаблонов, которые нужно исключить.

## Синтаксис

```php
array|boolean copyTree (string $source, string $target, [array $options = array()])
```

## Пример

```php
$xpdo->cacheManager->copyTree('/my/old/dir/','/my/new/dir/');
```

## Смотрите также

1. [xPDOCacheManager.copyFile](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.copyfile)
2. [xPDOCacheManager.copyTree](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.copytree)
3. [xPDOCacheManager.delete](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.delete)
4. [xPDOCacheManager.deleteTree](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.deletetree)
5. [xPDOCacheManager.endsWith](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.endswith)
6. [xPDOCacheManager.escapeSingleQuotes](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.escapesinglequotes)
7. [xPDOCacheManager.get](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.get)
8. [xPDOCacheManager.getCachePath](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.getcachepath)
9. [xPDOCacheManager.getCacheProvider](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.getcacheprovider)
10. [xPDOCacheManager.matches](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.matches)
11. [xPDOCacheManager.replace](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.replace)
12. [xPDOCacheManager.writeFile](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.writefile)
13. [xPDOCacheManager.set](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.set)
14. [xPDOCacheManager.writeTree](extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.writetree)
15. [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")
