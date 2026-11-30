---
title: "Использование плагина шлюза"
translation: "building-sites/contexts/gateway-plugin"
description: "Несколько доменов с одной установки MODX: плагин, который переключает контекст по хосту, и подход со своим виртуальным хостом и каталогом каждому домену."
---

Одна установка может обслуживать несколько доменов через один виртуальный хост. Плагин на `OnHandleRequest` читает хост и переключает контекст. Два способа выбрать контекст для запроса сравнены в разделе [Выбор контекста во время запроса](building-sites/contexts#vybor-konteksta-vo-vremya-zaprosa). Когда у каждого домена свой хост и каталог шлюза, см. [Использование виртуальных хостов](building-sites/contexts/virtual-host).

## Переключение контекста по хосту


Событие `OnHandleRequest` вызывается в начале каждого запроса, и в публичной части сайта, и в менеджере.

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

Этот `return` оставляет менеджер в контексте `mgr`.

`switchContext()` возвращает `false`, когда контекст не загрузился или уже текущий; см. [Выбор контекста во время запроса](building-sites/contexts#vybor-konteksta-vo-vremya-zaprosa). Проверьте результат, прежде чем опираться на новый контекст:

``` php
if (!$modx->switchContext('domain2')) {
    $modx->log(modX::LOG_LEVEL_ERROR, 'The context "domain2" was not found.');
}
```

На запросе, который уже в `domain2`, эта проверка тоже не проходит: контекст не переключался.

Переключённый во время запроса контекст сохраняет обработчик сессии, язык, локаль и cookie контекста, с которого стартовал `index.php`, — см. [Выбор контекста во время запроса](building-sites/contexts#vybor-konteksta-vo-vremya-zaprosa).

## Смотрите также

1. [OnHandleRequest](extending-modx/plugins/system-events/onhandlerequest)
2. [GatewayManager](extras/gatewaymanager)
