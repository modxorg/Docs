---
title: "Using Custom Object Loaders"
_old_id: "1222"
_old_uri: "2.x/extending-your-xpdo-model/overriding-derived-behavior/using-custom-object-loaders"
---

## Change the Way xPDO Loads Data

Provide any of these static methods in a custom `xPDOObject` subclass, including a driver-specific class, to override loading:

- \_loadRows
- \_loadInstance
- \_loadCollectionInstance
- load
- loadCollection
- loadCollectionGraph

MODX objects already override these loaders: `modAccessibleObject::_loadInstance()` and `_loadCollectionInstance()` call `checkPolicy('load')` and discard the object when access is denied (`modAccessibleObject.php:35-70`). If you override them for a MODX object, keep or reimplement that check.

Use `xPDO::call()` for this.

Use overrides for security checks or i18n processing before a row is loaded.

See also: [xPDO](extending-modx/xpdo "xPDO") and [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject").


