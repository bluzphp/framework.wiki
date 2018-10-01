## Описание
Bluz фреймворк предназначен для проектов средней сложности, для которых использование тяжеловесных собратьев не рационально, а микрофреймворки не предоставляют всего необходимого.

Основной конкурент для нас это Yii, при этом Bluz чуток проще, чуток быстрее, и чуток современней. Но Bluz менее известен, но мы работаем над этим, да и пока Yii2 ещё был в стадии закрытой alpha версии, мы уже успели запилить свой фреймворк пока его ждали...

## Компоненты

Отдельно выделю [Application](wiki/Application), как связующее звено для всех остальных компонентов:

* [Acl](wiki/Acl)
* [Auth](wiki/Auth)
* [Cache](wiki/Cache) - кеширование, поддерживает несколько различных адаптеров
* Common
  - [Collection](Collection)  
  - [Exception](wiki/Exception)
* [Config](wiki/Config) - работаем лишь с массивом, как самым быстрым вариантом
* [Controller](wiki/Controller)
  - [Crud](wiki/Controller-Crud)
  - [Rest](wiki/Controller-Rest)
* [Crud](wiki/Crud)
  - [Crud Table](wiki/Crud-Table)
* [Db](wiki/Db) - обёртка над PDO
  - [Db Row](wiki/Db-Row)
  - [Db Table](wiki/Db-Table)
  - [Db Query](wiki/Db-Query) - конструкторы SQL запросов
* [Debug](wiki/Debug)
* [Grid](wiki/Grid)
* [Http](wiki/Http)
* [EventManager](wiki/EventManager) - события и менеджер событий
* [Layout](wiki/Layout) - реализация 2-layer шаблонизатора
* [Logger](wiki/Logger)
* [Mailer](wiki/Mailer)
* [Messages](wiki/Messages)
* [Nil](wiki/Nil)
* [Proxy](wiki/Proxy)
* [Registry](wiki/Registry)
* [Request](wiki/Request)
* [Response](wiki/Response)
* [Router](wiki/Router)
* [Session](wiki/Session) - обёртка для работы с сессиями
* [Translator](wiki/Translator) - обёртка над gettext
* [Validator](wiki/Validator) - пакет для проверки входных данных
* [View](wiki/View) - простой шаблонизатор с нативным синтаксисом

## Traits

О примесях, и их использованию в фреймворке посвящена моя статья [Примеси в PHP (trait)](http://anton.shevchuk.name/php/php-traits/)
* [Container](wiki/Trait-Container)
* [Helper](wiki/Trait-Helper)
* [Options](wiki/Trait-Options)
* [Singleton](wiki/Trait-Singleton)

## Стандарты кодирования

https://github.com/php-fig/fig-standards/tree/master/accepted

## TODO TBD

С планами на будущее можно ознакомиться на странице [Roadmap](wiki/roadmap)

## FAQ

* Существование файла `_loader.php` идёт в разрез с концепцией автоподгрузки из PSR-0
> Считайте это кэшем для загрузчика, этот кэш даёт выигрыш в пару процентов

* Функции на уровне фреймворка - вы гоните
> Те кто писал PHP первые начали, да и нет в этом ничего такого - посмотрите на Laravel

* Ваш фреймворк - это какой-то антипатерн
> Никто не идеален, но мы этого и не отрицаем

* Что насчёт консольного использования?
> Смотрите утилиту [bluzman](https://github.com/bluzphp/bluzman)

* Работает ли Bluz с APC (интересует момент о логике в комментариях)
> Работает

* Работает ли Bluz c Zend Optimizer
> Должен при правильной настройке, за это отвечают параметры `opcache.save_comments` и `opcache.load_comments` - они должны быть включены (по умолчанию так и есть)