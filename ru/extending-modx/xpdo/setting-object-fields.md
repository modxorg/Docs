---
title: "Установка полей объекта"
translation: "extending-modx/xpdo/setting-object-fields"
---

## Одиночные объекты

Полученный объект можно изменить, задав поля. Поля меняются только в памяти, пока объект не сохранён в базе.

### set

Основной способ — `set()`:

```php
$myBox->set('width',10);
$myBox->set('height',4);
```

Третий параметр `set()` — `$vType`: строка с форматом значения или функция, которая задаёт поле вместо поведения по умолчанию. Пример:

```php
/* Установите дату как целое число метки времени Unix, а не строковую дату */
$myBox->set('birthday',432432543,'integer');

/* Установите размер окна на основе ширины и высоты с помощью пользовательской функции */
function setDim($k,$v,&$obj) {
   $w = $obj->get('width');
   $h = $obj->get('height');
   $dim = $w * $h;
   $obj->set($k,$dim);
}
$myBox->set('dimension','','setDim');
```

### fromArray

Ещё способ — `fromArray()`:

```php
$myBox->fromArray(array(
   'width' => 5,
   'height' => 10,
));
```

`xPDOObject::fromArray()` принимает пять параметров. Первый — массив значений. Второй, `$keyPrefix`, удаляет префикс из ключей массива перед установкой. Типичный случай — `$_POST`:

```php
// Скажем так:
// $_POST = array(
//    'test_w' => 12,
//    'test_h' => 13,
// );
$myBox->fromArray($_POST,'test_');

echo $myBox->get('w'); // prints '12'
```

Третий параметр, `$setPrimaryKeys`, по умолчанию `false`. Он разрешает задавать первичный ключ — это нужно для новых объектов с заданным идентификатором:

```php
$myBox = $xpdo->newObject('Box');
$myBox->fromArray(array(
   'id' => 23,
   'width' => 5,
   'height' => 5,
),'',true);

echo $myBox->get('id'); // prints '23'
```

Четвёртый параметр, `$rawValues`, по умолчанию `false`. При `true` значения пишутся без вызова `set()`: проверка типа поля не выполняется, и поле не помечается как «грязное».

Пятый параметр, `$adhocValues`, при `true` задаёт любые переданные значения как свойства объекта, даже если их нет среди полей. Пример:

```php
$myBox->fromArray(array(
  'width' => 5,
  'notRealField' => 'boo',
),'',false,false,true);
```

Это переопределяется опцией `xPDO::OPT_HYDRATE_ADHOC_FIELDS = true` в конфигурации xPDO: тогда пятый параметр всегда `true`.

### save

`save()` записывает поля в базу.

```php
$myBox->save();
```

Сразу выполняется `UPDATE` (или `CREATE`).

## Несколько объектов за раз

Для пакетных обновлений используйте `xPDO->updateCollection($className, $setValues, $criteria)`.

Параметры:

-   `$className`: название модели для обновления
-   `$setValues`: массив с ключами `key => value` для установки
-   `$criteria`: экземпляр или массив `xPDO\Om\xPDOCriteria`, представляющий условие, для которого необходимо обновить коллекции.

Пример:

```php
$modx->updateCollection('modResource', ['published' => true], ['published' => false]);
```

Метод возвращает число обновлённых строк.

**Будьте осторожны**: без критериев или с неверными критериями метод затронет множество строк.
