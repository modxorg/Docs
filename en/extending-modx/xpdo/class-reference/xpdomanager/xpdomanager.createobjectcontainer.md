---
title: "xPDOManager.createObjectContainer"
description: "Creates the container for a persistent data object."
_old_id: "1279"
_old_uri: "2.x/class-reference/xpdomanager/xpdomanager.createobjectcontainer"
---

## xPDOManager::createObjectContainer()

Creates an object container (a table) for a persistent data object.

- An object container is a table; a source container is the data source (the database), created by `createSourceContainer()`.
- The table name comes from the schema. Related tables are **not** created.

## Syntax

``` php
boolean createObjectContainer (string $className)
```

## Examples

``` php
$manager = $xpdo->getManager();
$manager->createObjectContainer('Person');
```

In a MODX Snippet, use `$modx` and add the package with its model classes first:

``` php
$modx->addPackage('yourpkg',MODX_CORE_PATH.'components/yourpkg/model/','prefix_','Vendor\\YourPkg\\Model');
$manager = $modx->getManager();
$manager->createObjectContainer('Myobject');
```

The database prefix is independent of the MODX prefix: `modx_` for MODX, `mypkg_` for your package's tables.
