---
title: "Рассылка по расписанию"
translation: "extending-modx/creating-components/scheduled-newsletter"
---

Последнее занятие — самое короткое: всё уже сделано, осталось добавить скрипт отправки писем по расписанию.

Алгоритм работы компонента:

* Создаём рассылку и указываем ей свойства. Обязательно указать шаблон или сниппет.
* Добавляем пользователей (или они добавляются самостоятельно, через сайт).
* На странице очереди писем добавляем новые, выбирая рассылку. Текст письма генерируется сниппетом или шаблоном — в зависимости от того, что указано в рассылке.
* Отправляем письма: вручную из админки или скриптом по расписанию.

Всё, кроме скрипта, уже сделано.

## Отправка писем по расписанию

Всё необходимое уже прописано в классе `sxQueue`: подключаем модель компонента, выбираем записи и вызываем метод `send()`.

``` php
<?php
// Это для вызова из директории разработки
if (file_exists(dirname(dirname(dirname(dirname(dirname(__FILE__))))) . '/config.core.php')) {
    require_once dirname(dirname(dirname(dirname(dirname(__FILE__))))) . '/config.core.php';
}
else {
    require_once dirname(dirname(dirname(dirname(dirname(dirname(__FILE__)))))) . '/config.core.php';
}

// Получаем конфиг и вызываем MODX
require_once MODX_CORE_PATH . 'config/' . MODX_CONFIG_KEY . '.inc.php';
require_once MODX_CONNECTORS_PATH . 'index.php';

// Добавляем модель
$modx->addPackage('sendex', MODX_CORE_PATH . 'components/sendex/model/');

// Выбираем 100 писем
$q = $modx->newQuery('sxQueue');
$q->limit($modx->getOption('sendex_queue_limit', null, 100, true));

// Отправляем
$queue = $modx->getCollection('sxQueue', $q);
/** @var sxQueue $email */
foreach ($queue as $email) {
    $email->send();
}
```

После отправки письмо удаляется, поэтому скрипт можно запускать хоть каждые 2 минуты — нагрузки он не создаст.

Файл добавлен в `/core/components/sendex/cron/send.php`, чтобы его нельзя было вызвать из браузера. Иначе отправлять письма мог бы кто угодно.

Добавить в cron можно вручную (см. документацию к своему хостингу). Обычно нужно зайти на сервер через SSH, набрать **crontab -e** и в редакторе добавить:

``` php
*/2  *  * * *   php /var/www/site/www/core/components/sendex/cron/send.php
```

Сервер будет дергать файл каждые 2 минуты, и все рассылки улетят мгновенно. На лабораторном тарифе MODXCloud я не смог зайти в SSH — похоже, отключено.

[Вот коммит с файлом send.php](https://github.com/bezumkin/Sendex/commit/52b15960eeddb2968bc1585f9e6f630c8b59438f).

## Добавление писем через API

Автоматизировать добавление писем в рассылку сложно: ситуаций и условий может быть много. Рассылка новых тикетов из раздела вопросов или новостей с шаблоном 5 из родителя 13 — это всё не нарисуешь в интерфейсе.

Автоматическое добавление писем в рассылку остаётся на совести разработчика сайта. Мы ему уже всё подготовили:

* Создать сниппет или шаблон, который будет формировать тело письма.
* Создать рассылку и указать сниппет или шаблон.
* Получить объект `sxNewsletter` и вызвать метод `addQueues`.

Код:

``` php
$modx->addPackage('sendex', MODX_CORE_PATH . 'components/sendex/model/');

/** @var sxNewsletter $newsletter */
if ($newsletter = $modx->getObject('sxNewsletter', array('name' => 'Рассылка новостей'))) {
    $newsletter->addQueues();
}
```

Этот код можно вызывать при публикации новых страниц, по расписанию или любым другим способом. В своём сниппете или шаблоне можно выбирать любые документы по любым условиям, набивать рассылки любой информацией.

## Заключение

На этом курс занятий заканчивается.

Задавайте вопросы, обсудим непонятности. В ближайшее время я просмотрю код, возможно немного доработаю логику и выложу в репозиторий.

За всеми изменениями можно [следить на GitHub](https://github.com/bezumkin/Sendex/commits/master).

## Узнать больше

* [Настройка рабочего места: MODXCloud + PhpStorm](extending-modx/creating-components/customize-the-workplace)
* [Разбор структуры компонента, зачем нужны assets, core и остальные?](extending-modx/creating-components/component-structure)
* [Основы Git и первый коммит заготовки компонента на Github](extending-modx/creating-components/git-basics/)
* [Логика работы, схему и модель таблицы в БД](extending-modx/creating-components/work-logic)
* [Сборка и установка первой версии пакета](extending-modx/creating-components/package-build)
* [Пишем интерфейс: виджеты ExtJS и процессоры](extending-modx/creating-components/extjs-widgets)
* [Пишем интерфейс: таблица подписок и окошко создания](extending-modx/creating-components/letter-queue-table)
* [Пишем интерфейс: окно редактирования подписки](extending-modx/creating-components/subscription-edit-window)
* [Сниппет Sendex и формы подписки\отписки](extending-modx/creating-components/snippet-sendex)
* [Самостоятельная подписка\отписка пользователя](extending-modx/creating-components/subscription-table)