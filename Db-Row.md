## Описание
Строка в таблице, аналогично принятому в ZFCore

## Использование
﻿Для корректной работы требует класс соответствующий класс Table

```
<?php
namespace Application\Users;
class Row extends \Bluz\Db\Row
{
   public function preInsert()
   {
       $this->created = gmdate('Y-m-d H:i:s');
   }
   public function preUpdate()
   {
       $this->updated = gmdate('Y-m-d H:i:s');
   }
}
 
$userRow = new \Application\Users\Row();
$userRow -> login = 'username';
$userRow -> save();
```

Можно вытащить связанный записи следующим образом:

```
<?php
$userRows = $db->fetchObjects('
    select
         users.*
        , g.name AS __groups_name
    from users
    left join groups g on users.group_id = g.id
', array(), '\Application\Users\Row');
 
foreach($userRows as $userRow)
    $groupRow = $userRow->getRelation('Groups');
```

Обратите внимание на SELECT, в нём можно увидеть конструкцию - g.name AS __groups_name, тут groups - имя связанного объекта Row и его атрибут.