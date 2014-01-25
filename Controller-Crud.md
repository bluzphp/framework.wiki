## Описание
Контроллер который класс, реализует CRUD - Create/Read/Update/Delete наших сущностей, требует реализованный [Crud](Crud) класс.

Поведение CRUD контроллера можно описать следующей схемой:
```
GET    <has PK> -Y-> <it is> -N-> [error]
           |             |
           N             Y
           |             |
      [create form]   [edit form]

POST   <create> -Y-> [success]
           |
           N
           |
      [create form]
      [error stack]

PUT     <save> -Y-> [success]
           |
           N
           |
       [edit form]
      [error stack]

DELETE  <it is> -N-> [error]
           |
           Y
           |
       [success]
```

## Настройки
Нет

## Использование

Данный класс можно обернуть в анонимную функцию-контроллер:
```php
return function() {
    $crudController = new Controller\Crud();
    $crudController->setCrud(Model\Crud::getInstance());
    return $crudController();
};
```

Либо использовать как есть:
```php
$crudController = new Controller\Crud();
$crudController->setCrud(Model\Crud::getInstance());
return $crudController;
```

Для данного контроллера следует реализовать один шаблон, который должен представлять из себя форму создания/редактирования элемента:

```php
<?php $uid = uniqid('form_'); ?>

<form id="<?=$uid?>" action="<?=$this->url('test', 'crud')?>" class="form-horizontal ajax" method="post">
    <input type="hidden" name="_method" value="<?=$method?>"/>
    <input type="hidden" name="id" value="<?=$row->id?>"/>
    <div class="modal">
        <div class="modal-header">
            <button type="button" class="close" data-dismiss="modal">&times;</button>
            <h3>Test Table</h3>
        </div>
        <div class="modal-body">
            <div class="control-group">
                <label class="control-label" for="name"><?=$this->__('Name')?></label>
                <div class="controls">
                    <input type="text" class="input-xlarge" id="name" name="name" value="<?=($row->name)?>" />
                </div>
            </div>
        </div>
        <div class="modal-footer">
            <button type="submit" class="btn btn-primary"><?=$this->__('Save')?></button>
            <a href="#" class="btn" data-dismiss="modal"><?=$this->__('Close')?></a>
        </div>
    </div>

</form>
```

Теперь можно создавать кнопки для редактирования и удаления сущностей на любой странице:

```html
<!-- create button -->
<a href="<?=$this->url('test', 'crud')?>" class="btn dialog" data-ajax-method="get">Create</a>

<!-- edit button -->
<a href="<?=$this->url('test', 'crud', ['id'=>123]);?>" class="btn dialog" data-ajax-method="get">Edit</a>

<!-- delete button -->
<a href="<?=$this->url('test', 'crud', ['id'=>123]);?>" class="confirm btn btn-danger ajax" data-ajax-method="delete">Delete</a>
```

> Для CRUD контроллера лучше всего описать привилегию `Management` и проверять её посредством функционала заложенного в помощнике `url()`