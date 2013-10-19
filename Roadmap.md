На данной странице изложены замечания и планы по дальнейшему развитию фреймворка.

## Стратегически

* [skeleton#39](https://github.com/bluzphp/skeleton/issues/39) - создание готовых модулей, которые можно будет легко устанавливать через composer

## Тактически

* [skeleton#21](https://github.com/bluzphp/skeleton/issues/21) - создание модуля для комментирования сущностей
* [skeleton#22](https://github.com/bluzphp/skeleton/issues/22) - создание модуля для управления категориями
* [skeleton#23](https://github.com/bluzphp/skeleton/issues/23) - создание модуля для управления медиа-контентом

## Шаг за шагом

* [Auth](wiki/Auth) адаптеры - расширить функционал, добавить возможность использование сторонней авторизации аля через социалки, дополнительное требование - привязка нескольких средств авторизации к одному юзеру ([#142](https://github.com/bluzphp/framework/issues/142))
* [Db](wiki/Db) - таки местами не очень удобен, надо бы продумать более тщательный подход
* Надо бы привести работу с БД к одному формату (это касается [Db](wiki/Db) и [Db Table](wiki/Db-Table)), возможно по аналогии с finder в Yii2
* Добавить связи в [Db Table](wiki/Db-Table), размышления [тут](https://github.com/bluzphp/framework/wiki/Db-Row#todo-tbd), и соответсвующая задача - [#134](https://github.com/bluzphp/framework/issues/134)
* Db Migration - нужен, скорей всего на чём-то типа http://phinx.org/
* [Filter](wiki/Filter) - фильтрация входных данных и данных попадающих во `View`, пока лишь текстовочка и задача [https://github.com/bluzphp/framework/issues/42](#42)
* [EventManager](wiki/EventManager)- просмотреть где и какие события бросать, или остановиться на текущих
* Есть пересечение между помощниками [Layout](wiki/Layout) и [View](wiki/View), надо бы их разрулить
* Добавить пакет [Queue](wiki/Queue) и подсадить [Mailer](wiki/Mailer) на него - [#17](https://github.com/bluzphp/framework/issues/17)
* Познакомить [Translate](wiki/Translate) с [intl](http://php.net/manual/en/book.intl.php) расширением

## Пиксель к пикселю

* [Добавить bootbox](https://github.com/bluzphp/skeleton/issues/113) - http://bootboxjs.com/, при этом интерфейс должен быть универсальным, типа `bluz.confirm`
* Добавить datepicker - http://www.eyecon.ro/bootstrap-datepicker/
* Добавить colorpicker - http://www.eyecon.ro/bootstrap-colorpicker/
* Добавить File Uploader - http://blueimp.github.com/jQuery-File-Upload/