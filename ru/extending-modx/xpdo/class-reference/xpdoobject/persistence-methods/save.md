---
title: "save"
description: "Сохраняет новые или измененные объекты в контейнере базы данных."
translation: "extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save"
---

## xPDOObject::save()

`save()` записывает этот объект и его изменённые поля в базу данных. Он сохраняет присоединённые объекты до или после основной записи — в зависимости от атрибута `owner` отношения.

## Синтаксис

``` php
boolean save ([boolean|integer $cacheFlag = null])
```

`$cacheFlag` управляет кешированием объекта для этого вызова. Передайте `true`, чтобы использовать настроенный срок жизни, целое число — число секунд, или `false`, чтобы не кешировать объект. Значение по умолчанию `null` оставляет собственный флаг кеширования объекта и не записывает в него срок жизни.

## Внешние ключи заполняются владельцем отношения

Связанные объекты попадают в базу через `addOne()` и `addMany()`, а атрибут `owner` определяет, кто записывает ключ:

| `owner` | Что происходит при `save()` |
| --- | --- |
| `local` | Внешний ключ записывается в связанный объект из ключа этого объекта, затем связанный объект сохраняется. |
| `foreign` | Сначала сохраняется связанный объект, затем его ключ записывается в локальное поле этого объекта. |

Если `owner` не задан, `save()` считает `foreign` для отношений с `cardinality="many"`, а `local` — для остальных. Это позволяет прикрепить объект к новому родителю, пока ключ родителя ещё неизвестен:

``` php
$product = $modx->newObject('Product');
$image = $modx->newObject('ProductImage');
$image->fromArray(array('file' => 'case.jpg'));

$product->addMany(array($image));
$product->save(); // сначала image, затем product_image.product_id
```

Значение `image_id` вы задаёте в самом объекте `ProductImage` через `fromArray()` или `set()`, а `product_id` xPDO подставляет из ключа `Product` при сохранении.

## Объекты с непрочитанными полями не сохраняются

Когда xPDO гидратирует строку, он помещает все поля класса в список `_lazy`, а затем убирает оттуда поля, которые были в строке. Запрос, выбирающий все столбцы, оставляет список пустым; запрос на часть столбцов — нет.

`save()` отказывается работать, пока `_lazy` не пуст. Он записывает `Attempt to save lazy object: ...` на уровне ERROR в лог MODX и возвращает `false`. Сначала прочитайте недостающие поля — `get()` загружает одно ленивое поле, `toArray()` — все — и только затем сохраняйте объект.

## Сгенерированный ключ попадает в объект

После INSERT в таблицу с автоинкрементным ключом xPDO записывает новое значение в поля объекта. Читайте его из объекта, а не из драйвера:

``` php
$page = $modx->newObject('modResource');
$page->fromArray(array('pagetitle' => 'My Page'));
$page->save();

echo $page->getPrimaryKey(); // новый id
```

`$modx->lastInsertId()` возвращает то же число в MySQL, но только для последнего выполненного запроса. Другие драйверы используют свой механизм (PostgreSQL использует `currval`), поэтому ключ лучше читать из объекта.

## Сообщения проверки

`save()` сначала выполняет `validate()` и возвращает `false` без записи, если проверка не прошла. В MODX проверку включает параметр `xPDO::OPT_VALIDATE_ON_SAVE`, поэтому в процессоре она уже действует. Причину хранит валидатор:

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

`addFieldError()` добавляет каждое сообщение в единственный объект ошибок MODX — `$modx->error`. Каждая запись — ассоциативный массив с ключами `id` и `msg`. В процессоре более короткая форма делает то же самое через `modError::checkValidation()`:

``` php
if (!$object->save()) {
    $modx->error->checkValidation($object);
    return $this->failure($modx->lexicon($objectType . '_err_save'));
}
```

Смотрите `addFieldError()` в `core/src/Revolution/Processors/Processor.php` и `checkValidation()` в `core/src/Revolution/Error/modError.php`.

## Смотрите также

- [validate](extending-modx/xpdo/class-reference/xpdoobject/validation/validate)
- [getValidator](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator)
- [remove](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove)
