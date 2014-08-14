## Описание
CRUD - класс для реализации Create/Read/Update/Delete методов

## Настройки
Нет

## Использование

Реализация `\Bluz\Crud\AbstractCrud` с использованием `\Bluz\Db\Table`:

```php
namespace Application\Model;
class Crud extends \Bluz\Crud\Table
{
    
}
```

Данный `Crud` уже будет реализовывать следующие методы:

* createOne(array $data)
* readOne($primary)
* updateOne($primary, $data)
* deleteOne($primary)

Для проверки данных следует использовать пакет `Validator` совместно с `Db\Row`
