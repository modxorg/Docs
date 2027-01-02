---
title: "Использование пользовательских классов загрузчика"
translation: "extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/using-custom-loader-classes"
---

Определите эти статические методы в производном классе `xPDOObject`, в том числе в классе для конкретного драйвера, чтобы переопределить загрузку строк:

| Метод | Вызывается через `xPDO::call()` | Как перехватить |
|---|---|---|
| `load()` | Да | Переопределите метод |
| `loadCollection()` | Да | Переопределите метод |
| `loadCollectionGraph()` | Да | Переопределите метод |
| `_loadInstance()` | Да | Переопределите метод; вызывается при гидрации объектов итератором или через `hydrateGraph()` |
| `_loadRows()` | Нет | Вызывается напрямую из `load()` внутри `xPDOObject`; переопределите `load()` и вызовите свою версию `_loadRows()` |
| `_loadCollectionInstance()` | Нет | Вызывается напрямую из `loadCollection()` внутри `xPDOObject`; переопределите `loadCollection()` и вызовите свою версию `_loadCollectionInstance()` |

В xPDO 3.x `xPDO::call()` определяет класс для текущей платформы и вызывает статический метод на нём.

Переопределение добавляет поведение к методам объекта и коллекции [xPDO](extending-modx/xpdo "xPDO") и [xPDOObject](extending-modx/xpdo/class-reference/xpdoobject "xPDOObject"): например, проверку безопасности или обработку i18n перед загрузкой строки.

В MODX `modAccessibleObject` переопределяет `_loadInstance()`, `_loadCollectionInstance()`, `load()` и `loadCollection()`: он проверяет политику `load` и обнуляет экземпляр, если проверка не прошла (`modAccessibleObject.php:35-70`).

