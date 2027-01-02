---
title: "Создание скрипта сборки"
description: "Создание скрипта сборки"
translation: "extending-modx/transport-packages/build-script"
---

Скрипт сборки — PHP-файл, который упаковывает компонент в `.transport.zip` — архив, устанавливаемый через Менеджер пакетов.

Руководство собирает пакет для примера компонента Quip: меню, чанки, сниппет, лексиконы, параметры установки, лицензию, readme и системные настройки.

## Структура каталогов

Руководство использует такую структуру. Ваша может отличаться; важно разделить _assets/components/quip/_ и _core/components/quip/_ — так упаковка проще:

![](quip-dir1.png)

## Создание нового скрипта

Создайте `build.transport.php` в каталоге `_build` и начните с phpdoc-комментариев и таймера:

``` php
<?php
/**
 * Quip скрипт сборки
 *
 * @package quip
 * @subpackage build
 */
$mtime = microtime();
$mtime = explode(" ", $mtime);
$mtime = $mtime[1] + $mtime[0];
$tstart = $mtime;
set_time_limit(0); /* гарантирует, что наш скрипт не завершится  */
```

Пути соберите в массив `$sources`, чтобы следующие шаги к ним обращались. Пути `source_core` и `source_assets` заканчиваются без завершающей косой черты — это обязательно:

``` php
$root = dirname(dirname(__FILE__)).'/';
$sources= array (
    'root' => $root,
    'build' => $root .'_build/',
    'resolvers' => $root . '_build/resolvers/',
    'data' => $root . '_build/data/',
    'source_core' => $root.'core/components/quip',
    'lexicon' => $root . 'core/components/quip/lexicon/',
    'source_assets' => $root.'assets/components/quip',
    'docs' => $root.'core/components/quip/docs/',
);
unset($root); /* бережем память */
```

Подключите конфиг сборки, который создадите рядом со скриптом:

``` php
require_once dirname(__FILE__) . '/build.config.php';
```

Конфиг указывает скрипту на установку MODX: откуда загрузить класс `modX` и куда записать готовый пакет:

``` php
<?php
/**
 * Определите константы пути MODX, необходимые для установки ядра 
 *
 * @package quip
 * @subpackage build
 */
define('MODX_CORE_PATH', '/absolute/path/to/modx/core/');
define('MODX_CONFIG_KEY','config');
```

Задайте `MODX_CORE_PATH` абсолютным путём к ядру MODX. `MODX_CONFIG_KEY` меняйте только при установке с несколькими доменами.

Создайте экземпляр modX, инициализируйте контекст `mgr` и задайте вывод журнала в HTML; из командной строки вывод переключается на `ECHO`:

``` php
require_once MODX_CORE_PATH . 'model/modx/modx.class.php';

$modx= new modX();
$modx->initialize('mgr');
$modx->setLogLevel(modX::LOG_LEVEL_INFO);
$modx->setLogTarget(XPDO_CLI_MODE ? 'ECHO' : 'HTML');
```

В MODX 3 классы сборки загружает Composer-автозагрузчик, настроенный в `modx.class.php`, поэтому шага `$modx->loadClass()` нет. Создайте билдер по его имени в пространстве имён (или добавьте `use MODX\Revolution\Transport\modPackageBuilder;` в начало, чтобы пользоваться коротким именем):

``` php
$builder = new \MODX\Revolution\Transport\modPackageBuilder($modx);
$builder->createPackage('quip','0.1','alpha7');
$builder->registerNamespace('quip',false,true,'{core_path}components/quip/');
```

`createPackage($name, $version, $release)` задаёт сигнатуру — здесь `quip-0.1-alpha7`.

Другие методы билдера:

- `setWorkspace($workspace_id)` - переключает рабочее пространство, в которое собирается пакет; готовый файл оказывается в `packages/` этого workspace. Возвращает `modWorkspace` или `false` при неверном id.
- `setAutoSelects(array $classes)` - задаёт, какие классы `pack()` автоматически собирает в контейнеры по значению namespace (внутренне используется, когда `registerNamespace()` вызван с `$autoincludes`).
- `getSignature()` - возвращает сигнатуру пакета, который сейчас собирается.
- `buildSchema($model, $schema)` - запускает генератор модели xPDO для XML-схемы, записывая классы в каталог `$model`.
- У `registerNamespace()` есть пятый необязательный параметр `$assetsPath` после `$path` - он задаёт assets_path пространства имен для компонентов, держащих файлы вне `core/`.

Зарегистрируйте [Пространство имен](extending-modx/namespaces) для пакета: оно нужно не всем пакетам, но нужно каждому стороннему компоненту. Пространство имён связывает объекты пакета, поэтому при удалении сносится ровно то, что добавила установка. Оно также группирует [Записи лексиконов](extending-modx/internationalization#zapisi-leksikonov): билдер назначает их пространству имён, и вы управляете только ими.

## Упаковка объектов

Объекты упаковываются в контейнеры: контейнер несёт данные или файлы в архиве. В пакете несколько контейнеров; объектный контейнер строится на одном родительском объекте. `$builder->createVehicle()` возвращает `modTransportVehicle`. Вы передаёте его в `resolve()` и `putVehicle()`; у него также есть `validate()`, `compile()` и `fetch()`.

Первый пример упаковывает простой объект с атрибутами:

``` php
$snippet = $modx->newObject('modSnippet');
$snippet->set('id',1);
$snippet->set('name','Test');
$vehicle = $builder->createVehicle($snippet,array(
    xPDOTransport::UNIQUE_KEY => 'name',
    xPDOTransport::UPDATE_OBJECT => true,
    xPDOTransport::PRESERVE_KEYS => false,
));
```

Сниппет получает произвольный ID, который не сохраняется. С `UNIQUE_KEY` xPDO находит строку по этому ключу и игнорирует ID. Без `UNIQUE_KEY` ID идентифицирует объект и обязателен. Атрибуты контейнера:

- **xPDOTransport::UNIQUE\_KEY** _(string/array)_ — столбец, по которому MODX находит объект при установке, обновлении и удалении: обычно `name`, иногда набор полей.
- **xPDOTransport::UPDATE\_OBJECT** _(boolean)_ — обновлять строку с совпадением по `UNIQUE_KEY` при установке или обновлении; при `false` строка не трогается. Флаг влияет и на удаление: xPDO удаляет объект, только когда `UPDATE_OBJECT` равен `true` и `UNINSTALL_OBJECT` не равен `false`. Ставьте `false`, если обновление не должно затирать правки пользователя — тогда объект остаётся и после удаления.
- **xPDOTransport::UNINSTALL\_OBJECT** _(boolean)_ — при `false` объект остаётся в базе после удаления пакета; если флаг не задан, считается `true`. Для удаления всё равно нужен `UPDATE_OBJECT => true`.
- **xPDOTransport::PRESERVE\_KEYS** _(boolean)_ — действует только при вставке: `true` записывает первичный ключ из пакета, `false` поручает его базе. `true` — для натуральных ключей (например, `key` у Context), `false` — для автоинкрементных ID. Существующая строка сохраняет свой ключ независимо от этого флага и от `UPDATE_OBJECT`.
- **xPDOTransport::ABORT\_INSTALL\_ON\_VEHICLE\_FAIL** _(boolean)_ — при `true` отказ этого контейнера прерывает установку остального пакета.
- **xPDOTransport::PREEXISTING\_MODE** _(integer)_ — как обрабатывать объекты (и цели файловых резолверов), уже существующие на сайте; значения ниже.

**Режимы preexisting** (значения для `PREEXISTING_MODE`):

- **xPDOTransport::PRESERVE\_PREEXISTING** _(0, по умолчанию)_ — при установке или обновлении сохраняет снимок существующих данных объекта (и файлов файловых резолверов) для восстановления. При удалении объекты, бывшие до установки пакета, не удаляются — они остаются в этом снимке.
- **xPDOTransport::REMOVE\_PREEXISTING** _(1)_ — снимка нет. При удалении объект удаляется, даже если был на сайте до пакета (всё равно нужны `UPDATE_OBJECT` и `UNINSTALL_OBJECT`).
- **xPDOTransport::RESTORE\_PREEXISTING** _(2)_ — при удалении восстанавливает объекты и файлы из снимка, сделанного при установке. Для восстановления объекта тоже нужен `UPDATE_OBJECT => true`.

`PREEXISTING_MODE` задаётся на контейнере или передаётся при install/uninstall. Менеджер пакетов передаёт его при удалении; core setup устанавливает ядро с `REMOVE_PREEXISTING`.

Аналогично упакуем `modMenu`:

``` php
$menu= $modx->newObject('modMenu');
$menu->fromArray(array(
    'text' => 'quip',
    'namespace' => 'quip',
    'action' => 'index',
    'parent' => 'components',
    'description' => 'quip_desc',
    'icon' => 'images/icons/plugin.gif',
    'menuindex' => '0',
    'params' => '',
    'handler' => '',
),'',true,true);
$vehicle= $builder->createVehicle($menu,array (
    xPDOTransport::PRESERVE_KEYS => true,
    xPDOTransport::UPDATE_OBJECT => true,
    xPDOTransport::UNIQUE_KEY => 'text',
));
```

## Связанные объекты

Для связанных объектов нужны два атрибута:

- **xPDOTransport::RELATED\_OBJECTS** _(boolean)_ — `true` включает поиск связанных объектов; без него следующий атрибут не работает.
- **xPDOTransport::RELATED\_OBJECT\_ATTRIBUTES** _(array)_ — какие связи взять: ассоциативный массив, ключ — псевдоним связи, значения — атрибуты в том же формате, что у родителя. Псевдонимы — из схемы _core/model/schema/modx.mysql.schema.xml_.

Привяжите связанные объекты к родителю через `addOne()` или `addMany()` до вызова `$builder->createVehicle()`; вложенность может быть любой.

Упакуем меню для бэкэнда:

``` php
/* загружаем action/menu */
$menu = include $sources['data'].'transport.menu.php';

$vehicle= $builder->createVehicle($menu,array (
    xPDOTransport::PRESERVE_KEYS => true,
    xPDOTransport::UPDATE_OBJECT => true,
    xPDOTransport::UNIQUE_KEY => 'text',
));
$builder->putVehicle($vehicle);
unset($vehicle,$menu); /* бережем память */
```

Данные действия хранятся в отдельном файле — это необязательно, но так скрипт короче, а меню проще править.

Так же обрабатываются системные настройки:

``` php
/* загружаем системные переменные */
$settings = include $sources['data'].'transport.settings.php';

$attributes= array(
    xPDOTransport::UNIQUE_KEY => 'key',
    xPDOTransport::PRESERVE_KEYS => true,
    xPDOTransport::UPDATE_OBJECT => false,
);
foreach ($settings as $setting) {
    $vehicle = $builder->createVehicle($setting,$attributes);
    $builder->putVehicle($vehicle);
}
unset($settings,$setting,$attributes);
```

Далее — категория `Quip` со сниппетом и чанками, шаг за шагом:

``` php
/* создаем категорию */
$category= $modx->newObject('modCategory');
$category->set('id',1);
$category->set('category','Quip');
```

Теперь сниппет:

``` php
/* создаем сниппет */
$snippet= $modx->newObject('modSnippet');
$snippet->set('id',0);
$snippet->set('name', 'Quip');
$snippet->set('description', 'Простой компонент для комментариев');
$snippet->set('snippet',file_get_contents($sources['source_core'].'/snippet.quip.php'));
```

`file_get_contents()` читает код сниппета из вашей рабочей копии, поэтому следующие сборки подхватывают правки файла автоматически.

Добавляем свойства:

``` php
$properties = include $sources['data'].'properties.inc.php';
$snippet->setProperties($properties);
$category->addMany($snippet);
```

`addMany()`, а не `addOne()`: выбор зависит от мощности связи, а не от числа объектов. У категории связь «один ко многим» со сниппетами, поэтому подходит `addMany()` — он принимает и один объект, и массив. См. [отношения](extending-modx/xpdo/custom-models/defining-a-schema/relationships "Определение отношений"), [addOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addone "addOne") и [addMany](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany "addMany").

Определения свойств:

``` php
<?php
/**
 * Свойства сниппета по умолчанию 
 *
 * @package quip
 * @subpackage build
 */
$properties = array(
    array(
        'name' => 'closed',
        'desc' => 'Если установлено значение true, ветка не будет принимать новые комментарии. ',
        'type' => 'combo-boolean',
        'options' => '',
        'value' => false,
    ),
    array(
        'name' => 'dateFormat',
        'desc' => 'Формат дат, отображаемых для комментария.',
        'type' => 'textfield',
        'options' => '',
        'value' => '%b %d, %Y at %I:%M %p',
    ),
    /* ...другое удалено для краткости ... */
);
return $properties;
```

Теперь чанки:

``` php
/* добавим чанки */
$chunks = include $sources['data'].'transport.chunks.php';
if (is_array($chunks)) {
    $category->addMany($chunks);
} else { $modx->log(modX::LOG_LEVEL_FATAL,'Ошибка добавления чанков'); }
```

Массив чанков добавляется через `addMany()`; проверка ловит опечатку в файле данных. Упакуем категорию со связанными сниппетами и чанками:

``` php
/* создаем контейнер категории */
$attr = array(
    xPDOTransport::UNIQUE_KEY => 'category',
    xPDOTransport::PRESERVE_KEYS => false,
    xPDOTransport::UPDATE_OBJECT => true,
    xPDOTransport::RELATED_OBJECTS => true,
    xPDOTransport::RELATED_OBJECT_ATTRIBUTES => array (
        'Snippets' => array(
            xPDOTransport::PRESERVE_KEYS => false,
            xPDOTransport::UPDATE_OBJECT => true,
            xPDOTransport::UNIQUE_KEY => 'name',
        ),
        'Chunks' => array (
            xPDOTransport::PRESERVE_KEYS => false,
            xPDOTransport::UPDATE_OBJECT => true,
            xPDOTransport::UNIQUE_KEY => 'name',
        ),
    )
);
$vehicle = $builder->createVehicle($category,$attr);
```

`install()` и `uninstall()` также принимают `PACKAGE_ACTION` (при установке равен `ACTION_INSTALL`, при удалении — `ACTION_UNINSTALL`) и `ABORT_INSTALL_ON_VEHICLE_FAIL`. С этим флагом на контейнере отказ контейнера заставляет `install()` немедленно вернуть `false` и пропустить остальные контейнеры. Без флага отказавшийся контейнер фиксируется, но остальные обрабатываются, и `install()` возвращает `true`, если установлен хотя бы один контейнер.

## Файловые и собственные контейнеры

Объект транспорта может упаковывать и файлы. Передайте `xPDOTransport::put()` массив с `source` и `target`; `target` вычисляется при установке, поэтому используйте стандартные константы путей MODX:

``` php
$transport->put(array(
    'source' => $sources['source_core'],
    'target' => "return MODX_CORE_PATH . 'components/quip/';",
), array(
    'vehicle_class' => \xPDO\Transport\xPDOFileVehicle::class,
));
```

`put()` и `get()` читают `vehicle_class`, `vehicle_package` и `vehicle_package_path` из атрибутов/опций. `vehicle_class` задаёт контейнер, а `vehicle_package` и `vehicle_package_path` сообщают xPDO, откуда загрузить его, если он не в автозагрузчике. Чтобы подключить собственный контейнер, укажите в `vehicle_class` свой класс и при необходимости ключи пакета. Без `vehicle_class` xPDO использует контейнер для объектов по умолчанию, который не упакует файл.

## Валидаторы и Резольверы

Валидаторы выполняются до установки контейнера, к которому прикреплены; возврат `false` останавливает установку. Резольверы выполняются после: файловый копирует файлы в целевую директорию, PHP-резолвер запускает скрипт.

Эти атрибуты контейнера управляют поведением резолверов и файловых контейнеров; передавайте их в том же массиве, что и `UPDATE_OBJECT`, или как опции установки:

- **xPDOTransport::RESOLVE\_FILES** _(boolean)_ - если `false`, файловые резолверы контейнера пропускаются. Не задавайте или ставьте `true`, чтобы запускать их.
- **xPDOTransport::RESOLVE\_FILES\_REMOVE** _(boolean)_ - при uninstall файловые резолверы удаляют целевые файлы или каталоги, если только здесь не стоит `false`. По умолчанию файлы удаляются.
- **xPDOTransport::RESOLVE\_PHP** _(boolean)_ - если `false`, PHP-резолверы контейнера пропускаются. Не задавайте или ставьте `true`, чтобы запускать их.
- **xPDOTransport::INSTALL\_FILES** _(boolean)_ - только для `xPDOFileVehicle`. Если `false`, контейнер не копирует свои файлы при установке.
- **xPDOTransport::UNINSTALL\_FILES** _(boolean)_ - только для `xPDOFileVehicle`. Если `false`, контейнер оставляет файлы при uninstall. По умолчанию файлы удаляются.

Файловые резолверы также учитывают `PREEXISTING_MODE`. При `PRESERVE_PREEXISTING` файлы по целевому пути архивируются перед перезаписью. При `RESTORE_PREEXISTING` архив распаковывается при удалении.

Прикрепите два файловых резолвера и один PHP-резолвер:

``` php
$vehicle->resolve('file',array(
    'source' => $sources['source_core'],
    'target' => "return MODX_CORE_PATH . 'components/';",
));
$vehicle->resolve('file',array(
    'source' => $sources['source_assets'],
    'target' => "return MODX_ASSETS_PATH . 'components/';",
));
$vehicle->resolve('php',array(
    'source' => $sources['resolvers'] . 'setupoptions.resolver.php',
));
$builder->putVehicle($vehicle);
```

У файлового резолвера два варианта:

- **source** — каталог (или скрипт для PHP-резолвера), откуда копируются файлы. Для файлового резолвера это существующий каталог; примеры записывают путь без завершающей косой черты. Для PHP-резолвера — доступный файл.
- **target** — только для файловых резолверов: куда MODX устанавливает файлы. Это выражение, вычисляемое через `eval()`, поэтому используйте его как в примере. Стандартные константы MODX дают базовые пути.

Каждая копия попадает в `target/` плюс имя исходного каталога. Файлы из `$sources['source_core']` идут в _core/components/quip/_, из `$sources['source_assets']` — в _assets/components/quip/_.

Файлы, которые не должны быть доступны извне, держите в _core_ — PHP, tpl, документацию. _core_ может лежать вне веб-корня; в _assets_ тогда только то, что нужно браузеру.

PHP-резолвер `setupoptions.resolver.php` описан ниже в разделе про параметры установки.

## Лексиконы

Лексиконы лежат в _core/components/quip/lexicon_:

![](quip-dir2.png)

Подкаталог `en` — код языка IANA; `default.inc.php` — тема `default`. Дополнительные темы — `topicname.inc.php`.

MODX находит лексиконы по пути `{namespace_path}lexicon/`, который вы задали при регистрации пространства имён, и разбирает их сам — код лексиконов в пакет не попадает. Сначала лексиконы кэшируются из файлов, затем поверх накладываются переопределения из базы. Пользователи правят их в Управлении лексиконами, не ломая путь обновления компонента.

## Атрибуты пакета: license, readme and опции установки

Атрибуты пакета доступны каждому резолверу и валидатору; передайте любой массив в `modPackageBuilder::setPackageAttributes()`. Четыре ключа обрабатываются особо:

- **license** (string) — лицензионное соглашение. Если оно не пусто, установка предлагает пользователю принять его перед продолжением.
- **readme** (string) — файл, который показывают перед установкой, чтобы требования были видны сразу.
- **changelog** (string) — необязательные заметки о релизе в атрибутах пакета.
- **setup-options** (string) — HTML-форма без тегов `form`, чьи значения передаются резолверам и валидаторам. Она собирает ввод пользователя до установки и обрабатывает его во время установки.

**Markdown в атрибутах пакета (MODX 3+):** при показе `license`, `readme` или `changelog` установщик отрисовывает строки как Markdown (Parsedown, safe mode) — [#13853](https://github.com/modxcms/revolution/pull/13853). Обычный текст подходит, но заголовки, списки и ссылки Markdown работают без отдельного HTML-файла для этих трёх ключей.

Задайте их в скрипте сборки:

``` php
/* теперь запакуем файл лицензии, файл readme и параметры настройки  */
$builder->setPackageAttributes(array(
    'license' => file_get_contents($sources['docs'] . 'license.txt'),
    'readme' => file_get_contents($sources['docs'] . 'readme.txt'),
    'setup-options' => array(
        'source' => $sources['build'] . 'setup.options.php'
    ),
));
```

`file_get_contents()` встраивает лицензию и readme, а исходные файлы остаются в _core/components/quip/docs_ после установки — пользователь сможет их посмотреть.

`setup-options` получает путь к файлу через параметр `source`, как PHP-резолвер. Строка из `file_get_contents()` заморозила бы форму; файл сохраняет её актуальной при обновлениях.

Файл `setup.options.php`:

``` php
<?php
/**
 * Создадим форму параметров настройки.
 *
 * @package quip
 * @subpackage build
 */
/* установим некоторые значения по умолчанию */
$values = array(
    'emailsTo' => 'my@emailhere.com',
    'emailsFrom' => 'my@emailhere.com',
    'emailsReplyTo' => 'my@emailhere.com',
);
switch ($options[xPDOTransport::PACKAGE_ACTION]) {
    case xPDOTransport::ACTION_INSTALL:
    case xPDOTransport::ACTION_UPGRADE:
        $setting = $modx->getObject('modSystemSetting',array('key' => 'quip.emailsTo'));
        if ($setting != null) { $values['emailsTo'] = $setting->get('value'); }
        unset($setting);

        $setting = $modx->getObject('modSystemSetting',array('key' => 'quip.emailsFrom'));
        if ($setting != null) { $values['emailsFrom'] = $setting->get('value'); }
        unset($setting);

        $setting = $modx->getObject('modSystemSetting',array('key' => 'quip.emailsReplyTo'));
        if ($setting != null) { $values['emailsReplyTo'] = $setting->get('value'); }
        unset($setting);
    break;
    case xPDOTransport::ACTION_UNINSTALL: break;
}

$output = '<label for="quip-emailsTo">Письмо к:</label>
<input type="text" name="emailsTo" id="quip-emailsTo" width="300" value="'.$values['emailsTo'].'" />
<br /><br />

<label for="quip-emailsFrom">Письмо от:</label>
<input type="text" name="emailsFrom" id="quip-emailsFrom" width="300" value="'.$values['emailsFrom'].'" />
<br /><br />

<label for="quip-emailsReplyTo">Письмо Reply-To:</label>
<input type="text" name="emailsReplyTo" id="quip-emailsReplyTo" width="300" value="'.$values['emailsReplyTo'].'" />';

return $output;
```

Константы доступны всем формам параметров настройки и резолверам:

- **xPDOTransport::PACKAGE\_ACTION** — действие над пакетом, одно из трёх значений:
    -   **xPDOTransport::ACTION\_INSTALL** — пакет устанавливается.
    -   **xPDOTransport::ACTION\_UPGRADE** — пакет обновляется.
    -   **xPDOTransport::ACTION\_UNINSTALL** — пакет удаляется. Параметры настройки игнорируют его: при удалении ничего не настраивается.

Форма перед установкой:

![](setupopt.png)

Она задаёт или обновляет системные настройки `emailsTo`, `emailsFrom` и `emailsReplyTo` до установки. Скрипт сначала читает текущие значения, поэтому обновление сохраняет правки пользователя.

Резолвер применяет отправленные значения:

``` php
<?php
/**
 * Разрешаем настройки путем настройки параметров электронной почты. 
 *
 * @package quip
 * @subpackage build
 */
$success= false;
switch ($options[xPDOTransport::PACKAGE_ACTION]) {
    case xPDOTransport::ACTION_INSTALL:
    case xPDOTransport::ACTION_UPGRADE:
        /* emailsTo */
        $setting = $object->xpdo->getObject('modSystemSetting',array('key' => 'quip.emailsTo'));
        if ($setting != null) {
            $setting->set('value',$options['emailsTo']);
            $setting->save();
        } else {
            $object->xpdo->log(xPDO::LOG_LEVEL_ERROR,'[Quip] emailsTo параметр не может быть найден, поэтому параметр не может быть изменен.');
        }

        /* emailsFrom */
        $setting = $object->xpdo->getObject('modSystemSetting',array('key' => 'quip.emailsFrom'));
        if ($setting != null) {
            $setting->set('value',$options['emailsFrom']);
            $setting->save();
        } else {
            $object->xpdo->log(xPDO::LOG_LEVEL_ERROR,'[Quip] Параметр emailsFrom не может быть найден, поэтому параметр не может быть изменен. ');
        }

        /* emailsReplyTo */
        $setting = $object->xpdo->getObject('modSystemSetting',array('key' => 'quip.emailsReplyTo'));
        if ($setting != null) {
            $setting->set('value',$options['emailsReplyTo']);
            $setting->save();
        } else {
            $object->xpdo->log(xPDO::LOG_LEVEL_ERROR,'[Quip] Параметр emailsReplyTo не может быть найден, поэтому параметр не может быть изменен.');
        }

        $success= true;
        break;
    case xPDOTransport::ACTION_UNINSTALL:
        $success= true;
        break;
}
return $success;
```

`$modx` внутри резолвера недоступен: он работает в контексте транспортного объекта. Используйте `$object->xpdo`, где `$object` — объект, к которому прикреплён резолвер, здесь modCategory.

Упакуем пакет в zip:

``` php
$builder->pack();
```

`pack()` по умолчанию сжимает пакет через ZipArchive; если расширения нет, используется PclZip. Опция `xPDOTransport::ARCHIVE_WITH` (читается при упаковке) задаёт выбор явно:

- **xPDOTransport::ARCHIVE\_WITH\_DEFAULT** _(0)_ — значение по умолчанию: использовать ZipArchive, если расширение доступно, иначе PclZip.
- **xPDOTransport::ARCHIVE\_WITH\_PCLZIP** _(1)_ — использовать PclZip, даже если ZipArchive доступен.
- **xPDOTransport::ARCHIVE\_WITH\_ZIPARCHIVE** _(2)_ — использовать ZipArchive, если расширение установлено.

Затем обёртка с замером времени:

``` php
$mtime= microtime();
$mtime= explode(" ", $mtime);
$mtime= $mtime[1] + $mtime[0];
$tend= $mtime;
$totalTime= ($tend - $tstart);
$totalTime= sprintf("%2.4f s", $totalTime);

$modx->log(modX::LOG_LEVEL_INFO,"\nСоздание пакета.\nВремя выполнения: {$totalTime}\n");

session_write_close();
exit();
```

Запустите скрипт — готовый `.transport.zip` появится в _core/packages_.

## Смотрите еще

- [Менеджер пакетов](building-sites/extras "Менеджер пакетов")
- [Транспортные пакеты](extending-modx/transport-packages "Транспортные пакеты")
- [Транспортные провайдеры](building-sites/extras/providers "Транспортные провайдеры")
