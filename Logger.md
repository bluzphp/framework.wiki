## Описание
Данный пакет реализует [PSR-3 Logger Interface](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md)

## Настройки
Или работает, или не очень:

```
<?php
"logger" => true, // or false
```

## Использование
В классах, которые используют [Trait Package](Trait-Package):

```
<?php
$this->debug('Message from class {a}', ['a'=>__CLASS__]);
```

Получение стека в Application:

```
<?php
if ($this->getLogger()) {
    echo $this->getLogger();
}
```