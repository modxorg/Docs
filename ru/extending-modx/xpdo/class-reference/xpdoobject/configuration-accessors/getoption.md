---
title: "getOption"
description: "Получает значение параметра для этого экземпляра xPDOObject, используя параметры xPDO, если не существует конкретного параметра."
translation: "extending-modx/xpdo/class-reference/xpdoobject/configuration-accessors/getoption"
---

## xPDOObject::getOption()

Возвращает значение параметра; если у объекта его нет, используется конфигурация xPDO.

## Синтаксис

```php
mixed getOption (string $key [, array|null $options [, mixed $default]] )
```


-   `$key`: ключ настройки или опции для загрузки.
-   `$options`: источник параметра — `null` для поиска в конфигурации xPDO или массив параметров.
-   `$default`: значение, возвращаемое, когда ключ не найден.

## Примеры

### Получение параметра

Возвращает параметр `xPDO::OPT_HYDRATE_FIELDS`.

```php
$hydrateFields = $object->getOption(xPDO::OPT_HYDRATE_FIELDS);
```

Возвращает параметр `test`; если он не задан — «123».

```php
$test = $object->getOption('test',null,'123');
```

Ищет `depth` в `$props`, затем в конфигурации объекта; если ключ не найден, возвращает 10.

```php
$props = array();
$depth = $object->getOption('depth',$props,10);
echo $depth; // prints 10

$object->setOption('depth',20);
$depth = $object->getOption('depth',$props,10);
echo $depth; // prints 20

$props['depth'] = 30;
$depth = $object->getOption('depth',$props,10);
echo $depth; // prints 30
```
