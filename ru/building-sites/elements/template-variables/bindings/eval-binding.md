---
title: "EVAL привязка"
translation: "building-sites/elements/template-variables/bindings/eval-binding"
---

Привязка `@EVAL` присутствовала в более ранних версиях MODX и позволяла выполнять произвольный код для заполнения переменной шаблона.

Из-за связанных проблем безопасности её удалили в 3.0.

В качестве альтернативы используйте привязки [@SELECT](building-sites/elements/template-variables/bindings/select-binding), [@CHUNK](building-sites/elements/template-variables/bindings/chunk-binding) или [@SNIPPET](building-sites/elements/template-variables/bindings/snippet-binding); последние две можно использовать, например, для запуска сниппета.