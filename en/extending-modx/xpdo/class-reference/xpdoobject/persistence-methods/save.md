---
title: "save"
description: "Persist new or changed objects to the database container."
_old_id: "1208"
_old_uri: "2.x/class-reference/xpdoobject/persistence-methods/save"
---

## xPDOObject::save()

`save()` writes this object and its changed fields to the database. It writes related objects before or after this object, depending on the relation's `owner` attribute.

## Syntax

``` php
boolean save ([boolean|integer $cacheFlag = null])
```

`$cacheFlag` controls caching for this call. Pass `true` to use the configured lifetime, an integer for a number of seconds, or `false` to skip caching. The default, `null`, keeps the object's own cache flag and does not store a lifetime in the object.

## Foreign Keys Are Filled In From the Relation Owner

Related objects reach the database through `addOne()` and `addMany()`, and the relation's `owner` attribute decides who writes the key:

| `owner` | What happens on `save()` |
| --- | --- |
| `local` | The foreign key is written into the related object from this object's key, then the related object is saved. |
| `foreign` | The related object is saved first, then its key is written into this object's local field. |

When `owner` is missing, `save()` assumes `foreign` for a relation with `cardinality="many"` and `local` otherwise. That lets you attach an object to a new parent before you know the parent's primary key:

``` php
$product = $modx->newObject('Product');
$image = $modx->newObject('ProductImage');
$image->fromArray(array('file' => 'case.jpg'));

$product->addMany(array($image));
$product->save(); // writes the image first, then product_image.product_id
```

## Objects With Unread Fields Are Not Saved

When xPDO hydrates a row, it puts every field of the class into the object's `_lazy` list. It then removes the fields the row actually contained. A query that selects every column leaves the list empty; a query that selects only some columns does not.

`save()` refuses to run while `_lazy` is not empty. It writes `Attempt to save lazy object: ...` at ERROR level to the MODX log and returns `false`. Read the missing fields first — `get()` fetches a single lazy field, `toArray()` fetches all of them — then save.

## The Generated Key Lands in the Object

After an INSERT into a table with a native auto-increment key, xPDO writes the new value into the object's fields. Read it from the object, not from the driver:

``` php
$page = $modx->newObject('modResource');
$page->fromArray(array('pagetitle' => 'My Page'));
$page->save();

echo $page->getPrimaryKey(); // the new id
```

`$modx->lastInsertId()` returns the same number on MySQL, but only for the query that ran last. Other drivers use their own mechanism (PostgreSQL uses `currval`), so read the primary key from the object instead.

## Validation Messages

`save()` runs `validate()` first and returns `false` without writing anything if validation fails. MODX enables this through `xPDO::OPT_VALIDATE_ON_SAVE`, so processors already have it on. The validator holds the reason:

``` php
if (!$object->save()) {
    $validator = $object->getValidator();
    if ($validator->hasMessages()) {
        foreach ($validator->getMessages() as $message) {
            $this->addFieldError($message['field'], $this->modx->lexicon($message['message']));
        }
    }
}
```

`addFieldError()` adds each message to MODX's single error object, `$modx->error`. Every entry is an associative array with `id` and `msg`. Inside a processor, the shorter form does the same through `modError::checkValidation()`:

``` php
if (!$object->save()) {
    $modx->error->checkValidation($object);
    return $this->failure($modx->lexicon($objectType . '_err_save'));
}
```

See `addFieldError()` in `core/src/Revolution/Processors/Processor.php` and `checkValidation()` in `core/src/Revolution/Error/modError.php`.

## See Also

- [validate](extending-modx/xpdo/class-reference/xpdoobject/validation/validate)
- [getValidator](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator)
- [remove](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove)