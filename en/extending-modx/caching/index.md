---
title: "Caching"
_old_id: "53"
_old_uri: "2.x/developing-in-modx/advanced-development/caching"
---

MODX caches data through `modCacheManager`, which extends `xPDOCacheManager` and lets each partition use its own cache handler. By default, it writes files to `core/cache/`.

With a custom `MODX_CONFIG_KEY`, the cache manager writes to `core/cache/MODX_CONFIG_KEY/` instead.

## General caching terminology and behavior

MODX splits cached data into **partitions**. With the default handler, a partition is a folder in `core/cache/`. Each partition can use a different handler. **Cache handlers** extend `xPDOCache` and share one API for storing, reading and removing entries.

MODX ships with these cache handlers:

| Class | Requires |
| --- | --- |
| `xPDO\Cache\xPDOFileCache` | Nothing. The default handler; writes to the file system |
| `xPDO\Cache\xPDOMemCached` | The PHP `memcached` extension |
| `xPDO\Cache\xPDORedisCache` | The PHP `redis` extension |
| `xPDO\Cache\xPDOWinCache` | The PHP `wincache` extension |

The source tree still contains `xPDO\Cache\xPDOAPCCache`, but it cannot initialize: it tests for `apc_exists()`, a function removed in PHP 7. Do not configure it.

> [!WARNING]
> A handler that fails to initialize is replaced with `xPDOFileCache`, and the site keeps working, so a misconfiguration is easy to miss. A class name that cannot be loaded writes `Could not load class: ...` at ERROR level to the MODX log. Check the log after changing a handler. See [Using Memcache](extending-modx/caching/memcache).


## MODX core cache partitions

With the default cache configuration, every partition below is a directory in `core/cache/`.

| Partition | Contents |
| --- | --- |
| `auto_publish` | Unix timestamp of the next automatic publish or unpublish of a Resource. See `modCacheManager::autoPublish()` |
| `context_settings` | Per Context: the resource map (parent and child IDs), alias map, Plugins used in the Context, and access policies |
| `db` | Used when the `cache_db` system setting is enabled; raw result sets for xPDO queries. See [Database caching](#database-caching) |
| `default` | The partition targeted by every `set()` call that passes no `xPDO::OPT_CACHE_KEY` — which is why your own cached data disappears when the site cache is cleared |
| `lexicon_topics` | The lexicon topic tree, used by the manager |
| `media_sources` | The MediaSource definitions |
| `menu` | Per manager language, a multidimensional array of the manager's top menu |
| `namespaces` | The Namespace index, including the packages installed through Extras |
| `packages` | Written by the package install and removal processors |
| `resource` | Per Context and Resource ID, the partial-page cache for Resources: metadata, the cached representation (`_content`) with uncached tags left intact, access policies, and the Elements used to process the Resource |
| `scripts` | The prepared source of Snippets and Plugins, written as executable PHP |
| `system_settings` | The global MODX configuration and system settings. Loaded first on every request; because alternative handlers for partitions are stored in system settings, this partition cannot be loaded through another handler that way |

Four more directories sit in `core/cache/` without being cache partitions:

- `includes` — holds the prepared PHP of static Snippets and Plugins, written by `modScript::loadScript()` for direct inclusion.
- `logs` — holds `error.log`, written by the file log target and managed by the Error Log processors.
- `registry` — used by `modFileRegister`, the file-based register the manager uses to pass data to processors.
- `rss` — used by SimplePie to cache the feeds behind the RSS dashboard widget.

Two system settings configure each partition: `cache_PARTITION_key` sets its folder name, and `cache_PARTITION_handler` sets its handler class. To change one partition's handler, create a system setting such as `cache_resource_handler` or `cache_scripts_handler` with the handler's class name. A Context setting with the same name overrides the system setting, so you can move a partition to another store for one Context only.

> [!WARNING]
> `cache_resource_clear_partial` switches `refresh()` to clearing only the contexts you name, instead of the whole `resource` partition. It takes effect only when `cache_handler` is set to exactly `xPDOFileCache`. MODX compares the setting as a literal string, while its own default value is the namespaced `xPDO\Cache\xPDOFileCache`. In practice you must set both settings by hand, or the flag is ignored.

### Database caching

The `cache_db` system setting makes xPDO cache database result sets, including those returned by `getObject()` and `getCollection()`. Leave it off unless database access costs more than reading a file from disk, for example with a remote database server.

The results go to the `db` partition, which takes part in `refresh()` like any other partition and can point at a different handler:

| Setting | Default | Purpose |
| --- | --- | --- |
| `cache_db` | `false` | Whether database results are cached at all |
| `cache_db_key` | `db` | Partition the results are written to |
| `cache_db_handler` | inherits `cache_handler` | Handler class for the `db` partition |
| `cache_db_expires` | `0` | Lifetime of a stored result set, in seconds. `0` means until cleared |
| `cache_db_format` | `0` | Storage format. `0` executable PHP, `1` JSON, `2` serialized |

Do not confuse this with `xPDOCriteria::$cacheFlag`, a separate mechanism on that class with no relation to `cache_db`. See [xPDO Caching](extending-modx/xpdo/caching) for details.

## Refreshing the MODX core cache

Call `modCacheManager->refresh()` to refresh core cache partitions. With no parameters, it refreshes a fixed default set of partitions; `packages` is not in that set because package install and removal processors manage it.

``` php
$modx->cacheManager->refresh();
```

You can also pass a `$providers` array of `key => $partitionOptions` entries. The `context_settings` and `resource` partitions use a `contexts` list; other partitions have no partition-specific options.

``` php
// refresh the web and web2 context_settings only
$modx->cacheManager->refresh([
    'context_settings' => ['contexts' => ['web', 'web2']]
]);
```

The second parameter, `$results`, is passed by reference and holds the result of each partition. Most partitions report a boolean; `context_settings` reports one entry per Context. The method returns `false` if any partition reports exactly `false`. A partition returning `null` or `0` does not count as a failure.

Every `refresh()` call fires the `OnCacheUpdate` event. The manager's **Clear Cache** action fires two more events around it: `OnBeforeCacheUpdate` before the refresh starts, and `OnSiteRefresh` after `refresh()` and path cleanup. `OnBeforeCacheUpdate` receives no properties.

| Event | Property | Contents |
| --- | --- | --- |
| `OnCacheUpdate` | `results` | Per-partition results: a boolean, or a Context → result map for `context_settings` |
| `OnCacheUpdate` | `paths` | The `$providers` map of refreshed partitions and their options |
| `OnCacheUpdate` | `options` | The list of per-partition option arrays, equal to `array_values($providers)` |
| `OnSiteRefresh` | `results` | The refresh results plus a `paths` entry from extra path cleanup |
| `OnSiteRefresh` | `partitions` | The partition → options map passed to `refresh()` |


## Programmatic (Custom) Caching

`modCacheManager` caches data of any type. With the `cache_PARTITION_handler` settings, a partition of your own can use memcached, Redis or WinCache without changing a single call site.

It provides these methods:

| Method | Behavior |
| --- | --- |
| `add($key, &$var, $lifetime = 0, $options = array())` | Adds a value only if the key does not exist yet or has expired. |
| `replace($key, &$var, $lifetime = 0, $options = array())` | Replaces an existing cached value with a different one. |
| `set($key, &$var, $lifetime = 0, $options = array())` | Sets a value whether or not the key exists: overwrites an existing entry or adds a new one. |
| `delete($key, $options = array())` | Deletes a cached value. |
| `get($key, $options = array())` | Returns a cached value. |
| `clean($options = array())` | Flushes (empties) an entire cache provider. Define `xPDO::OPT_CACHE_KEY` in `$options`. |
| `flushPermissions()` | Marks all User permission data stale, so it is rebuilt on the next request. |

> [!WARNING]
> `add()`, `replace()` and `set()` declare `$var` by reference. Pass a literal straight to them — `$modx->cacheManager->set('k', 5)` — and PHP raises a fatal error. Assign to a variable first.

The `$options` array selects the partition to write to, the handler to write through, and the default expiry time:

| Option | Purpose |
| --- | --- |
| `xPDO::OPT_CACHE_KEY` | The cache partition to write to |
| `xPDO::OPT_CACHE_HANDLER` | The cache handler to use. Leave it unset so the `cache_PARTITION_handler` system setting picks the handler |
| `xPDO::OPT_CACHE_EXPIRES` | The default expiry time |

For working examples of writing and reading values, see [Basic Usage](extending-modx/caching/example). To write into a partition of your own, pass `xPDO::OPT_CACHE_KEY` in `$options`.

## Replacing the cache manager

MODX resolves the cache manager from the `modCacheManager.class` system setting, falling back to the built-in `modCacheManager`. Point it at your own class to add partitions or change how `refresh()` behaves:

``` php
class MyCacheManager extends modCacheManager {
    public function refresh(array $providers = [], array &$results = []) {
        $cleared = parent::refresh($providers, $results);
        $this->modx->log(modX::LOG_LEVEL_INFO, 'Cache refresh finished.');

        return $cleared;
    }
}
```

## Note on Revolution 2.0

In MODX 2.0.x the cache system was quite different: the set of partitions differed, and system settings were stored in `core/cache/config.cache.php`.

`modCacheManager->clearCache()` still exists, but it has been deprecated since MODX 2.1 in favour of `refresh()`. Do not use it in new code.

## See Also

- [Basic Usage](extending-modx/caching/example) — writing and reading a value from a Snippet
- [Lifetimes](extending-modx/caching/lifetimes) — how long a cached value stays valid
- [Using Memcache](extending-modx/caching/memcache) — moving a partition to memcached
- [xPDO Caching](extending-modx/xpdo/caching) — caching inside xPDO itself
