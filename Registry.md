## Описание
Реализация реестра, для "замены" глобальных переменных

## Настройки
Нет

## Использование
Код для контроллера
```
<?php
// create key/value
$this->getRegistry()->key = value;
 
// get value from registry
echo $this->getRegistry()->key;
```