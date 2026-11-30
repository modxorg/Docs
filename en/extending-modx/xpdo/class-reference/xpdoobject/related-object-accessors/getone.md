---
title: "getOne"
description: "Gets an object related to this instance by a foreign key relationship."
_old_id: "1176"
_old_uri: "2.x/class-reference/xpdoobject/related-object-accessors/getone"
---

## xPDOObject::getOne()

Gets the object related to this instance through a foreign key.

Use it for 1:? (one:zero-or-one) or 1:1 relationships. The difference is a schema convention: set the nullability of the foreign-key field accordingly. `getOne()` itself does not check that attribute.

## Syntax

``` php
xPDOObject|null getOne (
   string $alias,
   [mixed $criteria = null],
   [boolean|integer $cacheFlag = true]
)
```

## Example

Print a user's email from the related `modUserProfile`:

``` php
$user = $modx->getObject('modUser',1);
$profile = $user->getOne('Profile');
echo $profile->get('email');
// prints "a@bc.com"
```

## See Also

- [getMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany "getMany")
- [Working with Related Objects](extending-modx/xpdo/retrieving-objects/related-objects "Working with Related Objects")
