## Описание
Grid - просто табличка, с сортировкой, постраничной навигацией, фильтрами, поиском. Должен поддерживать следующие адаптеры:
* DbTable
* SQL Query
* Array

## Настройки

## Использование

Про построение URL:

```
// example of request url
http://domain.com/pages/grid/
http://domain.com/pages/grid/page/2/
http://domain.com/pages/grid/page/2/order-alias/desc/
http://domain.com/pages/grid/page/2/order-created/desc/order-alias/asc/

// with prefix for support more than one grid on page
http://domain.com/users/grid/users-page/2/users-order-created/desc/
http://domain.com/users/grid/users-page/2/users-filter-status/active/

// hash support
http://domain.com/pages/grid/#/page/2/order-created/desc/order-alias/asc/
```

Пока лишь предположение:
```
<?php
class MyGrid extended Grid {
    public function init() {
         // Table
         $adapter = new Grid\Adapter\Table();
         $adapter->setSource(new Users\Table());
         // SQL
         $adapter = new Grid\Adapter\Sql();
         $adapter->setSource("SELECT * FROM users");
         // Array
         $adapter = new Grid\Adapter\Array();
         $adapter->setSource([['id'=>1, 'name'=>'Foo', 'email'=>'a@bc.com', 'status'=>'active'],
                              ['id'=>2, 'name'=>'Bar', 'email'=>'d@ef.com', 'status'=>'active']]);
         
         $this->setAdapter($adapter);

         // or autodetect source type
         $this->setSource("SELECT * FROM users");
         
         $this->setAllowOrders('id', 'name', 'email');
         $this->setAllowFilters('status');
    }
}
```

```
<?php 
return
function () use ($view) {
    $view->grid = new MyGrid();
}
```

Предположение о view

```
<?=$grid->filtersInput()?>
<?=$grid->searchInput()?>
<table>
  <thead>
     <tr>
       <th><a href="<?=$grid->urlForOrder('login')?>">Login</a></th>
       <th><a href="<?=$grid->urlForOrder('email')?>">Email</a></th>
       <th>Status</th>
     </tr>
     <tr>
       <th><?=$grid->columnFilter('login')?></th>
       <th><?=$grid->columnFilter('email')?></th>
       <th><?=$grid->columnFilter('status', ['active','blocked'])?></th>
     </tr>
  </thead>
  <tbody>
     <?php foreach($grid->data() as $row): ?>
     <tr>
       <td><?=$row->login?></td>
       <td><?=$row->email?></td>
     </tr>
     <?php endforeach;?>
  </tbody>
  <tfoot>
     <tr>
       <td colspan="2">
         <?=$grid->pagination()?>

         <?=$grid->totalRows()?>
         <?=$grid->totalPages()?>
       </td>
     </tr>
  </tfoot>
</table>
```