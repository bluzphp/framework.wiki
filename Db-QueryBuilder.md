## Описание
Конструктор SQL запросов

## Настройка
Нет

## Использование

```
<?php
/* @var \Bluz\Db $db */
$builder = $db->queryBuilder();
$builder->select('u')
   ->from('User', 'u')
   ->where(['u.id' => 12])
   ->orderBy('u.name', 'ASC');
```

### Методы

* `orderBy($field, $order = 'ASC')` - устанавливает сортировку (перетирает предыдущую)
* `addOrderBy($field, $order = 'ASC')` - добавляет правило сортировки

* `limit($limit, $offset)` - `LIMIT 100 OFFSET 200`
* `setLimit($limit)`
* `setOffset($offset)`