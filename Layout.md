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
Аналогичное [View](View)

Отключение Layout из контроллера:

```
<?php
$this->useLayout(false);
```