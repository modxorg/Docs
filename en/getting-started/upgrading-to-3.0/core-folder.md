---
title: Core folder
---

In 3.0 the core folder can no longer be moved to a custom path or renamed. Composer manages dependencies and autoloading for the core, which requires the standard location. [#15476](https://github.com/modxcms/revolution/issues/15476)

## Upgrading

If you have a custom core directory, or the core sits outside the webroot, reverse that before upgrading:

1. Move the core directory back to /core/ in the root of the installation.
2. Edit `config.core.php`, `/manager/config.core.php`, and `/connectors/config.core.php` to use the updated core path.

The `MODX_CORE_PATH` definition in `core/config/config.inc.php` is only a fallback. It never runs once `config.core.php` already defines the constant, so it does not need changing. Keep the two in sync if you edit it anyway.

After those steps, run the MODX installer to verify the path was updated correctly.


## But what about security?

From a security point of view, physically moving the core out of the webroot and blocking access to it another way are equivalent.

Block access to the core on Apache, along with other sensitive directories and files, including dotfiles except `.well-known`:

```` 
RewriteRule ^(\.(?!well-known)|_build|_gitify|_backup|core|config.core.php)  /index.php?q=doesnotexist [L,R=404]
````

And for nginx:

````
location ~ ^/(\.(?!well-known)|_build|_gitify|_backup|core|config.core.php) {
    rewrite ^/(\.(?!well-known)|_build|_gitify|_backup|core|config.core.php) /index.php?q=doesnotexist;    
}
````

These examples pass the request to MODX with a non-existent alias. The result matches the rest of your site.

On high-traffic sites, return 404 immediately instead of letting the request reach MODX. That response differs from a regular error, so an attacker can infer the requested files probably exist.

For nginx, that would look like this:

````
location ~ ^/(\.(?!well-known)|_build|_gitify|_backup|core|config.core.php) {
    return 404;    
}
````
