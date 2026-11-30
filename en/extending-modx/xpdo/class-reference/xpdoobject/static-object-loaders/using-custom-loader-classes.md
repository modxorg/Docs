---
title: "Using Custom Loader Classes"
_old_id: "1221"
_old_uri: "2.x/class-reference/xpdoobject/static-object-loaders/using-custom-loader-classes"
---

Define these static methods in an `xPDOObject` subclass, including a driver-specific class, to override how its rows load:

| Method | Reached via `xPDO::call()` | How to intercept |
|---|---|---|
| `load()` | Yes | Override the method |
| `loadCollection()` | Yes | Override the method |
| `loadCollectionGraph()` | Yes | Override the method |
| `_loadInstance()` | Yes | Override the method; called when an iterator or `hydrateGraph()` hydrates objects |
| `_loadRows()` | No | Called directly from `load()` inside `xPDOObject`; override `load()` and call your own `_loadRows()` |
| `_loadCollectionInstance()` | No | Called directly from `loadCollection()` inside `xPDOObject`; override `loadCollection()` and call your own `_loadCollectionInstance()` |

In xPDO 3.x, `xPDO::call()` resolves the platform class and invokes the static method on it.

Overrides add behavior to the object and collection methods of [xPDO](extending-modx/xpdo "xPDO") and [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject"): for example, a security check or i18n processing before a row loads.

In MODX, `modAccessibleObject` overrides `_loadInstance()`, `_loadCollectionInstance()`, `load()` and `loadCollection()`: it checks the `load` policy and sets the instance to `null` when the check fails (`modAccessibleObject.php:35-70`).

