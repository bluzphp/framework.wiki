## Описание

### Требования

Требует PHP 5.4+

### Модули

Системные:
* [acl](wiki/Module-Acl) - раздача прав по ролям
* [cache](wiki/Module-Cache) - просмотр статистика memcached и сброс кеша
* [system](wiki/Module-System) - системные утилиты
* [tests](wiki/Module-Tests) - различные тестовые модули, подборка best practice

Функциональные:
* [comments](wiki/Module-Comments) - комментарии
* [pages](wiki/Module-Pages) - статические страницы
* [users](wiki/Module-Users) - управление пользователями

### Компоненты

* [ACL](wiki/Acl)
* [Auth](wiki/Auth)
* [Cache](wiki/Cache)
* [Config] (wiki/Config)
* [Controller] (wiki/Controller)
* [Crud](wiki/Crud)
* [DB](wiki/Db), [DB Row](wiki/Db-Row), [DB Table](wiki/Db-Table)
* [Debug](wiki/Debug)
* [Grid](wiki/Grid)
* [EventManager](wiki/EventManager)
* [Layout](wiki/Layout)
* [Messages](wiki/Messages)
* [RCL](wiki/Rcl)
* [Registry](wiki/Registry)
* [Request](wiki/Request)
* [Router](wiki/Router)
* [Session](wiki/Session)
* [Translate](wiki/Translate)
* [View](wiki/View)

## Настройки

## Стандарты кодирования
### PHP
https://github.com/php-fig/fig-standards/tree/master/accepted

## TODO TBD

### Думать
* ~~Переехать на 5.4? Там есть удобная фишка с замыканием $this~~
* ~~Добавить еще роуты - статические и на основе регулярных выражений~~
* ~~[Acl](wiki/Acl) - переделать на Event-based систему? создать альтернативную-упрощенную-юзабельную?~~
* [Auth](wiki/Auth) адаптеры - расширить функционал, добавить возможность использование сторонней авторизации аля через социалки, дополнительное требование - привязка нескольких средств авторизации к одному юзеру
* [Crud](wiki/Crud) - должен быть действительно удобным, правильный CRUD экономит уйму времени
* [Grid](wiki/Grid) - тесная интеграция с CRUD
* Продумать [Translate](wiki/Translate)- интерфейс думаю переводить gettext'ом, контент пока не трогаем.
* [EventManager](wiki/EventManager)- просмотреть где и какие события бросать, или остановиться на текущих
* [Rcl](wiki/Rcl) - проверить текущий функционал и добавить модуль для быстрого управления ресурсами
* ~~Перенести функционал модуля routers в system~~
* Добавить datepicker - http://www.eyecon.ro/bootstrap-datepicker/
* Добавить colorpicker - http://www.eyecon.ro/bootstrap-colorpicker/

### Пробовать
* Чутка надо допилить замыкание контроллеров, необходимо добавить кеширование для анонимных функций внутри приложения, для виджетов это в обязательном порядке, для контроллеров "на подумать"
* Как будет работать Bluz под APC, интересует момент опущение комментариев кода