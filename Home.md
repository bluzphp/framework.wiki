## Описание

## Компоненты

Отдельно выделю [Application](wiki/Application), как связующее звено для всех остальных компонентов:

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
* [Logger](wiki/Logger)
* [Messages](wiki/Messages)
* [Nil](wiki/Nil)
* [Registry](wiki/Registry)
* [Request](wiki/Request)
* [Router](wiki/Router)
* [Session](wiki/Session)
* [Translate](wiki/Translate)
* [View](wiki/View)

## Traits

* [Helper](wiki/Trait-Helper)
* [Package](wiki/Trait-Package)
* [Singleton](wiki/Trait-Singleton)

## Стандарты кодирования

https://github.com/php-fig/fig-standards/tree/master/accepted

## TODO TBD

* [Auth](wiki/Auth) адаптеры - расширить функционал, добавить возможность использование сторонней авторизации аля через социалки, дополнительное требование - привязка нескольких средств авторизации к одному юзеру
* [Crud](wiki/Crud) - должен быть действительно удобным, правильный CRUD экономит уйму времени
* [Grid](wiki/Grid) - тесная интеграция с CRUD
* Продумать [Translate](wiki/Translate)- интерфейс думаю переводить gettext'ом, контент пока не трогаем.
* [EventManager](wiki/EventManager)- просмотреть где и какие события бросать, или остановиться на текущих
* Чутка надо допилить замыкание контроллеров, необходимо добавить кеширование для анонимных функций внутри приложения, для виджетов это в обязательном порядке, для контроллеров "на подумать"
* Как будет работать Bluz под APC, интересует момент опущение комментариев кода - **работает**
* Надо бы в пакете [Messages](wiki/Messages) изменить логику для хранения сообщений не в сессии, а в куках при организации редиректов (проверить, работать хоть будет)

## FAQ

* Существование файла `_loader.php` идёт в разрез с концепцией автоподгрузки из PSR-0
> Считайте это кэшем для загрузчика, этот кэш даёт выигрыш в пару процентов

* Функции на уровне фреймворка - вы гоните
> Те кто писал PHP первые начали

* Ваш фреймворк - это какой-то антипатерн
> Никто не идеален, но мы этого и не стесняемся