## Описание
Буковка C из MVC

## Настройки
Нет

## Использование
Простой контроллер
Для создания своего контроллера (понятие action нет в Bluz) необходимо создать файл с анонимной функцией в директории модуля: 

```
<?php
// application/modules/%module%/%controller%.php
// return!!!
return
function () {
 
};
```

Теперь создадим view: 

```
<!-- application/modules/%module%/views/%controller%.phtml -->
<h2>Hello!</h2>
```

Всё - URL должен ожить `/%module%/%controller%/`

## Обработка входных параметров

Магия - мы можем получать параметры запросов как входящие параметры функции-контроллера:

```
<?php
return
function ($id, $text) {
    echo $id;
    echo $text;
};
```
Так же можем явно указать тип входных параметров используя PHPDoc:

```
<?php
return
/**
 * @param integer $id
 * @param string $text
 */
function ($id, $text) {
    // integer
    echo $id;
    // string
    echo $text;
};
```

## Использование bootstrap.php

Отдельно стоит упомянуть о возможности создания анонимной функции, которой смогут воспользоваться все контроллеры внутри модуля, для этого лишь стоит создать оную в файле `bootstrap.php` в директории модуля:

```
<?php
return
/**
 * @return \closure
 */
function($a) {
    /* @var Bluz\Application $this */
    return $a*2;
}; 
```

А затем &laquo;замкнуть&raquo; её внутри контроллера
```
<?php
return
function() use ($bootstrap, $view) {
    $view->result = $bootstrap(2);
};
```

Одно из возможных применений данной функции - манипуляции над Layout'ом:
```
<?php
return
function ()  {
    $this->getLayout()->title("Test", \Bluz\View\View::POS_APPEND);
};
```
Вызов в контроллере:
```
<?php
return
function() use ($bootstrap) {
    $bootstrap();
};
```

## Использование пакетов приложения

Вспоминаем о замыканиях и конструкции use и используем ее для работы с пакетами приложения:

```
<?php
return
/**
 * @var closure $bootstrap
 * @var Bluz\Request $request
 * @var Bluz\View $view
 * @return View
 */
function() use ($bootstrap, $request, $view) {
 
};
```

Используем только то, что нам надо, хотя практически все из перечисленного можно получить из объекта `$this`, что по сути есть [Application][1] (спасибо PHP 5.4 за эту возможность)

## Использование кеширования для вывода

Для кеширования вывода достаточно в PHPDoc прописать @cache 5 - таким образом вывод будет кешироваться в HTML файлы на 5 минут используя в качестве ключа текущие входные параметры.

```
<?php
return
/**
 * @param integer $id
 * @cache 5
 */
function($id) use () {
 
};
```

## Возвращаем данные
Если ваш контроллер вернёт `false`, то таким образом вы отключите использование шаблонизатора:

```
<?php
return
function() use () {
    // do something
    return false;
};
```

```

Если ваш контроллер вернёт массив данных, то система посчитает, что эти данные необходимо занести во View, или JSON, в зависимости от запроса:

```
<?php
return
function() use () {
    // do something
    return ['foo' => 'bar'];
};
```


Если ваш контроллер вернёт строку, до это будет эквивалентно вызову метода setTemplate() для view:

```
<?php
return
function() use () {
    return 'another.phtml';
};
```

Если ваш контроллер вернёт анонимную функцию, то она будет вызвана взамен использования шаблонизатора:

```
<?php
return
function() use () {
    // do something
    return function() {
        echo 'foo';
    };
};
> Учтите, данная функция будет вызвана ДО вывода Layout'а

> Данную фичу лучше всего использовать совместно с методом dispatch() в шаблонах других контроллеров, как альтернативу использования widget'ов. Ну или как контроллер для AJAX запросов.

[1]: https://github.com/AntonShevchuk/Bluz/wiki/Application/