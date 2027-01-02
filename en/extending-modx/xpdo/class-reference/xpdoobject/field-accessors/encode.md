---
title: "encode"
_old_id: "1872"
_old_uri: "2.x/class-reference/xpdoobject/field-accessors/encode"
---

## xPDOObject::encode

`save()` calls `encode()` automatically for fields declared with `phptype="password"`, so pass the plain value instead of hashing it first. xPDO 3.x accepts only `password` and `md5` for `$type`, and both produce the same MD5 hash. Any other type logs an error and returns `$source` unchanged. xPDO also logs a non-string or empty `$source` and returns it as passed.

To use a stronger algorithm, override `encode()` in your `xPDOObject` subclass.

## Syntax

``` php
string encode (string $source, [string $type = 'md5'])
```

- `$source` — the value to encode.
- `$type` — `password` or `md5`; both call `md5()`.

## Example

``` php
$hash = $user->encode($plainPassword, 'password');
```

## See Also

- [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject")