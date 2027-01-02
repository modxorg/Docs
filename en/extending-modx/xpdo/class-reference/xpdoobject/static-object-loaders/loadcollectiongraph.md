---
title: "loadCollectionGraph"
description: "This function is responsible for loading a collection of object instances, as well as related object instances specified in a class \"graph\", from the tables…"
_old_id: "1193"
_old_uri: "2.x/class-reference/xpdoobject/static-object-loaders/loadcollectiongraph"
---

## xPDOObject::loadCollectionGraph()

Loads a collection of object instances and related instances named in a class **graph** from the tables of the related classes.

Pass `$graph` as a string for `bindGraph()` to parse it as JSON, or use an array:

- key — a relation alias;
- value for a relation with no nested relations — an empty array, so the relation is still recognized.

## Syntax

``` php
static array loadCollectionGraph(xPDO &$xpdo, string $className, string|array $graph, mixed $criteria, boolean|integer $cacheFlag)
```

