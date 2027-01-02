---
title: "xPDO.setLogTarget"
description: "Sets the log target for xPDO::_log() calls."
_old_id: "1256"
_old_uri: "2.x/class-reference/xpdo/xpdo.setlogtarget"
---

## xPDO::setLogTarget

Sets the log target for `xPDO::_log()` calls. Returns the previous target.

Values for `$target`:

- `ECHO` — writes output to STDOUT.
- `HTML` — writes output to STDOUT with HTML formatting.
- `FILE` — sends output to a log file.
- An array with a `target` key set to one of the values above. For `'target' => 'FILE'`, add an `options` key with an array containing `filename` and/or `filepath`.
- `ARRAY`: appends the formatted message to `options.var` (an array or `ArrayAccess` object).
- `ARRAY_EXTENDED`: appends an array with `content` and `level` to `options.var`.

`ARRAY` and `ARRAY_EXTENDED` are handled by `xPDO::_log()`; the MODX system-setting lexicon lists only `FILE`, `HTML`, and `ECHO`.


## Syntax

``` php
mixed setLogTarget ([string|array $target = 'ECHO'])
```

## Examples

``` php
$xpdo->setLogTarget('HTML');
```

``` php
$xpdo->setLogLevel(xPDO::LOG_LEVEL_WARN);
$xpdo->setLogTarget(array(
   'target' => 'FILE',
   'options' => array(
       'filename' => 'install.' . strftime('%Y-%m-%dT%H:%M:%S')
    )
));
```

## See Also

- [xPDO](extending-modx/xpdo "xPDO")
- [xPDO.log](extending-modx/xpdo/class-reference/xpdo/xpdo.log)
