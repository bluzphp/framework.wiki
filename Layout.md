## Описание
> с версии 0.6.0 выделен в отдельный пакет со своим набором помощников

Верхний уровень двухуровневого шаблонизатора

## Настройки

```php
"layout" => array(
    "path" => PATH_APPLICATION .'/layouts',
    "template" => 'index.phtml',
    "helpersPath" => PATH_APPLICATION .'/layouts/helpers'
)
```

## Использование
> с версии 0.6.0 изменился способ вызова - теперь только через [Proxy](Proxy)

В большинстве функций аналогичное [View](View), а так же добавлен trait [Container\RegularAccess](Container) для работы через [Proxy](Proxy):
```php
Layout::set('foo'm = 'bar';
```

Отключение Layout из контроллера:
```php
$this->useLayout(false);
```
## Layout Helpers
Layout наследует все помощники [View](View#view-helpers), и добавляет ряд своих.

### breadCrumbs
Синтаксис:
```php
Layout::breadCrumbs(array $data = [])
```

Установка/получение списка "хлебных крошек":
```php
// controller
Layout::breadCrumbs([
    Layout::ahref('Dashboard', ['dashboard', 'index']),
    'ACL'
]);
```

```php
<!-- layout -->
<?php if (Layout::breadCrumbs()): ?>
<ul class="breadcrumb">
<?php foreach (Layout::breadCrumbs() as $crump): ?>
     <li>
         <span class="divider">/</span> <?php echo $crump ?>
     </li>
<?php endforeach; ?>
</ul>
<?php endif; ?>
```

### headScript
Синтаксис:
```php
Layout::headScript($script = null)
```
Добавляет указанный скрипт в стек, дабы в дальнейшем вставить его в тег `<head>` layout'а, можно вызывать из контроллера и шаблонов. Без параметров возвращает код тега `<script>` для вставки, и очищает стек.
Если [Layout] отсутствует (это может быть AJAX запрос), то вызов скрипта вернёт код тега `<script>`:

```php
<!-- layout -->
<head>
<?=Layout::headScript()?>
</head>
<!-- view -->
<?=Layout::headScript('js/jquery.js')?>
<?=Layout::headScript('$.ready(function(){
    // la-la-la
})')?>
```
Результат:
```html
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
Layout::headStyle(\string $style = null, $media = 'all')
```
Назначение аналогично headScript, но применительно к CSS стилям.

### meta
Синтаксис:
```php
Layout::meta(\string $name = null, string $content = null)
```
Добавление meta тегов в тег `<head>`, если layout отключен, то вернётся пустая строка:

```php
// controller or view
Layout::meta('keywords', $page->keywords);
Layout::meta('description', $page->description);
```

```php
<!-- layout -->
<head>
<?=Layout::meta()?>
</head>
```

### link
Синтаксис:
```php
$this->link(string $src = null, string $rel = 'stylesheet')
```
Добавление link тегов в тег `<head>`, если layout отключен, то вернётся пустая строка:

```php
Layout::link(['rel'=>"profile", 'href'=>"http://gmpg.org/xfn/11"]);
```

```php
<!-- layout -->
<head>
<?=Layout::link()?>
</head>
```

### title
Синтаксис:
```php
Layout::title(\string $title = null, \string $position = 'replace', \string $separator = ' :: ')
```
Изменяет заголовок HTML (тот что в теге `<head>`), можно заменить существующий заголовок, или добавить в начало, либо конец текущего:

```php
// controller
Layout::title('Hello', View::POS_PREPEND);
// view
Layout::title('World', View::POS_APPEND, ' ');
// layout
Layout::title();
```