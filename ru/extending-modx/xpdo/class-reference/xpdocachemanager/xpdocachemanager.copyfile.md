---
title: "xPDOCacheManager.copyFile"
description: "Копирует файл из исходного файла в целевой каталог."
translation: "extending-modx/xpdo/class-reference/xpdocachemanager/xpdocachemanager.copyfile"
---

## xPDOCacheManager::copyFile

Копирует исходный файл в целевой каталог. Параметры передаются необязательным третьим аргументом:

-   `copy_newer_only` - не копировать, если исходный файл старше целевого.
-   `copy_preserve_permissions` - если `true`, xPDO полностью пропускает `chmod`; разрешения исходного файла **не копируются**. По умолчанию `false`.
-   `copy_preserve_filemtime` - скопировать время изменения исходного файла, если возможно. По умолчанию `true`.
-   `copy_return_file_stat` - вернуть данные [stat()](http://www.php.net/stat) PHP в массиве результата. По умолчанию `false`.
-   `new_folder_permissions` - разрешения для новых каталогов в цели; также передаётся четвёртым аргументом `copyFile()`. По умолчанию значение зависит от umask (`0755` при umask `022`), а не от жёстко заданной константы.
-   `new_file_permissions` - разрешения для нового файла, если `copy_preserve_permissions` равно `false`. По умолчанию значение зависит от umask (`0644` при umask `022`).

## Синтаксис

```php
boolean|array copyFile (string $source, string $target, [array $options = array()])
```

## Пример

```php
$xpdo->cacheManager->copyFile('/my/path/to/file.txt','/my/new/path/dir/');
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
