## Описание
Реализация реестра, для "замены" глобальных переменных

## Настройки
Можно глобально занести некие данные из конфигурационного файла:
```
<?php
"registry" => array(
    "foo" => "bar",
    "answer" => 42
)
```

## Использование
Код для контроллера
```
<?php
// create key/value
$this->getRegistry()->key = value;
 
// get value from registry
echo $this->getRegistry()->key;
```