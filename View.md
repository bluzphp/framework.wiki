## Описание

Шаблонизатор с нативным синтаксисом PHP, схож с Zend_View


## Настройки

```
"view" => array(
    "path" => PATH_APPLICATION .'/layout',
    "template" => 'index.phtml',
    "cache" => true,
    "cachePath" => PATH_DATA .'/cache',
    "data" => array(
        "title" => "SLF: PHP 5.3 Examples",
    )
)
```

## Использование

В контроллере получаем переменную $view и используем свойства объекта как переменные:

```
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

```
<h2><?=$title?></h2>
<p>Follows code works too</p>
<h2><?=$this->title?></h2>
```

Назначаем переменную в layout:

```
return
/**
 * @var Bluz\View $view
 * @return Response
 */
function() use ($app) {
    $app->getLayout()->title = "Hello world"
};
```

Отключаем вывод из контроллера:

```
return
function() use () {
    return false;
};
```

Отключаем layout:

```
return
function() use ($app) {
    $app->useLayout(false);
};
```

Подменяем вывод контроллера на любую callable структуру:

```
return
function() use ($view) {
    $url = $view->url('index', 'test', array('id'=>1));
    return function() use ($url) {
        echo "<a href='$url'>User #1</a>";
    };
};
```

## Методы

* url($module, $controller, $params) - аналогично Zend_Vie::action()
* baseUrl($file) - аналогично Zend_View
* setPath($path) - путь к шаблонам
* setTemplate($file) - шаблон для рендеринга
* setParent() - возвращает родительский объект View если таковой есть (для контроллеров таковым является View который обрабатывает layout)
* cache($ttl, $keys) - указывает объекту View что данный вывод должен кешироваться по указаным ключам
* render() - собственно метод который отвечает за вывод