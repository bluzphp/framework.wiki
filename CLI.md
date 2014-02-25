## Описание
Пакет CLI необходим для организации работы с проектом посредством командной строки

## Настройки
По умолчанию [Application](Application) работает с HTTP, и для работы с CLI необходимо создать `CliBootstrap` класс который будет переопределять два метода в `Application` (пример есть в skeleton):

```php
public function getRequest()
{
    if (!$this->request) {
        $this->request = new Cli\Request();
        if ($config = $this->getConfigData('request')) {
            $this->request->setOptions($config);
        }
    }
    return $this->request;
}

public function getResponse()
{
    if (!$this->response) {
        $this->response = new Cli\Response();
        if ($config = $this->getConfigData('response')) {
            $this->response->setOptions($config);
        }
    }
    return $this->response;
}
```

## Использование
Для запуска приложения мы используем параметр uri, который должен быть схож с уже привычным, набранным в адресной строке браузера:

```
php ./bin/cli.php --uri "/test/ajax/?messages=1"
```

Можно переключиться на необходимый `ENVIRONMENT`:

```
php ./bin/cli.php --uri "about.html" --env=dev
```

Так же можно включить `DEBUG` режим принудительно:

```
php ./bin/cli.php --uri "about.html" --debug
```

