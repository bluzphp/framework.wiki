## Описание
Данный пакет реализует [PSR-3 Logger Interface](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md)

## Настройки
Или работает, или не очень:

```
<?php
"logger" => true, // or false
```

## Использование

Из контроллера:
```
<?php
$this->getLogger()->debug('Message from class {a}', ['a'=>__CLASS__]);
```