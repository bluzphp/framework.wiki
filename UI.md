## HTML

Для построения интерфейса используем Twitter Bootstrap - http://twitter.github.com/bootstrap/ + jQuery UI
Стараемся как можно меньше дублировать код фреймворка в нашем styles.css

## CSS

В довесок к bootstrap стилям присутствуют следующие "быстрые" стили:

```
.left { float:left }
.right { float:right }
.clear { clear:both }
.empty { height:0 }

.textleft { text-align:left }
.textright { text-align:right }
.textcenter { text-align:center }
```


## JavaScript

"Горячие пирожки" для AJAX:

```
<a href="/module/controller/" class="ajax">click</a>
```

```
<form action="/module/controller/" class="ajax">...</form>
```

В ответ сервер может нам отправить просто сообщение:

```
<?php
/* @var Application $app */
$this->getMessages()->addNotice('Notice Text');
$this->getMessages()->addSuccess('Success Text');
$this->getMessages()->addError('Error Text');
```

Либо совместить это с вызовом callback функции:

```
<?php
/* @var View $view */
$view->reload = true; // reload current page
$view->redirect = 'http://google.com'; // redirect to any URL
$view->callback = 'callback_function_name'; // call custom function
```

Особняком стоит вызов диалогов:

```
<a href="/module/controller/" class="dialog">click</a>
```

Ответ должен быть в формате HTML