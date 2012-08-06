## Описание
Grid - просто табличка, с сортировкой, постраничной навигацией, фильтрами, поиском. Должен поддерживать следующие адаптеры:
* DbTable
* SQL Query
* Array

## Настройки

## Использование

Пока лишь предположение:
```
<?php
class MyGrid extended Grid {
    public function init() {
         $adapter = new Grid\Adapter\Table();
         $adapter->setTable(new Table());
         $this->setAdapter($adapter);
         $this->setAllowOrders('id', 'name', 'email')
    }
}

$grid = new MyGrid();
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