---
title: "Валидация объектов"
translation: "extending-modx/xpdo/custom-models/validation"
---

## Что такое валидация объектов в xPDO?

xPDO проверяет объекты через `xPDO\Validation\xPDOValidator` (в MODX 3 подменяется на `MODX\Revolution\Validation\modValidator`). Метод [`getValidator()`](extending-modx/xpdo/class-reference/xpdoobject/validation/getvalidator) доступен у любого `xPDOObject`.

## Как это делается?

Правила можно объявить в XML-схеме объекта или добавить во время выполнения через [xPDOValidator](ru/extending-modx/xpdo/class-reference/xpdovalidator "xPDOValidator").

`xPDOObject::getValidator()` создаёт валидатор отложенно. Его конструктор сразу вызывает `_loadValidation(true)`, поэтому правила из карты объекта загружаются уже при получении валидатора — до вызова `validate()`.

В MODX используется `modValidator` (класс задаётся опцией `xPDO::OPT_VALIDATOR_CLASS`). Его метод `validate()` пропускает каждое сообщение `message` через лексикон MODX с помощью `lexicon()`, поэтому в правиле можно указать ключ лексикона.

## Пример использования

``` xml
<model package="test" baseClass="xPDOObject" platform="mysql" defaultEngine="MyISAM" tablePrefix="test_">
    <object class="myTest" table="test" extends="xPDOSimpleObject">
        <field key="name" dbtype="varchar" precision="255" phptype="string" default="" null="false" />

        <validation>
            <rule field="name"
                name="preventBlank"
                type="xPDOValidationRule"
                rule="xPDOMinLengthValidationRule"
                value="1"
                message="Пожалуйста укажите имя"
             />
        </validation>
    </object>
</model>
```

Сгенерируйте модель из схемы и проверьте объект в сниппете:

``` php
$output = '';
$modx->addPackage('test','/path/to/my/test/model/','test_');
$obj = $modx->newObject('myTest');
$validator = $obj->getValidator();
if ($validator->validate() == false) {
    $messages = $validator->getMessages();
    foreach ($messages as $errorMsg) {
        $output .= 'Произошла ошибка в поле "'.$errorMsg['field'].'": '.$errorMsg['message'];
    }
}
```

Будет выведено:

> Произошла ошибка в поле "name": Пожалуйста укажите имя.

## Правила

Есть три вида правил: `callable`, `preg_match` и `xPDOValidationRule`.

### Правило 'callable'

Правило `callable` вызывает переданную вами функцию.

В атрибуте `rule` укажите имя функции, например `myCallable`, и определите её до вызова `validate()`.

Функция получает два аргумента: значение поля и массив остальных атрибутов элемента `rule`. Пример правила:

``` php
<rule field="number" name="callable2"
    type="callable" rule="myCallable"
    min="10" message="Значение слишком маленькое. Может быть 10 или больше"
/>
```

Вызов:

``` php
function myCallable($value, $parameters) {
    return $value >= $parameters['min'];
}
$obj->set('number', 5);
$validator = $obj->getValidator();
if (!$validator->validate()) {
    foreach ($validator->getMessages() as $errorMsg) {
        $output .= 'Произошла ошибка в поле "'.$errorMsg['field'].'": '.$errorMsg['message'].'<br />';
    }
}
```

Вывод:

> Произошла ошибка в поле "number": Значение слишком маленькое. Может быть 10 или больше

Метод класса задаётся в атрибуте `rule` как `A::B`.

### Правило 'preg\_match'

Правило `preg_match` — регулярное выражение, которому должно соответствовать значение поля. Пример проверяет, содержит ли поле строку `php`:

``` php
<rule field="name" name="phpMatch"
    type="preg_match" rule="/php/i"
    message="Не содержит строку 'php'." />
```

В PHP:

``` php
$obj->set('name','test');
$validator = $obj->getValidator();
if ($validator->validate() == false) {
    $messages = $validator->getMessages();
    foreach ($messages as $errorMsg) {
        $o .= 'Произошла ошибка в поле "'.$errorMsg['field'].'": '.$errorMsg['message'].'<br />';
    }
}
```

Вывод:

> Произошла ошибка в поле "name": Не содержит строку 'php'.

### Правило 'xPDOValidationRule'

Правило `xPDOValidationRule` делегирует проверку классу, который расширяет `xPDOValidationRule`. Так создают сложные правила и используют встроенные:

1. [xPDOForeignKeyConstraint](extending-modx/xpdo/custom-models/validation/xpdoforeignkeyconstraint)
2. [xPDOMaxLengthValidationRule](extending-modx/xpdo/custom-models/validation/xpdomaxlengthvalidationrule)
3. [xPDOMaxValueValidationRule](extending-modx/xpdo/custom-models/validation/xpdomaxvaluevalidationrule)
4. [xPDOMinLengthValidationRule](extending-modx/xpdo/custom-models/validation/xpdominlengthvalidationrule)
5. [xPDOMinValueValidationRule](extending-modx/xpdo/custom-models/validation/xpdominvaluevalidationrule)
6. [xPDOObjectExistsValidationRule](extending-modx/xpdo/custom-models/validation/xpdoobjectexistsvalidationrule)

Как объявлять правила в схеме и писать собственные — в разделе [Validation Rules](extending-modx/xpdo/custom-models/defining-a-schema/validators).

## Смотрите также

-   [xPDOValidator](extending-modx/xpdo/class-reference/xpdovalidator "xPDOValidator")
