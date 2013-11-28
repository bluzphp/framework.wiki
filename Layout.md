## Описание

Верхний уровень двухуровневого шаблонизатора


## Настройки

```
<?php
"layout" => array(
    "path" => PATH_APPLICATION .'/layouts',
    "template" => 'index.phtml',
    "data" => array(
        "title" => "Bluz Framework",
    ),
    "helpersPath" => PATH_APPLICATION .'/layouts/helpers',
    "helpers" => array(),
)
```

## Использование
В большинстве функций аналогичное [View](View):
```
<?php
$this->getLayout()->foo = 'bar';
```

Отключение Layout из контроллера:
```
<?php
$this->useLayout(false);
```