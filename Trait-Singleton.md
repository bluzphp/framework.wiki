## Назначение
Реализация патерна Singleton

## Использование

```
<?php
namespace Application;
class My {
    use Singleton;
}

$my = My::getInstance();
```