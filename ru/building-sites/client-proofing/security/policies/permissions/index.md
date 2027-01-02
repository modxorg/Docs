---
title: "Разрешения"
translation: "building-sites/client-proofing/security/policies/permissions"
description: "Разрешения MODX: что такое одно разрешение и как политики группируют их."
---

## Что такое Разрешения?

Разрешение в MODX — это единый контроль доступа, который разрешает или запрещает действие. Представьте его как чекбокс: может пользователь выполнить действие или нет?
Пример — `content_types`: без этого разрешения в политике пользователь не увидит тип контента страницы.

Разрешения обычно настраивают не по отдельности, а в группах — [политиках доступа](building-sites/client-proofing/security/policies "Политика"). [Политика доступа](building-sites/client-proofing/security/policies "Политика") — это список разрешений; её также называют списком контроля доступа (ACL). Чтобы пользователи правили контент в панели управления, назначьте им политику "Content Editor".
Разрешения в MODX всегда аддитивны: при назначении нескольких политик пользователь получает все разрешения из каждой. Добавление политик никогда не удаляет разрешения. Например, политика "Load Only", добавленная администратору, не уберёт у него действия из политики "Администратор".

## Применение

На практике политики доступа привязаны к группам пользователей, а не к отдельным пользователям. Пользователя добавляют в группу, и он получает её политики.

Списки разрешений задают политики доступа (иконка замка в меню пользователя → **Контроль доступа**). Разрешения в них сгруппированы.

1. [Права Доступа - Политика Администратора](building-sites/client-proofing/security/policies/permissions/administrator-policy)
2. [Права Доступа - Политика Ресурса](building-sites/client-proofing/security/policies/permissions/resource-policy)

Шаблон политики определяет, какие чекбоксы доступны в политике. Полный список разрешений может быть очень длинным: перебирать сотни чекбоксов неэффективно. Шаблон сужает набор опций.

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
