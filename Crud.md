## Описание
CRUD - create/update/delete наших сущностей, должен быть удобным в настройке, возможно стоит привлечь сторонние компоненты, типа Zend\Form2, если он конечно написан. Должна быть продумана интеграция с Grid пакетом

```
GET    <has PK> -Y-> <it is> -N-> [error]
           |             |
           N             Y
           V             V
      [create form]   [edit form]

POST   <create> -Y-> [success]
           |
           N
           V
      [create form]
      [error stack]

PUT     <save> -Y-> [success]
           |
           N
           V
       [edit form]
      [error stack]

DELETE  <it is> -N-> [error]
           |
           Y
           V
       [success]
```

## Настройки

## Использование

Предположение о использовании:

```
<?php 
class MyCrud extends \Bluz\Crud {

  protected $data;
  protected $errors;

  function processRequest(\Bluz\Request $request)
  {
    // get data from request
    $this->data = $request->getParam('data');

    // switch by method
    switch ($request->method) {
      case 'post':
        $this->create();
        break;
      case 'put':
        $this->update();
        break;
      case 'delete':
        $this->delete();
        break;
      case 'get':
      default:
        $this->get();
        break;
    }

  }

  function validate()
  {
    // validate entity
    // ...
    if (sizeof($this->errors)) {
      throw new \Bluz\Crud\ValidateException('Validation error, please check errors stack');
    }
  }

  function get()
  {
     $primary = array_flip($this->getTable()->getPrimaryKey());

     $array = array_intersect_key($this->toArray(), $primary);
     $row = $this->getTable()->find($array);
     return $row;
  }

  function create()
  {
     $this->validate();
     $row = $this->createRow();
     $row->setFromArray($this->data);
     return $row->save();
  }

  function update()
  {
     $this->validate();
     $primary = array_flip($this->getTable()->getPrimaryKey());

     $array = array_intersect_key($this->toArray(), $primary);
     $row = $this->getTable()->find($array);
     
     $row->setFromArray($this->data);
     return $row->save();
  }

  function delete()
  {
     $this->validate();
     $primary = array_flip($this->getTable()->getPrimaryKey());

     $array = array_intersect_key($this->toArray(), $primary);
     $row = $this->getTable()->find($array);     
     return $row->delete();
  }
}
```

Код контроллера будет элементарен:

```
<?php
return 
function () use ($request, $view) {
  $crud = new MyCrud();
  try {
    // automatic process request
    $result = $crud->processRequest($request);
    if (is_object($result)) {
      // return get request
      $view->result = $result;
      // display create/edit form or plain view
      
    } elseif ($view->result) {
      $this->getMessages()->addSuccess("All Ok");
      $this->reload();
    } else {
      throw new Exception("Internal server error", 503);
    }
  } catch (Exception $e) {
    $this->getMessages()->addError("Please fix all errors");
    $view->errors = $crud->getErrors();
  }
}
```