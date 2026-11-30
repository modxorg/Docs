---
title: "Политики"
translation: "building-sites/client-proofing/security/policies"
description: "Политики доступа MODX: двенадцать штатных и шаблон, который определяет, что может содержать политика."
---

## Что такое политика доступа?

Политика доступа — это набор [разрешений](building-sites/client-proofing/security/policies/permissions "Разрешения"), определённых в панели управления. По умолчанию в MODX есть такие политики доступа:

| Политика | Что это | Шаблон политики |
| --- | --- | --- |
| Administrator | Политика администрирования контекста со всеми разрешениями по умолчанию. | AdministratorTemplate |
| Content Editor | Политика администрирования контекста с ограниченными разрешениями, относящимися к редактированию контента, но без разрешений на публикацию (`publish_document` / `unpublish_document`). | AdministratorTemplate |
| Context | Стандартная политика контекста, которую можно применять при создании списков ACL для получения базового доступа в контексте (read/write и view\_unpublished). | ContextTemplate |
| Developer | Политика администрирования контекста со всеми разрешениями администратора, кроме административных и относящихся к безопасности. | AdministratorTemplate |
| Element | Политика элемента MODX со всеми атрибутами. | ElementTemplate |
| Hidden Namespace | Прячет пространство имён из списков. Даёт только `view`, запрещает `load` и `list`. | NamespaceTemplate |
| Load Only | Минимальная политика с разрешением на загрузку объекта. | ObjectTemplate |
| Load, List and View | Разрешает загрузку, чтение и просмотр. | ObjectTemplate |
| Media Source Admin | Политика администрирования медиа источника. | MediaSourceTemplate |
| Media Source User | Политика пользователя медиа источника, с базовым просмотром и использованием - но без редактирования. | MediaSourceTemplate |
| Object | Политика объекта со всеми разрешениями. | ObjectTemplate |
| Resource | Политика ресурсов MODX со всеми атрибутами. | ResourceTemplate |

Шаблон политики определяет, какие разрешения она может содержать: это список чекбоксов при создании политики. Смотрите [Шаблоны политик](building-sites/client-proofing/security/policies/policytemplates "Шаблоны политик").

Перед настройкой штатной политики продублируйте и переименуйте её. Обновление 3.x меняет только описание штатных политик и не пересоздаёт их.

## Права страницы


Странице политик нужно право `policy_view` — увидеть список, `policy_new` и `policy_save` — создать политику, `policy_edit` — изменить, `policy_delete` — удалить. Для шаблонов нужны `policy_template_view`, `policy_template_new`, `policy_template_save`, `policy_template_edit` и `policy_template_delete`.

## Создание и редактирование

Чтобы создать Политику доступа в менеджере, перейдите к

> иконка замка в меню пользователя → **Контроль доступа** → вкладка **Политики доступа**

Здесь можно добавить новые политики. Чтобы изменить политику, щелкните по ней правой кнопкой.

## Использование

Три варианта использования по умолчанию:

### Доступ к контекстам

Политику доступа можно назначить как [ACL](building-sites/client-proofing/security/policies/acls "ACLs") на контекст и группу пользователей с минимальной [Ролью](building-sites/client-proofing/security/roles "Роли"). Пользователи группы с минимальной указанной ролью получают разрешения политики в этом контексте.

Штатная ["Administrator"](building-sites/client-proofing/security/policies/permissions/administrator-policy "Политики - Политика Администратора") содержит все [разрешения](building-sites/client-proofing/security/policies/permissions "Разрешения") для ACL контекста. Для своей политики с ограничениями продублируйте её.

Кнопки публикации в менеджере требуют `publish_document` в Context Access ACL на контексте **`mgr`**. Политика только на другом контексте эти кнопки не откроет. Подробнее: [ACL: публикация в менеджере](building-sites/client-proofing/security/policies/acls#publikaciya-v-menedzhere-i-neskolko-grupp).

### Доступ к группе ресурсов

Доступ к ресурсам разграничивают ролями и группами ресурсов. Штатная [Ресурсная политика](building-sites/client-proofing/security/policies/permissions/resource-policy "Разрешения - Ресурсная политика") содержит основные разрешения для ACL групп ресурсов.

Назначьте политику "Resource" группе ресурсов "Documents HR", затем дайте группе «Отдел кадров» доступ к ней через ACL ресурса:

![](acl-rg1.png)

Ресурсы "Documents HR" станут доступны только пользователям «Отдел кадров».

### Доступ к элементам категории

Просмотр элементов ограничивается ACL категорий. Пусть категорию 'Gallery' видит только группа 'Developers'. Создайте ACL на вкладке **Категории элементов** этой группы:

![](acl-ecat1.png)

## Примеры

Пример своей политики:

![](policy1.png)

Её разрешения:

![](policy1-perm.png)

Разрешения, которые вы здесь отмечаете, и получают пользователи этой политики.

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
