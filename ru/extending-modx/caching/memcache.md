---
title: "Использование Memcache"
translation: "extending-modx/caching/memcache"
---

## Требования

- Работающий сервер memcached и адрес, на котором он слушает
- [Расширение PHP memcached](https://www.php.net/manual/en/book.memcached.php), установленное на сервере с MODX

> [!WARNING]
> Расширение называется `memcached`, а не `memcache`. Расширение `memcache` удалено в PHP 7, а MODX 3.x требует PHP 8.1 или новее, поэтому на поддерживаемой установке его нет.

## Настройка Memcache в MODX

Откройте **Системные настройки** и задайте для `cache_handler` значение `xPDO\Cache\xPDOMemCached`.

Значение — полное имя класса с пространством имён. Точечная форма `cache.xPDOMemCache` из MODX 2.x больше не разрешается: класс не загружается, в журнал пишется `Could not load class: cache.xPDOMemCache`, и сайт продолжает писать в файлы.

![Системная настройка cache_handler со значением обработчика Memcached](img/cache-memcached-handler-setting.png)

Чтобы указать MODX сервер memcached, создайте системную настройку `default_memcached_server` со значением вида `localhost:11211`. Несколько серверов перечисляются через запятую: `server1.tld:11211,server2.tld:11211`.

Имя настройки соответствует разделу, который она обслуживает, поэтому каждый раздел читает собственную настройку: `resource_memcached_server`, `scripts_memcached_server`. Общая настройка `memcached_server` работает как значение по умолчанию.

| Настройка | По умолчанию | Назначение |
| --- | --- | --- |
| `cache_handler` | `xPDO\Cache\xPDOFileCache` | Класс обработчика кэша |
| `default_memcached_server` | `localhost:11211` | Адрес сервера memcached |
| `default_memcached_compression` | `true` | Сжимать ли сохраняемые значения |
| `cache_prefix` | — | Префикс перед каждым ключом кэша |

## Почему настройка может не подействовать

MODX создаёт менеджер кэша раньше, чем читает системные настройки из базы данных: обработчик ему нужен, чтобы их прочитать. Поэтому `cache_handler`, заданный в системных настройках, вступает в силу слишком поздно. При следующем запросе MODX снова соберёт файловый обработчик и запишет через него кэш настроек на диск.

Чтобы настройка подействовала сразу, задайте обработчик в `core/config/config.inc.php`:

```php
$config_options = [
    'cache_handler' => 'xPDO\\Cache\\xPDOMemCached',
    'default_memcached_server' => 'localhost:11211',
];
```

После этого очистите `core/cache/`, чтобы кэш настроек был собран заново через новый обработчик.

## Один сервер на несколько сайтов

Если вы используете один экземпляр memcached для нескольких сайтов MODX, задайте каждому сайту свой `cache_prefix`, например `site_a_`. Без этого сайты будут затирать записи друг друга.

## Смотрите также

- [Кэширование](extending-modx/caching "Caching") — разделы кэша ядра и настройки, которые выбирают их обработчик
