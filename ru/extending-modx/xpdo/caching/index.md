---
title: "Кэширование"
translation: "extending-modx/xpdo/caching"
---

## Глобальная конфигурация


Задайте `xPDO::OPT_CACHE_PATH` в `$options` [конструктора xPDO](extending-modx/xpdo/create-xpdo-instance "Конструктор xPDO"): абсолютный путь, куда xPDO пишет файлы кэша. Тот же путь задаёт расположение файлов журнала, если они включены, — поэтому его нужно указать даже при кэшировании не в файлы.

Остальные глобальные опции нужны, чтобы изменить раздел и провайдер кэша по умолчанию:

-   `xPDO::OPT_CACHE_HANDLER` - Это определяет провайдера кэша или производный класс `xPDOCache`, который реализует методы кэширования xPDO. (по умолчанию `xPDO\Cache\xPDOFileCache`)
-   `xPDO::OPT_CACHE_KEY` - Это определяет раздел кэша или экземпляр производного класса `xPDOCache`, определенного как обработчик кэша или _провайдер_. (`default=default`)
-   `xPDO::OPT_CACHE_EXPIRES` - Это определяет время истечения кеша по умолчанию в секундах для всех разделов кеша, если они не настроены специально.(`default=0`)

У каждого провайдера кэша есть свои параметры.

## Кэширующие провайдеры и разделы

Провайдер по умолчанию — `xPDOFileCache`, реализация файлового кэширования.

Чтобы добавить свой провайдер, расширьте базовый класс `xPDOCache` и укажите производный класс в `xPDO::OPT_CACHE_HANDLER`.

Производная реализация `xPDOCache` должна находиться в пакете, который загружает конструктор. Для такой предварительной загрузки используйте `xPDO::OPT_BASE_PACKAGES` — в том числе в переопределённом конструкторе при расширении xPDO.

## Манипуляции с кешем

`$xpdo->cacheManager` — объект [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager"), доступный после вызова `$xpdo->getCacheManager()`.

```php
$str = 'Мои кэшированные данные.';
$xpdo->cacheManager->set('testdata', $str);

echo $xpdo->cacheManager->get('testdata');
// outputs: Мои кэшированные данные.

$xpdo->cacheManager->delete('testdata');
```

Здесь используется раздел по умолчанию из глобальной конфигурации `xPDOCacheManager`.

## Использование определенных разделов кэша

Чтобы записать данные в конкретный раздел, либо передайте его конфигурацию каждому вызову `xPDOCacheManager`, либо получите провайдер раздела и вызовите его методы напрямую.

Пример передачи конфигурации в методы `xPDOCacheManager`:

```php
$cacheOptions = array(
    xPDO::OPT_CACHE_KEY => 'myCache',
    xPDO::OPT_CACHE_HANDLER => 'xPDO\\Cache\\xPDOAPCCache',
);

$xpdo->cacheManager->set('testdata', 'Мои кэшированные данные.', 0, $cacheOptions);

echo $xpdo->cacheManager->get('testdata', $cacheOptions);
// outputs: Мои кэшированные данные.

$xpdo->cacheManager->delete('testdata', $cacheOptions);
```

Будет использоваться экземпляр `xPDO\Cache\xPDOAPCCache`. `xPDOCache::getCacheKey()` разделяет записи провайдера по пространствам имён.

```php
$myCache = $xpdo->cacheManager->getCacheProvider('myCache', array(
    xPDO::OPT_CACHE_KEY => 'myCache',
    xPDO::OPT_CACHE_HANDLER => 'xPDO\\Cache\\xPDOAPCCache',
));

$myCache->set('testdata', 'Мои кэшированные данные.');

echo $myCache->get('testdata');
// outputs: Мои кэшированные данные.

$myCache->delete('testdata');
```

## Смотрите также

-   [xPDOCacheManager](extending-modx/xpdo/class-reference/xpdocachemanager "xPDOCacheManager")

1. [Caching Tutorial - Basic Snippets](extending-modx/caching/example)
2. [Caching Tutorial - Lifetimes](extending-modx/caching/lifetimes)
