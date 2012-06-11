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
    protected $select = "
    select
          users.*
        , g.name AS __groups_name
    from users
    left join groups g on users.group_id = g.id
 
";
```
