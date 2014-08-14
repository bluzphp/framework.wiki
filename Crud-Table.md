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

Для проверки данных следует использовать пакет `Validator` совместно с `Db\Row` - подробнее в разделе [Валидация](Db-Row#%D0%92%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D1%8F)
