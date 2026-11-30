---
title: "Настройка вкладок"
translation: "building-sites/client-proofing/form-customization/tabs"
description: "Области формы ресурса в MODX, которые настройка форм может спрятать или переименовать, и как добавить свою область."
---

Настройка форм прячет или переименовывает вкладки формы ресурса и их части.

**Если область не вкладка**
Список **Области** в наборе (**Админ → Настройка форм**) не совпадает с вкладками «Документ», «Настройки», «Дополнительные поля (TV)» и «Ресурсные группы». Идентификаторы относятся ко вкладке целиком или к её *части*.

## Области формы

| ID | Заголовок области по умолчанию | Описание |
| --- | --- | --- |
| modx-resource-settings | Документ | Основная вкладка |
| modx-resource-main-left | | |
| modx-resource-content-above | | |
| modx-resource-content-below | | |
| modx-resource-main-right | | |
| modx-resource-main-right-top | | |
| modx-resource-main-right-middle | | |
| modx-resource-main-right-bottom | | |
| modx-page-settings | Настройки | Основная вкладка |
| modx-page-settings-left | | |
| modx-page-settings-right | | |
| modx-page-settings-box-left | | |
| modx-page-settings-box-right | | |
| modx-panel-resource-tv | Дополнительные поля (TV) | Основная вкладка |
| modx-resource-access-permissions | Ресурсные группы | Основная вкладка |

Набор, привязанный к **Create Resource**, предлагает на две области меньше: `modx-resource-content-above` и `modx-resource-content-below`.

## Добавление новых вкладок

Откройте вкладку **Области** набора и нажмите **Создать**. Задайте идентификатор, например `my-new-tab`, и **Заголовок**.

![](fc_new_tab.jpg)

Используйте этот идентификатор, когда нужно обратиться к области, — например при переносе TV на новую вкладку.

Идентификатор должен быть уникален в пределах набора. Созданную область удаляют пунктом **Удалить** контекстного меню; области самой формы удалить нельзя.

## Смотрите также

1. [Настройка менеджера](building-sites/client-proofing/form-customization)
2. [Профили настройки формы](building-sites/client-proofing/form-customization/profiles)
3. [Наборы настроек формы](building-sites/client-proofing/form-customization/sets)
   1. [Правила настройки формы](building-sites/client-proofing/form-customization/rules)
4. [Пользовательские темы системы управления](building-sites/client-proofing/custom-manager-themes)
