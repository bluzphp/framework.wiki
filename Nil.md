## Описание

Класс-заглушка для отключенных компонентов

## Настройки

Нет

## Использование

```
<?php

$someObject = new Nil();
$someObject->anyMethod(); // null

$someObject->anyProperty; // null

$someObject->anyProperty = "test";
$someObject->anyProperty; // null
```
