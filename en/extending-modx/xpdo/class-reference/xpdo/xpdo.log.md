---
title: "xPDO.log"
description: "Log a message with details about where and when an event occurs."
_old_id: "1250"
_old_uri: "2.x/class-reference/xpdo/xpdo.log"
---

## xPDO::log

## Syntax

``` php
$xpdo->log($level, $msg, $target= '', $def= '', $file= '', $line= '');
```

- `$level` (integer) The verbosity level of the logged message. See Verbosity Constants below
- `$msg` (string) The message to log.
- `$target` (mixed) The logging target. A string is `FILE`, `HTML`, or `ECHO`; an array is shown in the examples. `xPDO::_log()` also accepts `ARRAY` and `ARRAY_EXTENDED`, which append the message to `options.var` (`ARRAY_EXTENDED` appends `content` and `level`). The MODX system-setting lexicon lists only the three classic targets.
- `$def` (string) The name of a defining structure (such as a class) to help identify the log event source.
- `$file` (string) A filename in which the log event occurred. Usually you would use the \_\_FILE\_\_ constant.
- `$line` (string) A line number to help locate the source of the event. Usually you would use the \_\_LINE\_\_ constant

``` php
void log (integer $level, string $msg, [string|array $target = ''], [string $def = ''], [string $file = ''], [string $line = ''])
```


## Log Levels

MODX defines equivalent constants for log levels.

The `log_level` System Setting controls what gets printed. Use `setLogLevel()` to override it at runtime.

## Examples

### Simple

A simple message goes to the default log file (`core/cache/logs/error.log`):

``` php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, '[Mobile Detect] An error occurred.');
```

``` php
[2013-09-15 14:21:25] (ERROR @ /index.php) [Mobile Detect] An error occurred.
```

### Specify the Snippet

MODX runs through `index.php`, so add the Snippet name to identify the source:

``` php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'An error occurred.', '', 'MySnippet');
```

``` php
[2013-09-15 14:22:48] (ERROR in MySnippet @ /index.php) An error occurred
```

### Specify File and Line

Snippets and Plugins run from cached files, so `$file` points to the cached file, not the source.

``` php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'This is my error message...', '', 'MySnippet', __FILE__, __LINE__);
```

``` php
[2013-09-15 14:48:02] (ERROR in MySnippet @ /path/to/core/cache/includes/elements/modsnippet/28.include.cache.php : 7) This is my error message...
```

### Custom Log File

xPDO has no PSR-3 logger by default (`$logger` is `null`); it takes one only from its service container. In MODX, register a PSR-3 logger explicitly with `modX::setLogger()`. When one is set, messages go to it and `$target` is ignored; the examples below assume no PSR-3 logger.

To write errors to another log file, pass an array in `$target` with `'target' => 'FILE'`. Without it, the message is echoed to the page.

``` php
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'Error for my custom log file', array(
    'target' => 'FILE',
    'options' => array(
        'filename' => 'custom.log'
    )
));
```

Log files live in `core/cache/logs/` by default, so this message goes to `custom.log`:

``` php
[2013-09-15 15:01:07] (ERROR @ /index.php) Error for my custom log file
```

Set `filepath` to change the directory. A target array can also be defined once and reused:

``` php
$log_target = array(
    'target'=>'FILE',
    'options' => array(
        'filename'=>'my_custom.log'
    )
);
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'My Error...',$log_target);
$xpdo->log(xPDO::LOG_LEVEL_ERROR, 'Some other error...',$log_target);
```

### Debugging

``` php
$xpdo->log(xPDO::LOG_LEVEL_DEBUG,'This is a debugging statement.');
```

### Custom Use in Snippets

To raise verbosity for one Snippet or Plugin, call `setLogLevel()` to override the global **log\_level** System Setting:

``` php
// Call your snippet like this: [[mySnippet? &log_level=`4`]]
$log_level = $modx->getOption('log_level', $scriptProperties, $modx->getOption('log_level'));
$modx->setLogLevel($log_level);
```

## Verbosity Constants

| xPDO Constant           | MODX Constant           | Value |
| ----------------------- | ----------------------- | ----- |
| xPDO::LOG\_LEVEL\_FATAL | MODX\_LOG\_LEVEL\_FATAL | 0     |
| xPDO::LOG\_LEVEL\_ERROR | MODX\_LOG\_LEVEL\_ERROR | 1     |
| xPDO::LOG\_LEVEL\_WARN  | MODX\_LOG\_LEVEL\_WARN  | 2     |
| xPDO::LOG\_LEVEL\_INFO  | MODX\_LOG\_LEVEL\_INFO  | 3     |
| xPDO::LOG\_LEVEL\_DEBUG | MODX\_LOG\_LEVEL\_DEBUG | 4     |

## See Also

- **log\_level** System Setting
- **log\_target** System Setting
- [xPDO](extending-modx/xpdo "xPDO")
