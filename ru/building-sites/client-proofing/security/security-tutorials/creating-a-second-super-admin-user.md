---
title: "Второй пользователь Super Admin"
translation: "building-sites/client-proofing/security/security-tutorials/creating-a-second-super-admin-user"
description: "Создать второго администратора MODX: группа и роль, которые дают нужные права."
---

## Задача

Нужен ещё один пользователь MODX с полным доступом к менеджеру и всеми [разрешениями](building-sites/client-proofing/security/policies/permissions "Permissions") администратора. Второй Administrator получает ключи от _всего_ сайта: он сможет изменить или удалить вашу учётную запись. Проверьте, подходит ли вам такой вариант.

Для доступа в меньшем объёме см. урок [Доступ пользователя к менеджеру](building-sites/client-proofing/security/security-tutorials/giving-a-user-manager-access "Giving a User Manager Access"). Видео [Understanding MODX Revolution Security](http://vimeo.com/13856994) показывает сложные схемы прав.

## Решение


Войдите в менеджер сайта:

1. Создайте нового пользователя: иконка замка в меню пользователя → **Пользователи** → **Создать пользователя** (кнопка)
2. Задайте уникальные username, password и email.
3. Перед сохранением откройте вкладку **Права доступа** и нажмите **Добавить пользователя в группу**
    1. **User Group:**`Administrator`
    2. **Role:**`Super User`
4. Сохраните пользователя. (Позже можно вернуться в иконку замка в меню пользователя → **Пользователи** и правым кликом обновить свойства.)
5. Проверьте вход в менеджер из другого браузера.

## Почему нельзя добавить ещё одного Administrator с другой [ролью](building-sites/client-proofing/security/roles "Roles"), например "Member"?

Войдите под другим именем только с ролью "Member" — доступ отклонят. Причина в [контекстном доступе](building-sites/contexts "Contexts") и [политиках доступа](building-sites/client-proofing/security/policies "Policies"). Откройте иконку замка → **Контроль доступа**, правым кликом по Administrator выберите **Редактировать группу пользователя**, затем вкладку **Контексты**. Увидите примерно такое:

![](user-group-perms.jpg)

По умолчанию в MODX два контекста: **web** (сайт) и **mgr** (менеджер). Из таблицы видно: минимальная роль — Super User, а Access Policy контекста — "Administrator".

### Minimum Role

На экране Context Access видно: нужна хотя бы роль "Super User". "Member" недостаточно — администратор с ролью "Member" не войдёт.

### Roles

Если у второго администратора _те же_ привилегии, его роль эквивалентна вашей. Новая роль не нужна.

Политика доступа определяет, что может и чего не может пользователь с этой ролью.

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
