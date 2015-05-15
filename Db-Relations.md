## Описание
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

## TODO TBD
Предложение по реализации связей на уровне таблиц. Есть следующая структура БД:

```
| users |  | posts  |  | posts_tags |  | tags |
| id    |  | id     |  | postId     |  | id   |
| name  |  | title  |  | tagId      |  | name |
           | userId |
```

Структура хранения связей:
```php
// high level links
array(
    'users' => ['posts'],
    'posts' => ['users', 'posts_tags', 'tags'],
);
// low level links
array(
    'users:posts' => ['id' => 'userId'],
    'posts:users' => ['userId' => 'id'],
    'posts:posts_tags' => ['id' => 'postId'],
    'tags:posts_tags' => ['id' => 'tagId'],
    'posts:tags' => ['posts:posts_tags', 'tags:posts_tags'],
)
```

Пример вытягивание связи `posts:tags`:
```php
$tags = $post->getRelation('tags');
// inside
$relation = 'posts:tags';
if (array_key_exists($relation, Table::$relations)) { };

if (sizeof(Table::$relations[$relation]) > 1) {
    // many to many
    foreach (Table::$relations[$relation] as $relationLink) {
    // ... build query
    }
} elseif (sizeof(Table::$relations[$relation]) == 1) {
    // many to one
    // ... build query
}

```


Инициализация связей в конкретных сущностях таблиц:
```php
namespace Application\Users;
/**
 * @property $id
 * @property $name
 */
class Row extends \Bluz\Db\Row {
}
class Table extends \Bluz\Db\Table {
    protected $table = 'users';  // can retrieve from NS
    protected $primary = ['id']; // can retrieve from DB info
}

namespace Application\Posts;
/**
 * @property $id
 * @property $title
 * @property $userId
 */
class Row extends \Bluz\Db\Row {
    /* can be "magic" */
    public function getUser() {
        return $this->getRelation('users');
    }

    /* can be "magic" */
    public function getTags() {
        return $this->getRelation('tags');
    }
}
class Table extends \Bluz\Db\Table {
    /* manyToOne */
    public function init()
    {
        // to another table
        // field, table => foreighKey
        $this->toOne('userId', ['users' => 'id']);

        // many to many over third table
        // field, table => foreighKey, table => foreignKey, table => foreighKey
        $this->toMany('id', ['posts_tags' => 'postId'], ['posts_tags' => 'tagId'], ['tags' => 'id']);
    }
}

namespace Application\Tags;
/**
 * @property $id
 * @property $name
 */
class Row extends \Bluz\Db\Row {
}
class Table extends \Bluz\Db\Table {
    /* manyToOne */
    public function init()
    {
        $this->toMany('id', ['posts_tags' => 'tagId'], ['posts_tags' => 'postId'], ['posts' => 'id']);
    }
}
```