---
title: "Группы пользователей"
translation: "building-sites/client-proofing/security/user-groups"
description: "Группы пользователей MODX: права, которые они несут, пять видов доступа и роли внутри группы."
---

## Что такое группа пользователей?

В MODX права выдают _группам пользователей_, а не отдельным пользователям. Пользователь может входить в _несколько_ групп и должен состоять хотя бы в одной, чтобы иметь права. Что он может делать, зависит от этих групп; в других CMS это называют «ролью».

Чтобы править права группы: иконка замка → **Контроль доступа**, правый клик по группе или создание новой.

Группа пользователей может задавать доступ к пяти областям:


- **Контексты** — доступ к менеджеру или к front-end порталу входа.
- **Группы ресурсов** — доступ к группе ресурсов.
- **Категории элементов** — доступ к элементам категории.
- **Источники файлов** — ограничение доступа к папкам на файловой системе или к контейнерам S3.
- **Пространства имён** — ограничение доступа к элементам пространства имён.

## Управление участниками

Добавлять и убирать пользователей из группы можно при редактировании пользователя: иконка замка → **Пользователи**, правый клик по пользователю, вкладка **Права доступа**.

Другой способ: иконка замка → **Контроль доступа** — там дерево групп и их участников. Правый клик по группе позволяет:

- добавить пользователя через пункт контекстного меню
- отредактировать группу и добавить пользователя в таблице

### Назначение политик

Какие политики брать:

- Политики на вкладке **Контексты** стройте на основе стандартной политики Administrator.
- Политики на вкладке **Группы ресурсов** стройте на основе стандартной политики Resource.
- Политики на вкладке **Категории элементов** стройте на основе стандартной политики Element.

### Настройки группы

Вкладка «Настройки» группы задаёт значения [настроек](building-sites/settings), которые наследуют все участники. Порядок: настройка пользователя → настройка группы → настройка контекста → системная настройка.

## Роли в группах пользователей

Роль внутри группы необязательна: пользователь может состоять в ней и без роли. Роли дают более тонкую настройку прав, чем в прошлых версиях MODX.

Чтобы доступ к ресурсам получили только Supervisors из "HR Department", создайте роль "Supervisor" с authority ниже 9999 (например 3). Добавьте пользователей в группу на экране её редактирования и назначьте им роль Supervisor.

Затем добавьте Resource Policy (подойдёт встроенная в MODX) к группе ресурсов, доступ к которой вы ограничиваете. Получится примерно так:

![](ug-rg-grid1.png)

Эта ACL ограничит все ресурсы в контексте web и группе "TestResourceGroup4" пользователями "HR Department" с ролью не слабее Supervisor. Роли с меньшим authority тоже получат доступ: Coordinator с authority 2 тоже попадёт под ACL.

### Права страницы

Странице групп нужны права: `usergroup_view` — увидеть список, `usergroup_new` и `usergroup_save` — создать группу, `usergroup_edit` — изменить, `usergroup_delete` — удалить. Для участников: `usergroup_user_list` — увидеть, `usergroup_user_edit` — добавить и убрать.

### Назначение групп и ролей в коде

Чтобы назначить группу из PHP, смотрите [modUser](extending-modx/core-model/moduser). В менеджере используйте шаги выше.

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
