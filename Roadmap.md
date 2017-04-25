На данной странице изложены замечания и планы по дальнейшему развитию фреймверка.

## Стратегически

✔ [bluzman](https://github.com/bluzphp/bluzman)- удобный CLI интерфейс для автоматизации разработки  
✔ создание готовых модулей, которые можно будет легко устанавливать через bluzman благодаря [composer plugin](https://github.com/bluzphp/composer-plugin)  

## Тактически

☐ [module-categories](https://github.com/bluzphp/module-categories) - создание модуля для управления категориями  
☐ [module-media](https://github.com/bluzphp/module-media) - создание модуля для управления медиа-контентом  
☐ [module-comments](https://github.com/bluzphp/module-comments) - создание модуля для комментирования сущностей  

## Шаг за шагом

☑ Db Migration - нужен, скорей всего на чём-то типа http://phinx.org/  
☐ [Фильтрация](Filter) входных данных и данных попадающих во `View`- [#42](https://github.com/bluzphp/framework/issues/42)  
☐ Добавить пакет [Queue](Queue) и подсадить [Mailer](Mailer) на него - [#17](https://github.com/bluzphp/framework/issues/17)  
☐ Познакомить [Translate](Translate) с [intl](http://php.net/manual/en/book.intl.php) расширением  

## Пиксель к пикселю

☐ [Добавить bootbox](https://github.com/bluzphp/skeleton/issues/113) - http://bootboxjs.com/, при этом интерфейс должен быть универсальным, типа `bluz.confirm`  
☐ Добавить datepicker - http://www.eyecon.ro/bootstrap-datepicker/  
☐ Добавить colorpicker - http://www.eyecon.ro/bootstrap-colorpicker/  
☐ Добавить File Uploader - http://blueimp.github.com/jQuery-File-Upload/  