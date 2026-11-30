---
title: "xPDOCacheManager.copyTree"
description: "Recursively copies a directory tree from a source directory to a target directory."
_old_id: "1261"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.copytree"
---

## xPDOCacheManager::copyTree

Recursively copies a directory tree into the target directory. Options:

- `new_folder_permissions` - Permissions for new directories in the target. Defaults to the umask-derived value (`0755` with umask `022`).
- `new_file_permissions` - Permissions for new files when `copy_preserve_permissions` is false. Defaults to the umask-derived value (`0644` with umask `022`). Also accepted as the fourth argument of `copyTree()` — in `copyFile()` the fourth argument is `new_folder_permissions`.
- `copy_exclude_items` - An array of file names to skip.
- `copy_exclude_patterns` - An array or string of patterns to exclude.

## Syntax

``` php
array|boolean copyTree (string $source, string $target, [array $options = array()])
```

## Example

``` php
$xpdo->cacheManager->copyTree('/my/old/dir/','/my/new/dir/');
```

## See Also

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
