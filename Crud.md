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

Создаём класс который наследует `\Bluz\Crud\Crud`, и реализует метод `validate()`:

```
<?php
namespace Application\Test;
class Crud extends \Bluz\Crud\Crud
{
    /**
     * @throws \Bluz\Crud\ValidationException
     */
    public function validate()
    {
        // name validator
        $name = $this->getData('name');
        if (empty($name)) {
            $this->addError('name', 'Name can\'t be empty');
        } elseif (!preg_match('/^[a-zA-Z .-]+$/i', $name)) {
            $this->addError('name', 'Name should contains only Latin characters');
        }

        // validate entity
        // ...
        if (sizeof($this->errors)) {
            throw new \Bluz\Crud\ValidationException('Validation error, please check errors stack');
        }
    }
}
```

Код контроллера будет разруливать схему из описания:

```
<?php
return 
function () use ($request, $view) {
    /**
     * @var Bluz\Application $this
     */
    $this->useJson(true);
    $crud = new Test\Crud();
    return $crud->processController();
}
```

Шаблон должен представлять из себя форму создания/редактирования элемента:

```
<?php $uid = uniqid('form_'); ?>

<script>
    function validateForm (data) {
        $('#<?=$uid?>').find('.control-group').removeClass('error');
        $('#<?=$uid?>').find('.help-inline.error').remove();
        if (data.errors) {
            $.each(data.errors, function(field, messages) {
                $('#<?=$uid?>').find('.control-group:has(#'+field+')').addClass('error');
                $.each(messages, function(i, msg){
                    $('#'+field).parent('.controls') // <div class="controls">..</div>
                        .append('<span class="help-inline error">'+msg+'</span>');
                });
            });
        }

    }
</script>

<form id="<?=$uid?>" action="<?=$this->url('test', 'crud')?>" class="form-horizontal ajax" method="<?=$method?>">
    <input type="hidden" name="data[id]" value="<?=$row->id?>"/>
    <div class="modal">
        <div class="modal-header">
            <button type="button" class="close" data-dismiss="modal">&times;</button>
            <h3>Test Table</h3>
        </div>
        <div class="modal-body">
            <div class="control-group">
                <label class="control-label" for="name"><?=$this->__('Name')?></label>
                <div class="controls">
                    <input type="text" class="input-xlarge" id="name" name="data[name]" value="<?=($row->name)?>" />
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

Теперь можно создавать кнопки для редактирования и удаления сущностей:

```
<!-- create button -->
<a href="<?=$this->url('test', 'crud')?>" class="btn dialog" data-ajax-method="get">Create</a>

<!-- edit button -->
<a href="<?=$this->url('test', 'crud', ['data' => ['id' => 123]]);?>" class="btn dialog" data-ajax-method="get">Edit</a>

<!-- delete button -->
<a href="<?=$this->url('test', 'crud', ['data' => ['id' => 123]]);?>" class="confirm btn btn-danger ajax" data-ajax-method="delete">Delete</a>
```