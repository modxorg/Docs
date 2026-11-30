---
title: "xPDO.log"
description: "Метод регистрирует сообщение с подробной информацией о том, где и когда произошло событие"
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.log"
---

## xPDO::log

## Синтаксис

```php
$xpdo->log($level, $msg, $target= '', $def= '', $file= '', $line= '');
```

-   `$level` (целое число) — уровень детализации сообщения; см. «Константы многословия» ниже.
-   `$msg` (строка) — сообщение для записи в журнал.
-   `$target` (mixed) — цель журнала: строка `FILE`, `HTML` или `ECHO`; массив показан в примерах. `xPDO::_log()` также понимает `ARRAY` и `ARRAY_EXTENDED`: они добавляют сообщение в `options.var` (`ARRAY_EXTENDED` добавляет `content` и `level`). В лексиконе системной настройки MODX перечислены только три классические цели.
-   `$def` (строка) — имя структуры (например, класса), помогающей определить источник сообщения.
-   `$file` (строка) — файл, в котором произошло событие; обычно константа `__FILE__`.
-   `$line` (строка) — номер строки для определения источника события; обычно константа `__LINE__`.

```php
void log (integer $level, string $msg, [string|array $target = ''], [string $def = ''], [string $file = ''], [string $line = ''])
```


## Уровни журнала

MODX определяет эквивалентные константы для уровней журнала.

Вывод сообщений определяет системная настройка `log_level`. Метод `setLogLevel()` переопределяет её во время выполнения.

## Примеры

### Просто

Простое сообщение попадает в файл журнала по умолчанию (`core/cache/logs/error.log`):

```php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, '[Mobile Detect] An error occurred.');
```

```php
[2013-09-15 14:21:25] (ERROR @ /index.php) [Mobile Detect] An error occurred.
```

### Укажите Сниппет

MODX запускается через `index.php`, поэтому имя сниппета помогает определить источник:

```php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'An error occurred.', '', 'MySnippet');
```

```php
[2013-09-15 14:22:48] (ERROR in MySnippet @ /index.php) An error occurred
```

### Указать файл и строку

Сниппеты и плагины MODX запускаются из кэшированных файлов, поэтому в журнале указан кэшированный файл, а не исходный.

```php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'This is my error message...', '', 'MySnippet', __FILE__, __LINE__);
```

```php
[2013-09-15 14:48:02] (ERROR in MySnippet @ /path/to/core/cache/includes/elements/modsnippet/28.include.cache.php : 7) This is my error message...
```

### Пользовательский файл журнала

У xPDO нет PSR-3-логгера по умолчанию (`$logger` равен `null`); он берётся только из контейнера сервисов. В MODX PSR-3-логгер регистрируется явно через `modX::setLogger()`. Когда логгер задан, сообщения уходят ему и `$target` игнорируется; примеры ниже описывают случай без PSR-3-логгера.

Чтобы записать ошибки в другой файл, передайте массив в `$target` с `'target' => 'FILE'`. Без этого сообщение появится на странице.

```php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'Error for my custom log file', array(
    'target' => 'FILE',
    'options' => array(
        'filename' => 'custom.log'
    )
));
```

По умолчанию файлы журнала лежат в `core/cache/logs/`, поэтому сообщение окажется в `custom.log`:

```php
[2013-09-15 15:01:07] (ERROR @ /index.php) Error for my custom log file
```

Путь можно задать через `filepath`.

```php
$log_target = array(
    'target'=>'FILE',
    'options' => array(
        'filename'=>'my_custom.log'
    )
);
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'My Error...',$log_target);
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'Some other error...',$log_target);
```

### Отладка

```php
$xpdo->log(xPDO::LOG_LEVEL_DEBUG,'This is a debugging statement.');
```

### Пользовательское использование в сниппетах

Чтобы повысить подробность журналирования для одного сниппета или плагина, вызовите `setLogLevel()` — он переопределит глобальную системную настройку **log_level**:

```php
// Вызови свой сниппет так: [[mySnippet? &log_level=`4`]]
// Переопределить глобальное значение log_level
$log_level = $modx->getOption('log_level', $scriptProperties, $modx->getOption('log_level'));
$modx->setLogLevel($log_level);
```

## Константы многословия

| xPDO константа          | MODX константа         | Значение |
| ----------------------- | ---------------------- | -------- |
| `xPDO::LOG_LEVEL_FATAL` | `MODX_LOG_LEVEL_FATAL` | 0        |
| `xPDO::LOG_LEVEL_ERROR` | `MODX_LOG_LEVEL_ERROR` | 1        |
| `xPDO::LOG_LEVEL_WARN`  | `MODX_LOG_LEVEL_WARN`  | 2        |
| `xPDO::LOG_LEVEL_INFO`  | `MODX_LOG_LEVEL_INFO`  | 3        |
| `xPDO::LOG_LEVEL_DEBUG` | `MODX_LOG_LEVEL_DEBUG` | 4        |

## Смотрите также

-   [Системная настройка log_level](building-sites/settings/log_level)
-   [Системная настройка log_target](building-sites/settings/log_target)
-   [xPDO](extending-modx/xpdo "xPDO")
