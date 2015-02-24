## Описание
Контроллер который класс, реализует RESTful сервис, требует реализованный [Crud](Crud) класс.

## Настройки
Нет

## Использование
Данный класс можно обернуть в анонимную функцию-контроллер:
```php
return 
/**
 * @accept JSON
 */
function() {
    $restController = new Controller\Rest();
    $restController->setCrud(Model\Crud::getInstance());
    return $restController();
};
```

Либо использовать как есть:
```php
$restController = new Controller\Rest();
$restController->setCrud(Model\Crud::getInstance());
return $restController;
```

Представление для данного контроллера не требуется, всё по умолчанию бегает в формате JSON.

Можно отдельно реализовать каждый метод (может потребоваться для разграничения прав доступа):

```php
return
/**
 * @accept JSON
 * @method POST
 * @return mixed
 */
function () {
    $restController = new Controller\Rest();
    $restController->setCrud(Test\Crud::getInstance());
    return $restController->methodPost();
};
```

## Описание RESTful
Краткий пересказ [поведения RESTful сервиса](http://anton.shevchuk.name/php/create-restful-api/).

Вызов любого метода может вернуть следующие коды ошибок:
```
401 Unauthorized - if authorization is required
403 Forbidden - if user don't have permissions
501 Not Implemented - if something not exists
```

Чтение данных:
```
GET    /module/rest/   -> 200 // return collection or
                       -> 206 // return part of collection
GET    /module/rest/?offset=10&limit=20   -> 206 // return part of collection
GET    /module/rest/id -> 200 // return one item or
                       -> 404 // not found
```

Так же есть обработчик заголовков:
```
GET    /module/rest/
Range: items=10-20
                       -> 206 // return part of collection
```

Создание данных:
```
POST   /module/rest/   -> 201 // item created or
                       -> 400 // bad request, validation error
POST   /module/rest/id -> 501 // error, not used in REST
```

Редактирование данных:
```
PATCH  /module/rest/
PUT    /module/rest/   -> 200 // all items was updated or
                       -> 207 // multi-status ?
PATCH  /module/rest/id
PUT    /module/rest/id -> 200 // item was updated or
                       -> 304 // item not modified or
                       -> 400 // bad request, validation error or
                       -> 404 // not found
```

Удаление данных:
```
DELETE /module/rest/   -> 204 // all items was deleted or
                       -> 207 // multi-status ?
DELETE /module/rest/id -> 204 // item was deleted
                       -> 404 // not found
```