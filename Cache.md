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
Читаем документацию по [Memcached][1], ну а так есть небольшой довесок в виде функции getData:

```
<?php
/**
 * Get data from cache
 * otherwise call callback function
 *
 * @param string   $key
 * @param \closure $callback
 * @param int      $ttl
 * @throws \Bluz\Exception
 * @return mixed
 */
$userRow = $cache->getData('UserID:'.$id, function() use ($id) {
     return Users\Table::getInstance()->findRow($id);
}, 30);
```

[1]: http://php.net/manual/en/book.memcached.php