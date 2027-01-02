---
title: "Removing Objects"
_old_id: "1206"
_old_uri: "2.x/getting-started/using-your-xpdo-model/removing-objects"
---

## xPDOObject.remove()

Removing an object in xPDO deletes its row from the database with [remove](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove "remove")():

``` php
$box = $xpdo->getObject('Box',134);

if ($box->remove() == false) {
   echo 'An error occurred while trying to remove the box!';
}
```

`remove()` returns `true` or `false`. Errors are also logged through `$xpdo->log`.

It also removes the object's **composite related objects**.

## xPDO.removeCollection($class, $criteria)

`removeCollection()` deletes multiple objects.

**Note:** The `removeCollection()` method is documented in the [xPDO class reference](extending-modx/xpdo/class-reference/xpdo/xpdo.removecollection).

## Examples

From modSessionHandler:

``` php
public function gc($max)
{
    $maxtime = time() - $this->gcMaxLifetime;

    return $this->modx->removeCollection(modSession::class, ["{$this->modx->escape('access')} < {$maxtime}"]);
}
```

**Warning**
Careful! If you do not specify your criteria correctly, you can wipe out an entire database table!

### Both parameters required

Both parameters are required: the object type and the array of selectors. To delete everything in a table, pass `array()` as the second parameter — every item will match and be deleted.

``` php
$modx->removeCollection('objectName', array());
```

### Does not remove composites

Unlike `remove()`, `removeCollection()` does not remove composite related objects automatically.
