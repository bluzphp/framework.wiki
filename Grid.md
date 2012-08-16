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
         $this->setAllowOrders('id', 'name', 'email');
         $this->setAllowFilters('status');
    }
}

$grid = new MyGrid();
// automatic process request
$grid->processRequest($request);
// manual processing
$grid
     // setup orders
     ->addOrder('id', Grid::ORDER_ASC)
     // or replace all orders
     ->setOrders(['id'=>Grid::ORDER_ASC, 'name'=>Grid::ORDER_DESC])

     // filters
     ->addFilter('status', 'active', Grid::EQUAL)
     ->addFilter('role', USER, Grid::GT)
     ->addFilter('added', gmdate('Y-m-d H:i:s'), Grid::LT)

     // search
     ->setSearch('name', 'Admin')

     // pager
     ->setPage(2)

```

Предположение о view

```
<?=$grid->getFiltersInput()?>
<?=$grid->getSearchInput()?>
<table>
  <thead>
     <tr>
       <th><?=$grid->getColumnOrder('login')?></th>
       <th><?=$grid->getColumnOrder('email')?></th>
       <th>Status</th>
     </tr>
     <tr>
       <th><?=$grid->getColumnFilter('login')?></th>
       <th><?=$grid->getColumnFilter('email')?></th>
       <th><?=$grid->getColumnFilter('status', ['active','blocked'])?></th>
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