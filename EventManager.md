## Описание
Менеджер событий - ничего военного, но использовать следует с крайней осторожностью, т.к. поведение подобного рода очень непрозрачно!

## Настройки
нет

## Использование

Добавляем обработчик события `testevent`:
```php
$app->getEventManager()
    ->attach('testevent', function(Event $event){
    return $event->getTarget()*2;
})
    ->attach('testevent', function(Event $event){
    return $event->getTarget()*2;
});
```

Добавляем обработчик событий `event` и `event2` в пространстве `testspace`:
```php
$app->getEventManager()->attach('testspace:event', function(Event $event){
    return $event->getTarget()+4;
});
$app->getEventManager()->attach('testspace:event', function(Event $event){
    return $event->getTarget()+2;
});
 
$app->getEventManager()->attach('testspace:event2', function(Event $event){
    $event->setTarget($event->getTarget()+5);
    return false; // stop propagation
});
$app->getEventManager()->attach('testspace:event2', function(Event $event){
    echo "Never run";
});
$app->getEventManager()->attach('testspace', function(Event $event){
    return $event->getTarget()+1;
});
```

Инициируем события:
```php
$res1 = $app->getEventManager()->trigger('testevent', 1, array(1,2,3));        // 1*2*2 = 4
$res2 = $app->getEventManager()->trigger('testspace:event', 1, array(1,2,3));  // 1+1+4+2 = 8
$res3 = $app->getEventManager()->trigger('testspace:event2', 1, array(1,2,3)); // 1+1+5 = 7
```

## Системные события

* `log` - используем для профайлера
* `dispatch`
* `widget`
* `layout:header` - событие происходит при выводе заголовка `<head>` до закрытия тега, прописано в стандартном шаблоне skeleton'а
* `layout:content` - событие происходит перед выводом содержимого контента, позволяет фильтровать вывод, прописано в стандартном шаблоне skeleton'а
* `layout:footer` - событие происходит перед выводом закрывающего тега `<body>`, прописано в стандартном шаблоне skeleton'а

## Примеры
### Редирект на страницу логина

Отправляем всех не авторизированных пользователей на страницу логина, т.е. функционал сайта не доступен для гостя.

```php
$this->getEventManager()->attach('dispatch', function($event) {
    if (!$this->getAuth()->getIdentity()) {
       $this->redirectTo('users', 'login');
    }
});
```