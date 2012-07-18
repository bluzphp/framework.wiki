## Назначение
Обеспечение единого интерфейса для инициализации класса.

## Использование

```
<?php
namespace Application;
class My {
    use Package;
    public init($options) {
        // call after __construct
    }
    public setFoo($value) {
         $this->foo = $value;
    }
}

$my = new My(['foo'=>'bar'])
```