---
title: "Пользователи"
translation: "building-sites/client-proofing/security/users"
description: "Пользователи MODX: их поля, флаг суперпользователя, настройки пользователя и свойства пользователя на сайте."
---

## Что такое пользователь?

Пользователь — это вход в MODX.

Пользователей назначают в группы пользователей. У групп есть [ACL](building-sites/client-proofing/security/policies/acls "ACL"), и они задают доступ.

## Суперпользователь

Поле `sudo` делает пользователя суперпользователем. Проверки политик для него не выполняются. Пользователь видит всё, что бы ни говорили ACL.

Выдать этот флаг может только пользователь с правом `set_sudo`. Администратор свежей установки получает его.

## Настройки пользователя

Настройка пользователя перекрывает настройку группы с тем же ключом. Порядок:

`системная настройка → настройка контекста → настройка группы → настройка пользователя`

Чтобы изменить настройки пользователя, откройте иконку замка → **Пользователи**, щёлкните пользователя правой кнопкой и выберите **Редактировать**, затем вкладку **Настройки**.

Настройки можно менять только после создания пользователя: на форме создания вкладки нет, видит её только sudo.

<!-- MEDIA: screenshot-admin | nice | Вкладка «Настройки» карточки пользователя, одна строка настройки | Замок → Пользователи → правая кнопка → Редактировать → Настройки; одна синтетическая строка настройки; войти sudo. Файл: user-settings-tab.png -->

## Пользователи на сайте

После входа на сайт имя и ID пользователя доступны как [свойства](building-sites/properties-and-property-sets "Свойства и наборы свойств"):

``` php
[[+modx.user.id]] - Выводит ID
[[+modx.user.username]] - Выводит имя
```

Если пользователь не вошёл, ID равен 0, а имя `(anonymous)` — значение настройки `default_username`.

**Помните**
Вход в менеджер (`mgr`) не выполняет вход на сайт (`web`). Без входа на сайт цепочка **системная настройка → настройка контекста → настройка группы → настройка пользователя** применяется не полностью. [Код, который читает настройку](extending-modx/xpdo/class-reference/xpdoobject/configuration-accessors/getoption "getOption"), следует тому же разделению.

## Поля пользователя

Поля пользователя:

| Имя | Описание |
| --- | --- |
| id | ID пользователя. |
| username | Имя пользователя. |
| password | Зашифрованный пароль. |
| cachepwd | Кэшированный пароль. |
| class\_key | Класс пользователя. Пользователь производного класса наследует его поведение. |
| active | 1 или 0. Если 0, пользователь не сможет войти. |
| remote\_key | Ключ для приложений внешней аутентификации. |
| remote\_data | JSON-массив данных для приложений внешней аутентификации. |
| hash\_class | Класс хеширования пароля. По умолчанию в MODX 3: `MODX\Revolution\Hashing\modNative`. |
| salt | Записанная соль. Штатный хешер `modNative` эту колонку не использует. |
| primary\_group | Группа, из которой пользователь получает дашборд и права. |
| session\_stale | Устарела ли сессия. Становится истиной при смене пароля, чтобы старые сессии перестали работать. Управляется MODX; вручную не меняйте. |
| sudo | Суперпользователь ли. См. [Суперпользователь](#суперпользователь). |
| createdon | Дата создания. |

К пользователю привязан профиль. Его поля:

| Имя | Описание |
| --- | --- |
| internalKey | ID пользователя. |
| fullname | Полное имя. |
| email | Адрес почты. |
| phone | Номер телефона. |
| mobilephone | Номер мобильного. |
| fax | Номер факса. |
| blocked | 1 или 0. Если 1, пользователь не сможет войти. |
| blockeduntil | Метка времени: до неё вход запрещён. |
| blockedafter | Метка времени: после неё вход запрещён. |
| logincount | Число входов. |
| lastlogin | Последний вход. |
| thislogin | Вход в текущей сессии. |
| failedlogincount | Неудачных входов с последнего успешного. |
| sessionid | ID сессии. Устарело. |
| dob | Дата рождения. |
| gender | 0: ни одного, 1: мужской, 2: женский. |
| address | Физический адрес. |
| country | Страна. |
| city | Город. |
| zip | Индекс или почтовый код. |
| state | Область или провинция. |
| photo | Путь к картинке пользователя. Она показывается в шапке менеджера и загружается через медиа-источник из настройки `photo_profile_source` через коннектор phpthumb, который требует авторизацию в контексте и право `view` на этот медиа-источник; анонимные посетители получают 401. Если картинки нет и включена настройка `enable_gravatar`, используется Gravatar. |
| comment | Необязательный комментарий. |
| website | Сайт. |
| extended | JSON-массив для дополнительных полей. |

## Настройки учётных записей

| Настройка | Что делает |
| --- | --- |
| `passwordless_activated` | Включает вход по волшебной ссылке. По умолчанию выключено. |
| `passwordless_expiration` | Время жизни волшебной ссылки, в секундах. По умолчанию 3600. |
| `password_min_length` | Минимальная длина пароля. По умолчанию 12. |
| `password_generated_length` | Длина пароля, который генерирует MODX. По умолчанию 16. |
| `allow_multiple_emails` | Может ли у пользователя быть несколько адресов. |
| `clean_phone_number` | Чистится ли номер телефона перед сохранением. По умолчанию не поставляется; создайте настройку вручную, если нужна. |
| `default_username` | Имя пользователя, который не вошёл. По умолчанию `(anonymous)`. |
| `enable_gravatar` | Используется ли Gravatar, если у пользователя нет картинки. |
| `photo_profile_source` | Медиа-источник, из которого грузится картинка пользователя. |
| `unauthorized_page` | Страница, куда попадает пользователь без доступа. |
| `access_context_enabled` | Проверяется ли доступ к контексту вообще. |
| `access_resource_group_enabled` | Проверяется ли доступ к группе ресурсов вообще. |

## Пользовательские поля

### Работа с дополнительными полями

Значения поля `extended` возвращаются массивом:

``` php
/* получить поле extended "color": */
$fields = $profile->get('extended');
$color = $fields['color'];
/* задать color = red */
$fields = $profile->get('extended');
$fields['color'] = 'red';
$profile->set('extended',$fields);
$profile->save();
```

## Смотрите также

1. [Безопасность (ACLs)](building-sites/client-proofing/security)
2. [Пользователи](building-sites/client-proofing/security/users)
3. [Группы пользователей](building-sites/client-proofing/security/user-groups)
4. [Группы ресурсов](building-sites/client-proofing/security/resource-groups)
5. [Роли](building-sites/client-proofing/security/roles)
6. [Политики](building-sites/client-proofing/security/policies)
    1. [Разрешения](building-sites/client-proofing/security/policies/permissions)
        1. [Политика администратора](building-sites/client-proofing/security/policies/permissions/administrator-policy)
        2. [Ресурсная политика](building-sites/client-proofing/security/policies/permissions/resource-policy)
    2. [ACL](building-sites/client-proofing/security/policies/acls)
    3. [Шаблоны политик](building-sites/client-proofing/security/policies/policytemplates)
7. [Учебники по безопасности](building-sites/client-proofing/security/security-tutorials)
    1. [Доступ менеджера](building-sites/client-proofing/security/security-tutorials/giving-a-user-manager-access)
    2. [Страницы только для участников](building-sites/client-proofing/security/security-tutorials/making-member-only-pages)
    3. [Второй суперпользователь](building-sites/client-proofing/security/security-tutorials/creating-a-second-super-admin-user)
    4. [Ограничение элемента](building-sites/client-proofing/security/security-tutorials/restricting-an-element-from-users)
    5. [Об анонимном пользователе](building-sites/client-proofing/security/security-tutorials/more-on-the-anonymous-user-group)
8. [Диагностика безопасности](building-sites/client-proofing/security/troubleshooting-security)
    1. [Ручной сброс пароля пользователя](building-sites/client-proofing/security/troubleshooting-security/resetting-a-user-password-manually)
