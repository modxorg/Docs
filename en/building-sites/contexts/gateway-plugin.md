---
title: "Using a Gateway Plugin"
description: "Serving several domains from one MODX installation: the Plugin that switches the context by host, and the approach with a virtual host and a directory for every domain."
---

One installation can serve several domains through one virtual host. A Plugin on `OnHandleRequest` reads the host and switches the context. The two ways to start a request in a context are compared in [Choosing a Context at Runtime](building-sites/contexts#choosing-a-context-at-runtime). When each domain has its own host and gateway directory, see [Using Virtual Hosts](building-sites/contexts/virtual-host).

## Switching the Context by Host


`OnHandleRequest` fires at the start of every request, on the front end and in the manager.

``` php
<?php
if ($modx->context->get('key') === 'mgr') {
    return;
}

$hosts = [
    'domain2.tld' => 'domain2',
    'domain3.tld' => 'domain3',
];

$host = $_SERVER['HTTP_HOST'] ?? '';
if (isset($hosts[$host])) {
    $modx->switchContext($hosts[$host]);
}
```

The `return` keeps the manager in the `mgr` context.

`switchContext()` returns `false` when the context was not loaded or is already current; see [Choosing a Context at Runtime](building-sites/contexts#choosing-a-context-at-runtime). Check the result before the rest of the request relies on the new context:

``` php
if (!$modx->switchContext('domain2')) {
    $modx->log(modX::LOG_LEVEL_ERROR, 'The context "domain2" was not found.');
}
```

On a request that is already in `domain2`, that check also fails, because the context was not switched.

A context switched at runtime keeps the session handler, language, locale and cookies from the context `index.php` started in — see [Choosing a Context at Runtime](building-sites/contexts#choosing-a-context-at-runtime).

## See Also

1. [OnHandleRequest](extending-modx/plugins/system-events/onhandlerequest)
2. [GatewayManager](extras/gatewaymanager)
