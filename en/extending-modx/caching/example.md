---
title: "Basic Usage"
_old_id: "1381"
_old_uri: "2.x/advanced-features/caching/caching-tutorial-basic-snippets"
---

## Create the snippets

### Snippet one: write to the cache

Create a Snippet named `writeCache`:

``` php
$cacheManager = $modx->getCacheManager();
$x = date('H:i:s');
$cacheManager->set('my_cache_key',$x);
return $x;
```

`set()` takes its second argument by reference. A literal — `$cacheManager->set('my_cache_key', date('H:i:s'))` — is a fatal error in PHP, so the timestamp goes into `$x` first.

Put the Snippet on a cacheable Resource, e.g. "Page One":

``` php
[[writeCache]]
```

### Snippet two: read from the cache

Create a Snippet named `readCache`:

``` php
$cacheManager = $modx->getCacheManager();
return $cacheManager->get('my_cache_key');
```

Put this Snippet on a different Resource, one that is not cacheable, e.g. "Page Two":

``` php
[[!readCache]]
```

## Observing the snippets

1. Open "Page One". You will see a timestamp, for example `11:44:55`.
2. Open "Page Two" in another browser tab. It shows the _same_ timestamp and keeps showing it; waiting does not change it.


Now clear the site cache through **Content → Clear Cache** and open both Resources again.

The timestamp is written only on the first visit to "Page One" after the clear; the second visit is served from the Resource cache.

Clear the site cache again, then open "Page Two" without visiting "Page One" first.

`readCache` returns nothing: the cache is empty and `writeCache` has not run since the cache was cleared.

Now call `writeCache` uncached:

``` php
[[!writeCache]]
```

1. Open "Page One". The timestamp changes on every request.
2. Open "Page Two". It shows the timestamp from the last request to "Page One" — the cached value, unchanged by the uncached call.

## Writing to a custom partition

Pass `xPDO::OPT_CACHE_KEY` in `$options` to use a partition of your own:

``` php
$cacheManager = $modx->getCacheManager();
$str = 'My test cached data.';
$options = [xPDO::OPT_CACHE_KEY => 'mypartition'];
// Write with a lifetime of 2 hours.
$cacheManager->set('testdata', $str, 7200, $options);
// Read back. Returns null if the cache is not available or the entry expired.
$str = $cacheManager->get('testdata', $options);
```

`refresh()` clears only the core partitions, so data in `mypartition` survives a site cache clear. See [Programmatic (Custom) Caching](extending-modx/caching/#programmatic-custom-caching) for the full API and options.

## Summary

Both Snippets write to and read from the `default` partition, so their data is cleared together with the site cache through **Content → Clear Cache**. A Snippet that manages its output this way needs no partition of its own.

To keep cached data past a site cache clear, and to let it expire on its own, see [Lifetimes](extending-modx/caching/lifetimes).

## See Also

- [Caching](extending-modx/caching) — core partitions and handler settings
- [Lifetimes](extending-modx/caching/lifetimes) — how long a cached value stays valid
- [Using Memcache](extending-modx/caching/memcache) — moving a partition to memcached
