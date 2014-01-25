## Описание
Обертка для работы с `$_SESSION`, поддерживается так же адаптер `Array` для тестирования приложения

## Настройки
Сохранение на файловой системе
```php
    "session" => array(
        "store" => "session",
        "options" => array(
            "savepath" => PATH_DATA ."/sessions"
        )
    ),
```

Для хранения сессии в memcached используем соответствующие настройки в php.ini, не следует для этого использовать отдельный Store-велосипед.

Сохранение в памяти (для тестов)
```php
    "session" => array(
        "store" => "array"
    ),
```
## Использование
Код для контроллера
```php
$this->getSession()->test = 'Test: '.date("H:i:s");
echo $this->getSession()->test;
```

## Информация

Сессия не будет стартовать если не увидит у пользователя cookie соответствующую PHPSESID, или пока мы явно не внесём изменения в сессию пользователя.

Memcached имеет возможность повесить на него механизм сессии, для этого потребуется внести изменения в php.ini:

```ini
session.save_handler = memcached
session.save_path="server:port"
```

> Не путайте два расширения - [memcache](http://pecl.php.net/package/memcache) и [memcached](http://php.net/manual/en/book.memcached.php), у них и настройки разные:
> ``` 
> ; Memcache
> session.save_handler = memcache
> session.save_path = "tcp://localhost:11211"
> ; MemcacheD
> session.save_handler = memcached
> session.save_path = "localhost:11211"
> ```
> В системе используем memcached, так он живёт и здравствует, т.е. поддерживается и обновляется