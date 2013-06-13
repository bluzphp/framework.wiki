## Описание
Конструктор SQL запросов

## Настройка
Нет

## Использование

```
<?php
use \Bluz\Db\Query;
/* @var \Bluz\Db $db */
$builder = new Query\SelectBuilder();
$builder->select('u.*', 'g.name AS groupName'])     // SELECT u.*, g.name AS groupName
   ->from('users', 'u')                             // FROM users AS u
   ->join('group', 'g', 'g.id = u.id')              // LEFT JOIN group AS g ON g.id = u.id
   ->where('u.status = ?', 'active')                // u.status = 'active'
   ->andWhere('u.address IS NULL')                  // AND u.address IS NULL
   ->andWhere('u.role IN (`user`, `moderator`)');   // AND u.role IN ('user', 'moderator')
   ->andWhere(
       $this->or(['g.id = ?', 1], ['g.id = ?', 2, \PDO::TYPE_INTEGER])
   );                                               // AND (g.id = 1 OR g.id = 2)
   ->andWhere('u.name LIKE (?)', 'A%');             // AND u.name LIKE 'A%'
   ->orderBy('u.name', 'ASC');                      // ORDER BY u.name ASC
```

```
       | select | insert | update | delete
select |   x    |        |        |
insert |        |    x   |        | 
update |        |        |    x   | 
delete |        |        |        |    x
from   |   x    |        |    ?   |    x
join   |   x    |        |    ?   |    ?
where  |   x    |        |    x   |    x
group  |   x    |        |        |
having |   x    |        |        |
order  |   x    |        |    x   |    x
limit  |   x    |        |    x   |    x
set    |        |    x   |    x   | 
```


### Методы

* `from($table, $alias)` - общий метод для `SELECT`

* `where($rule [,$rule [, $rule ... ]])` - устанавливает параметры `WHERE`
* `andWhere($rule [,$rule [, $rule ... ]])` - добавляет условие через `AND`
* `orWhere($rule [,$rule [, $rule ... ]])` - добавляет условие через `OR`

* `orderBy($field, $order = 'ASC')` - устанавливает сортировку (перетирает предыдущую)
* `addOrderBy($field, $order = 'ASC')` - добавляет правило сортировки

* `limit($limit, $offset)` - обёртка для формирования `LIMIT 100 OFFSET 200`
* `setLimit($limit)`

* `getSql()`
* `__toString()`

#### SelectBuilder

* `select($field [, $field[, $field ...]])`

* `join($table, $alias, $condition)`
* `leftJoin($table, $alias, $condition)`
* `rightJoin($table, $alias, $condition)`
* `innerJoin($table, $alias, $condition)`

* `groupBy($field)` - устанавливает группировку (перетирает предыдущую)
* `addGroupBy($field)` - добавляет группировку

* `havingBy($rile, $params = [])`
* `andHavingBy($rile, $params = [])`
* `orHavingBy($rile, $params = [])`

* `setOffset($offset)`
* `setPage($page)`

#### InsertBuilder
* `insert($table)`
* `set($key, $value)`

#### UpdateBuilder
* `update($table)`
* `set($key, $value)`

#### DeleteBuilder
* `delete()`