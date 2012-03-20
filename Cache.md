## Описание
Требует PECL расширение memcached.

Данный класс лишь враппер для ленивой инициализации Memcached, ну и чтобы ничего не ломалось, даже если кеш пытаемся использовать без наличия серверов memcache

## Настройка
Указываем наши memcache сервера (host, port, weight):

```
<?php
"cache" => array(
    "cache" => true, // enable/disable cache
    "servers" => array(
         array("my.server.com", 11211, 1),
    ),
),
```

## Использование
Читаем документацию по Memcached