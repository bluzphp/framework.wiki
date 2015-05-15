## Описание
> с версии 1.0.0

Статический класс, хранящий описания связей в БД

## Использование
При инициализации любого `Db\Table` класса в классе `Relations` добавляется запись о привязки модели к классу:

```php
Db\Relations::$relations[
    'Model' => '\Applications\Model\Table',
    'Users' => '\Applications\Users\Table'
];
```
### _Один-к-одному_ или _один-ко-многим_
Далее необходимо инициировать связи в классе `Table` который вы будете использовать:

```php
namespace Application\Pages;

use \Bluz\Db\Relations;

class Table extends \Bluz\Db\Table
{
    public function init() {
        // one to many relation
        $this->linkTo('userId', 'Users', 'id');
    }
}
```

Всё, можно использовать:

```php
namespace Application;

/* @var Pages\Row */
$page = Pages\Table::findRow($id);
$user = $page->getRelation('Users');

// page owner login
echo $user->login;

$pages = $user->getRelations('Pages');

// pages of user
echo sizeof($pages);
```
### _Многое-ко-многим_
Для организации связи _многое-ко-многим_ потребуется третья связующая таблица, приведу пример:

```
| users   |  | roles   |  | users_roles |
| - id    |  | - id    |  | - userId    |
| - name  |  | - role  |  | - roleId    |
```
Теперь необходимо описать правильно связи. Первое - необходимо в таблице описывающей таблицу связей добавить две связи _один-ко-многим_:

```php
namespace Application\UsersRoles;
class Table extends \Bluz\Db\Table
{
    public function init()
    {
        $this->linkTo('userId', 'Users', 'id');
        $this->linkTo('roleId', 'Roles', 'id');
    }
}
```

Теперь в каждой из необходимых нам таблиц необходимо прописать связь _многое-ко-многим_:

```php
namespace Application\Users;
class Table extends \Bluz\Db\Table
{
    public function init()
    {
        $this->linkTo('id', 'UsersRoles', 'userId');
        $this->linkToMany('Roles', 'UsersRoles');
    }
}
```