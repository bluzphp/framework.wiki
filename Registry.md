## Описание
Реализация реестра, для "замены" глобальных переменных

## Настройки
Можно глобально занести некие данные из конфигурационного файла:
```php
// config file registry.php
return array(
    "foo" => "bar",
    "answer" => 42
)
```

## Использование
> с версии 0.6.0 изменился способ вызова - теперь только через [Proxy](Proxy)

Код для контроллера
```php
use \Bluz\Proxy\Registry;

// create key/value
Registry::set('key', 'value');
 
// get value from registry
echo Registry::get('key');
```