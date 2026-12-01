---
title: "Тип вывода TV - Разделитель"
translation: "building-sites/elements/template-variables/output-types/delimiter"
---

## Тип вывода TV - Разделитель

Этот тип вывода режет значение TV по `||` и склеивает части заданным разделителем.

Если разделитель ни разу не сохраняли, разделителем будет запятая.

**Check Box** и **Listbox (Multi-Select)** хранят `||`, поэтому этот тип их разделяет. **Tag** и **Auto-Tag** уже хранят список через запятую. Этот тип такой список не режет.

## Свойства вывода

| Имя | Описание |
| --- | --- |
| Разделитель | Символы между пунктами. Несохранённое свойство даёт запятую. |

## Смотрите также

1. [Тип вывода Date](building-sites/elements/template-variables/output-types/date)
2. [Тип вывода Delimiter](building-sites/elements/template-variables/output-types/delimiter)
3. [Тип вывода HTML Tag](building-sites/elements/template-variables/output-types/html)
4. [Тип вывода Image](building-sites/elements/template-variables/output-types/image)
5. [Тип вывода URL](building-sites/elements/template-variables/output-types/url)