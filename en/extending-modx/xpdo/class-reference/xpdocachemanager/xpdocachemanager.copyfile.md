---
title: "xPDOCacheManager.copyFile"
description: "Copies a file from a source file to a target directory."
_old_id: "1260"
_old_uri: "2.x/class-reference/xpdocachemanager/xpdocachemanager.copyfile"
---

## xPDOCacheManager::copyFile

Copies a source file into a target directory. Options go in the optional third argument:

- `copy_newer_only` - Skip the copy when the source is older than the target.
- `copy_preserve_permissions` - When true, xPDO skips chmod; the source permissions are **not** copied. Defaults to `false`.
- `copy_preserve_filemtime` - Copy the modification time from the source if possible. Defaults to `true`.
- `copy_return_file_stat` - Return PHP [stat()](http://www.php.net/stat) data in the result array. Defaults to `false`.
- `new_folder_permissions` - Permissions for new directories in the target; also accepted as the fourth argument of `copyFile()`. Defaults to the umask-derived value (`0755` with umask `022`), not a hard-coded constant.
- `new_file_permissions` - Permissions for the new file when `copy_preserve_permissions` is false. Defaults to the umask-derived value (`0644` with umask `022`).

## Syntax

``` php
boolean|array copyFile (string $source, string $target, [array $options = array()])
```

## Example

``` php
$xpdo->cacheManager->copyFile('/my/path/to/file.txt','/my/new/path/dir/');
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
