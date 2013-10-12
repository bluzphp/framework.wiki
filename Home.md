## Описание
Bluz фреймворк предназначен для проектов средней сложности, для которых использование тяжеловесных собратьев не рационально, а микрофреймворки не предоставляют всего необходимого.

Основной конкурент для нас это Yii, при этом Bluz чуток проще, чуток быстрее, и чуток современней. Но Bluz менее известен, но мы работаем над этим, да и пока Yii2 ещё толком не готов, мы уже свой запилили фреймворк пока его ждали...

## Компоненты

Отдельно выделю [Application](wiki/Application), как связующее звено для всех остальных компонентов:

* [Acl](wiki/Acl)
* [Auth](wiki/Auth)
* [Cache](wiki/Cache)
* [Config] (wiki/Config) - работаем лишь с массивом, как самым быстрым вариантом
* [Controller] (wiki/Controller)
 * [Crud] (wiki/Controller-Crud)
 * [Rest] (wiki/Controller-Rest)
* [Crud](wiki/Crud)
 * [Crud Table](wiki/Crud-Table)
* [Db](wiki/Db) - обёртка над PDO
 * [Db Row](wiki/Db-Row)
 * [Db Table](wiki/Db-Table)
 * [Db Query](wiki/Db-Query) - конструкторы SQL запросов уже становятся нормой для всех фреймворков
* [Debug](wiki/Debug)
* [Grid](wiki/Grid)
* [EventManager](wiki/EventManager)
* [Layout](wiki/Layout)
* [Logger](wiki/Logger)
* [Mailer](wiki/Mailer)
* [Messages](wiki/Messages)
* [Nil](wiki/Nil)
* [Registry](wiki/Registry)
* [Request](wiki/Request)
* [Router](wiki/Router)
* [Session](wiki/Session)
* [Translator](wiki/Translator)
* [View](wiki/View)

## Traits

* [Helper](wiki/Trait-Helper)
* [Package](wiki/Trait-Package)
* [Singleton](wiki/Trait-Singleton)

## Стандарты кодирования

https://github.com/php-fig/fig-standards/tree/master/accepted

## TODO TBD

* [Auth](wiki/Auth) адаптеры - расширить функционал, добавить возможность использование сторонней авторизации аля через социалки, дополнительное требование - привязка нескольких средств авторизации к одному юзеру
* [Db](wiki/Db) - таки местами не очень удобен, надо бы продумать более тщательный подход
* Надо бы привести работу с БД к одному формату (это касается [Db](wiki/Db) и [Db Table](wiki/Db-Table)), возможно по аналогии с finder в Yii2
* Db Migration - нужен, скорей всего на чём-то типа http://phinx.org/
* [Filter](wiki/Filter) - фильтрация входных данных и данных попадающих во View
* [EventManager](wiki/EventManager)- просмотреть где и какие события бросать, или остановиться на текущих
* Есть пересечение между помощниками [Layout](wiki/Layout) и [View](wiki/View), надо бы их разрулить

## FAQ

* Существование файла `_loader.php` идёт в разрез с концепцией автоподгрузки из PSR-0
> Считайте это кэшем для загрузчика, этот кэш даёт выигрыш в пару процентов

* Функции на уровне фреймворка - вы гоните
> Те кто писал PHP первые начали

* Ваш фреймворк - это какой-то антипатерн
> Никто не идеален, но мы этого и не стесняемся

* Что насчёт консольного использования?
> Примеры в статье [CLI](wiki/CLI)

* Работает ли Bluz с APC (интересует момент о логике в комментариях)
> Работает

* Работает ли Bluz c Zend Optimizer
> Должен при правильной настройке