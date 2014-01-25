## Описание

Двухуровневый шаблонизатор с нативным синтаксисом PHP, схож с Zend_View + Zend_Layout.


## Настройки

```php
"layout" => array(
    "path" => PATH_APPLICATION .'/layouts',
    "template" => 'index.phtml',
    "data" => array(
        "title" => "Bluz Framework",
    ),
    "helpersPath" => PATH_APPLICATION .'/layouts/helpers',
    "helpers" => array(),
),
"view" => array(),
```

## Использование

В контроллере получаем переменную `$view` и используем свойства объекта как переменные:

```php
return
/**
 * @var Bluz\View $view
 * @return Response
 */
function() use ($view) {
    $view->title = "Hello world"
};
```

В шаблоне выводим данные:

```php
<h2><?=$title?></h2>
<p>Follows code works too</p>
<h2><?=$this->title?></h2>
```

Для экранирования данных используем глобальную функцию `esc()`:

```php
<p><?=esc($description)?></p>
```

Назначаем переменную в `layout`:

```php
return
/**
 * @var Bluz\View $view
 * @return Response
 */
function() use ($app) {
    $app->getLayout()->title = "Hello world"
};
```

Отключаем вывод из контроллера (отключаем и `view` и `layout`):

```php
return
function() use () {
    return false;
};
```

Отключаем `view` (может понадобиться для backbone.js):

```php
return
function() use () {
    return function(){};
};
```

Отключаем `layout`:

```php
return
function() use ($app) {
    $app->useLayout(false);
};
```

Подменяем вывод контроллера на любую callable структуру, которая будет вызвана перед отображением layout'а:

```php
return
function() {
    return function() use ($url) {
        $this->getSession()->pageViews++;
    };
};
```

## Методы

* getData() - получение всех данных из View
* setData(array $data) - добавление данных скопом во View
* mergeData(array $data) - рекурсивное вмешивание данных во View
* setPath($path) - путь к шаблонам
* setTemplate($file) - шаблон для рендеринга
* render() - собственно метод который отвечает за вывод, он также вызывается в магических методах `__toString` и `__invoke`

## Помощники вида

### ahref
Синтаксис:

```php
<?=$this->ahref(\string $text, \string $href, array $attributes = [])
```

Создаёт ссылку `<a>`, если `$href == null`, ссылка не будет построена; если ссылка является текущей, к классу ссылки будет прибавлен класс `on`:

```php
<?=$this->ahref('Profile', '/users/profile/id/13', ['class'=>'button']);?>
<a href="/users/profile/id/13" class="button">Profile</a>
```

Второй параметр может быть опциями для помощника вида `url()`:
```php
<?=$this->ahref('Profile', ['users', 'profile', ['id'=>13]], ['class'=>'button']);?>
<a href="/users/profile/id/13" class="button">Profile</a>
```

### api
Синтаксис:
```php
<?=$this->api(\string $module, \string $method, $params = array())
```
Вызывает соответствующий API-метод указанного модуля

### baseUrl
Синтаксис:
```php
<?=$this->baseUrl(\string $file = null)
```

Добавляет к переданному URL базовый URL системы, или просто возвращает baseUrl:

```php
<base href="<?=$this->baseUrl()?>" />
<!-- or -->
<img src="<?=$this->baseUrl('redactor/logo.png')?>" alt="Logo"/>
<!-- by default baseUrl of system is equal to '/' -->
<img src="/radactor/logo.png" alt="Logo"/>
```

### breadCrumbs
Синтаксис:
```php
<?=$this->breadCrumbs(array $data = [])
```
Установка/получение списка "хлебных крошек":

```php
<?php
// controller
$this->getLayout()->breadCrumbs([
    $view->ahref('Dashboard', ['dashboard', 'index']),
    'ACL'
]);
?>
<!-- layout -->
<ul class="breadcrumb">
<?php if ($this->breadCrumbs()) foreach ($this->breadCrumbs() as $crump):?>
     <li>
         <span class="divider">/</span> <?php echo $crump?>
     </li>
<?php endforeach;?>
</ul>
```

### controller
Синтаксис:
```php
<?=$this->controller(\string $controller = null)
```
Данный метод возвращает текущий контроллер, или сверяет текущий с запрашиваемым:

```php
<?=$this->controller()?>
index
<?php if ($this->controller('index')) :?>
Home Page
<?php endif; ?>
```

### dispatch
Синтаксис:
```php
<?=$this->dispatch($module, $controller, $params = array())
```
Запускает указанный контроллер с перечисленными параметрами, при этом параметры переданные в массиве имеют приоритет над параметрами из запроса, параметры запроса будут так же доступны в объекте Request:

```php
// pages/index view
// url /pages/id/9
$this->dispatch('users', 'profile', ['id' => 42]);

// users/profile controller
$request->id == 42;
$request->getQuery('id') == 9; // HTTP only
```

### headScript
Синтаксис:
```php
<?=$this->headScript(\string $script = null)
```
Добавляет указанный скрипт в стек, дабы в дальнейшем вставить его в тег `<head>` layout'а, можно вызывать из View. Без параметров возвращает код тега `<script>` для вставки, и очищает стек.
Если layout отсутствует (это может быть AJAX запрос), то вызов скрипта вернёт код тега `<script>`:

```php
<!-- layout -->
<head>
<?=$this->headScript()?>
</head>

<!-- view -->
<?=$this->headScript('js/jquery.js')?>
<?=$this->headScript('$.ready(function(){
    // la-la-la
})')?>

<!-- result -->
<head>
<script src="js/jquery.js"></script>
<script type="text/javascript">
<!--
$.ready(function(){
    // la-la-la
})	
//-->
</script>
</head>

```

### headStyle
Синтаксис:
```php
<?=$this->headStyle(\string $style = null, $media = 'all')
```
Назначение аналогично headScript, но применительно к CSS стилям.

### meta
Синтаксис:
```php
<?=$this->meta(\string $name = null, string $content = null)
```
Добавление meta тегов в тег `<head>`, если layout отключен, то вернётся пустая строка:

```php
// controller
$view->meta('keywords', $page->keywords);
$view->meta('description', $page->description);
// or view
$this->meta('keywords', $page->keywords);
$this->meta('description', $page->description);
```

```php
<!-- layout -->
<head>
<?=$this->meta()?>
</head>
```

### module
Синтаксис:
```php
<?=$this->module(\string $module = null)
```
Данный метод возвращает текущий модуль, или сверяет текущий с запрашиваемым:

```php
<?=$this->module()?>
forum
<?php if ($this->module('forum')) :?>
Our Forum
<?php endif; ?>
```

### link
Синтаксис:
```php
<?=$this->link(string $src = null, string $rel = 'stylesheet')
```
Добавление link тегов в тег `<head>`, если layout отключен, то вернётся пустая строка:

```php
// controller
$view->link(['rel'=>"profile", 'href'=>"http://gmpg.org/xfn/11"]);
// or view
$this->link(['rel'=>"profile", 'href'=>"http://gmpg.org/xfn/11"]);
```

```php
<!-- layout -->
<head>
<?=$this->link()?>
</head>
```

### partial
Синтаксис:
```php
<?=$this->partial($template, $params = array())
```
Вывод другого шаблона внутри нашего:

```php
<?php $this->partial('/partial/table.phtml', array('rows' => $data)) ?>
```

### partialLoop
Синтаксис:
```php
<?=$this->partialLoop($template, $data = [], $params = [])
```
Вывод другого шаблона в цикле, который бегает по массиву $data, ключ массива будет передан в качестве переменной `$partialKey`, значение массива в `$partialValue`

```php
<?php $this->partialLoop('/partial/tr.phtml', $rows) ?> 
```

### script
Синтаксис:
```php
<?=$this->script(\string $src = null)
```
Формирует строку для подключения javascript-кода к HTML. Может подключать как внешние файлы, так и локальные, может оборачивать inline-скрипты:

```php
<!-- view -->
<?php
$this->script('redactor/redactor.js');
$this->script('
    require(["jquery", "bluz"], function($, bluz) {
        bluz.ready(function(){
            $("'.$selector.'").redactor('.$settings.');
        });
    });
');
?>
<!-- result -->
<script src="/redactor/redactor.js"></script>
<script type="text/javascript">
<!--
    require(["jquery", "bluz"], function($, bluz) {
        bluz.ready(function(){
            $(".redactor").redactor({"autoresize":false});
        });
    });
//-->
</script>
```

### style
Синтаксис:
```php
<?=$this->style(\string $style, $media = 'all')
```
Аналогично помощнику `script()`, но уже касательно CSS.

### title
Синтаксис:
```php
<?=$this->title(\string $title = null, $position = 'replace', $separator = ' :: ')
```
Изменяет заголовок HTML (тот что в теге `<head>`), можно заменить существующий заголовок, или добавить в начало, либо конец текущего:

```php
// controller
$view->title('Hello', View::POS_PREPEND);
// view
$this->title('World', View::POS_APPEND, ' ');
// layout
$this->title();
```

### url
Синтаксис:
```php
<?=$this->url(\string $module, \string $controller, array $params = [], boolean $checkAccess = false)
```
Формирует ссылку на указанный контроллер, согласно прописанных в системе роутов. Если указан флаг `$checkAccess` то так же проверяет доступ по правилам описанных в ACL, в случае, если нет доступа - вернёт `null`, что влияет на поведение помощника [ahref](#ahref), который в этом случае не построит ссылку.

### widget
Синтаксис:
```php
<?=$this->widget($module, $widget, $params = [])
```
Вызывает указанный виджет.