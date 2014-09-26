## Назначение
Обеспечение единого интерфейса для инициализации и настройки класса.

## Использование

Описываем метод-сетер для искомого свойства:
```php
namespace Application;
class My {
    use Options;
    protected $foo;
    public setFoo($value) {
         $this->foo = $value;
    }
}

$my = new My();
$my->setOptions(['foo'=>'bar']);
```

Если нам необходимо проверить входные настройки, то можно реализовать метод `checkOptions()`, который будет вызван после отработки `setOptions`:

```php
class My {
    use Options;
    protected $foo;
    protected checkOptions() {
        if (!$this->foo) {
            throw new ConfigException(
                "Missed `foo` option in `my` configuration. <br/>\n".
                "Read more..."
            );
        }
        return true;
    }
}
```

Есть ещё `initOptions()`, вызывается уже после `checkOptions()`