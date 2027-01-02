---
title: "xPDO.getObject"
description: "Извлекает один экземпляр объекта по заданным критериям."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getobject"
---

## xPDO::getObject

Извлекает один экземпляр объекта по заданным критериям.

Критерии — значение первичного ключа, массив значений первичного ключа (для объектов с составным первичным ключом), объект `xPDOCriteria` или **сырой SQL**. Если `$criteria` не указан, класс не найден или объект не найден по критериям, возвращается `null`.

> **Важно:** не передавайте в критерии непроверенные пользовательские данные. **Всегда очищайте значение, приводите его к целому числу для первичного ключа или передавайте в виде массива**, если оно получено от пользователя, чтобы избежать SQL-инъекций или доступа к данным, которые не должны быть доступны. xPDO пытается выявлять и предотвращать SQL-инъекции, но поскольку он также поддерживает критерии в виде сырого SQL, неочищенные критерии могут сделать код уязвимым.

## Синтаксис

```php
xPDO\Om\xPDOObject|null getObject (string $className, [xPDO\Om\xPDOCriteria|array|str|int $criteria = null], [bool|int $cacheFlag = true])
```

## Пример

### Простейший пример (встроенные объекты)

`getObject` извлекает ресурсы MODX (например, страницу) по идентификатору:

```php
$page = $modx->getObject('modResource', ['id' => 555]);
$output = $page->get('pagetitle');
```

**xPDO против MODX**
Объект `$modx` расширяет xPDO, поэтому в сниппетах и других ситуациях можно использовать `$modx`, даже если примеры на этой странице используют `$xpdo`.

Любой объект MODX доступен по его имени — обычно к знакомому имени добавляют `mod`:

| Распространённое имя | Имя объекта | Примечание |
| --- | --- | --- |
| Page | modResource | Страница — лишь одно из проявлений `modResource`; через него также получают веб-ссылки, символические ссылки и статические ресурсы. |
| Chunk | modChunk | |
| User | modUser | |
| Template | modTemplate | |
| Snippet | modSnippet | |

Полное определение объектов MODX — в `core/model/schema/modx.mysql.schema.xml`.

Если нужны другие атрибуты объекта (например, TV страницы), см. [getObjectGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getobjectgraph "xPDO.getObjectGraph").

### Простейший пример (пользовательские объекты)

Проще всего получить объект по первичному ключу — значением или массивом, например `Box` с идентификатором 134:

```php
$box = $xpdo->getObject('Box', 134);
$box = $xpdo->getObject('Box', array('id'=>134));
```

Если объект расширяет `xPDOSimpleObject`, столбец первичного ключа называется `id`:

```xml
<object class="modPropertySet" table="property_set" extends="xPDOSimpleObject">
```

Иначе первичный ключ задан узлом `<index alias="PRIMARY">`:

```xml
<object class="MyObject" table="my_object" extends="xPDOObject">
    <field key="object_id" dbtype="int" precision="11" phptype="integer" null="false" index="pk"  generated="native" />
    <!-- ... stuff here ... -->
    <index alias="PRIMARY" name="PRIMARY" primary="true" unique="true">
        <column key="object_id" collation="A" null="false" />
    </index>
</object>
```

### Другие столбцы

Поиск возможен не только по первичному ключу, но и по другим столбцам:

```php
$box = $xpdo->getObject('Box', array('color'=>'blue'));
```

### Комплексные критерии

Сложные условия задаются через [xPDO query](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery"):

```php
$query = $modx->newQuery('MyObject');
$query->where( array('wheels:>=' => 3) );
$myobj = $xpdo->getObject('MyObject', $query);
```

## Смотрите также

-   [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
-   [xPDO.getObjectGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getobjectgraph "xPDO.getObjectGraph")
-   [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
-   [xPDO.getCollectionGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollectiongraph "xPDO.getCollectionGraph")
-   [xPDO.getIterator](extending-modx/xpdo/class-reference/xpdo/xpdo.getiterator "xPDO.getIterator")
-   [xPDOObject::load](extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/load "xPDOObject::load")
-   [xPDO.query](extending-modx/xpdo/class-reference/xpdo/xpdo.query "xPDO.query")
-   [xPDO](extending-modx/xpdo "xPDO")
