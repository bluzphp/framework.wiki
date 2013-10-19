## Описание
CRUD - класс для реализации Create/Read/Update/Delete методов поверх коллекции

## Настройки
Нет

## Использование

Создаём класс который наследует `\Bluz\Crud\AbstractCrud`, класс хоть и абстрактный, но не требует реализацию каких-либо методов, разработчик сам решает какие именно методы ему необходимы для реализации логики:

```
<?php
namespace Application\Model;
class Crud extends \Bluz\Crud\AbstractCrud
{
    
}
```

Данный `Crud` будет выполнять функцию заглушки, которая на запросы через [Crud](Controller-Crud) или [Rest](Controller-Rest) будет всегда отвечать ошибкой `501 Not Implemented`.