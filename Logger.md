## Описание
Данный пакет реализует [PSR-3 Logger Interface](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md)

## Настройки
Или работает, или не очень:

```php
"logger" => true, // or false
```

## Использование
> с версии 0.6.0 изменился способ вызова - теперь только через [Proxy](Proxy)

Из контроллера:
```php
Logger::debug('Message from class {a}', ['a'=>__CLASS__]);
```

При добавлении сообщения в `Logger`, идёт сохранение сообщения во внутренний реестр, сохранением логов в файл данный пакет не занимается, это делается на уровне приложения