---
title: "Complex Queries with xPDOCriteria and xPDOQuery"
_old_id: "1219"
_old_uri: "2.x/getting-started/introduction-to-the-xpdo-object-model/understanding-xpdocriteria-and-xpdoquery"
---

## Overview

`xPDOCriteria` and `xPDOQuery` are the primary tools for building **complex** queries against the MODX database. They live in the `xPDO\Om` namespace; create a query with `$modx->newQuery('ClassName')`.

## Three‑Part Key Syntax (`CONJ:FIELD:OPERATOR`)

A criteria key can pack three parts into one string: a **conjunction** (AND/OR), the **field** name and an **operator**:

```php
$query->where([
    // AND conjunction (default)
    'name:LIKE' => "%example%",            // name LIKE "%example%"
    // Explicit AND – same as default
    'menuindex:>=' => 10,                   // menuindex >= 10
    // OR conjunction – query will be (condition1 OR condition2)
    'OR:context_key:IN' => ['web', 'mgr'],
]);
```

- **Conjunction** – optional (`AND` is assumed). Use `OR:` to group conditions with logical OR.
- **Field** – any column of the target class.
- **Operator** – one of the supported operators (`=`, `!=`, `>`, `>=`, `<`, `<=`, `LIKE`, `IN`, `NOT IN`, `BETWEEN`, `NOT BETWEEN`, …). The operator is case‑insensitive.

The three‑part syntax mirrors the implementation in `xPDO\Om\xPDOCriteria::parseCriteria()` and is documented in the source at `core/vendor/xpdo/xpdo/src/xPDO/Om/xPDOQuery.php`.

## LIKE Behaviour

`LIKE` in xPDO does **not** automatically add wildcard characters. You must include `%` (or `_`) in the value yourself. This mirrors raw SQL semantics and prevents accidental matches:

```php
$query->where([
    // Correct – matches any name containing "car"
    'name:LIKE' => "%car%",
]);
```

Without a wildcard, the condition is an exact match (`name LIKE 'car'`).

## IN Behaviour

The `IN` value must be an **array**. xPDO inlines the values into SQL and type‑casts each element from the field’s metadata. Empty arrays are ignored and a **warning** is logged:

```php
// Safe usage – array of integers
$query->where([
    'id:IN' => [1, 2, 3],
]);

// Empty array – will be ignored and a warning emitted
$query->where([
    'id:IN' => [],
]);
```

If the array contains mixed types, each element is cast to the column’s PHP type (`int`, `float`, `string`, …) before being interpolated.

## Condition Grouping (`$condGroup` and `$conjunction`)

`where()` supports **nested condition groups** through `$condGroup`. Pass an array of groups, or use `orWhere()` for OR logic:

```php
$query->where([
    // Group 1 – ANDed together (default)
    'menuindex:>' => 5,
    'menuindex:<=' => 20,
], xPDO::CONJUNCTION_AND);

// OR group – any of the conditions may match
$query->orWhere([
    'class_key' => 'MODX\\Revolution\\modResource',
    'context_key' => 'mgr',
]);
```

## `addDerivativeCriteria` – Automatic Filter for Single‑Table Inheritance

In **single‑table inheritance (STI)**, xPDO adds a hidden column (often `class_key`) to distinguish child types. For such classes, `newQuery()` calls `addDerivativeCriteria()` automatically and adds a `WHERE` clause that limits results to the concrete class:

```php
// Assuming `MyBase` is an STI parent and `MyChild` extends it
$q = $modx->newQuery('MyChild');
// The generated SQL will contain: "class_key = 'MyChild'"
```

Normally you do not need to add it manually: the method keeps subclass queries from returning rows of a sibling subclass.

## Full Example

```php
$query = $modx->newQuery('modResource');
$query->where([
    'published' => 1,
    'context_key:IN' => ['web', 'mgr'],
    // LIKE with explicit wildcards
    'pagetitle:LIKE' => "%car%",
]);

// Add a custom condition group for date range
$dateGroup = $modx->newQuery('modResource');
$dateGroup->where([
    'createdon:>=' => '2024-01-01',
    'createdon:<=' => '2024-12-31',
]);
$query->where($dateGroup);

$collection = $modx->getCollection('modResource', $query);
foreach ($collection as $resource) {
    echo $resource->get('id') . " – " . $resource->get('pagetitle') . "\n";
}
```

## See Also

- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
- [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
- [xPDOCriteria](extending-modx/xpdo/class-reference/xpdocriteria "xPDOCriteria")
