## Описание
Аналогично Zend_Db_Table, связи не поддерживаются

## Использование
Из обязательного - статический instance, имя таблицы и первичные ключи

```
<?php
namespace Application\Users;
class Table extends \Bluz\Db\Table
{
    /**
     * @var Table
     */
    static $instance;
 
    /**
     * Table
     *
     * @var string
     */
    protected $table = 'users';
 
    /**
     * Primary key(s)
     * @var array
     */
    protected $primary = array('id');
 
}
```

По умолчанию, запрос к БД для вытаскивания сущностей имеет следующий вид:

```
SELECT * FROM $this->table
```

Его можно изменить переопределив select:

```
<?php
class Table extends \Bluz\Db\Table
{
    protected $select = "
    select
          users.*
        , g.name AS __groups_name
    from users
    left join groups g on users.group_id = g.id 
";
}
```

### Поиск по primary key

Поиск по primary key осуществляется посредством метода `find()`:
```
<?php
use Application\Users;
$users = Users\Table::getInstance()->find(123);
$users = Users\Table::getInstance()->find(123, 234, 345);
```

Для составных ключей следует использовать массивы:
```
<?php
use Application\Users;
$users = Users\Table::getInstance()->find([123, 'abc']);
$users = Users\Table::getInstance()->find([123, 'abc'], [234, 'def'], [345, 'ghi']);
```

Данный метод всегда возвращает [Rowset](/AntonShevchuk/Bluz/wiki/Db-Rowset), для поиска единственной [Row](/AntonShevchuk/Bluz/wiki/Db-Row) следует использовать метод `findRow`

```
<?php
use Application\Users;
/**
 * @var Users\Row $user
 */
$user = Users\Table::getInstance()->findRow(123);
// compound primary key
$user = Users\Table::getInstance()->findRow([123,'abc']);
```

### Поиск по условию

В довесок к методам `find()` и `findRow()` есть методы `findWhere()` и `findRowWhere()`:

```
<?php
// WHERE alias = 'foo'
$table->findWhere(['alias'=>'foo']);
// WHERE alias = 'foo' OR 'alias' = 'bar'
$table->findWhere(['alias'=>'foo'], ['alias'=>'bar']);
// WHERE (alias = 'foo' AND userId = 2) OR ('alias' = 'bar' AND userId = 4)
$table->findWhere(['alias'=>'foo', 'userId'=> 2], ['alias'=>'foo', 'userId'=>4]);
// WHERE alias LIKE ('some%')
$table->findWhere(['alias LIKE'=>'some%']);
```