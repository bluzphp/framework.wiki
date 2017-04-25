## Описание
Пакет, который объединяет в себе следующие классы:
* `Http\CacheControl` - расширение для формирования заголовков для работы с механизмом кеширования

## Настройки
Нет

## Использование

### Http\CacheControl
> с версии 0.8.0

Для использования данного класса следует использовать соответствующий [Proxy](Proxy) - `HttpCacheControl`:
```php
use \Bluz\Proxy\HttpCacheControl;

HttpCacheControl::setPublic();
HttpCacheControl::setSharedMaxAge(3600);
HttpCacheControl::setLastModified(new \DateTime('2014-02-20 13:42:00'));
```

В результате выполнения данного скрипта в заголовки будет добавлена соответствующая запись:
```
Cache-Control: public, s-max-age=3600
Last-Modified: Wed, 20 Feb 2014 13:42:00 GMT
```