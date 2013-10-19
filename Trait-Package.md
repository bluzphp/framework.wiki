## Назначение
Обеспечение единого интерфейса для инициализации и настройки класса, наверное более правильное название для этого класса было бы Options.

## Использование

Описываем метод-сетер для искомого свойства:
```
<?php
namespace Application;
class My {
    use Package;
    protected $foo;
    public setFoo($value) {
         $this->foo = $value;
    }
}

$my = new My();
$my->setOptions(['foo'=>'bar']);
```

Если нам необходимо проверить входные настройки, то можно реализовать метод `checkOptions()`, который будет вызван после отработки `setOptions`:

```
<?php
class My {
    use Package;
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