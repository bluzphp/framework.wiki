## Описание
Обертка для работы с $_SESSION

## Настройки
Сохранение на файловой системе
```
    "session" => array(
        "store" => "session",
        "options" => array(
            "savepath" => PATH_DATA .'/sessions'
        )
    ),
```

Для хранения сессии в memcached используем соответствующие настройки в php.ini, не следует для этого использовать отдельный Store-велосипед.

Сохранение в памяти (для тестов)
```
    "session" => array(
        "store" => "array"
    ),
```
## Использование
Код для контроллера
```
$this->getSession()->test = 'Test: '.date("H:i:s");
echo $this->getSession()->test;
```