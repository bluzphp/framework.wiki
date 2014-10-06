## Описание

> с версии 0.6.0

Пакет прокси обеспечивает ленивую инициализацию пакетов с возможностью их дальнейшего использования посредством статического вызова

## Настройка

Нет

## Использование

На примере пакета [Acl](Acl), представляет он из себя класс с одним методом:

```php
class Acl
{
    use Options;
    public function isAllowed($module, $privilege)
    {
        /* ... */
    }
}
```

Теперь создаём для него `Proxy`:

```php
namespace Bluz\Proxy;

use Bluz\Acl\Acl as AclInstance;

class Acl extends AbstractProxy
{
    protected static function initInstance()
    {
        return new AclInstance();
    }
}
```

Всё, можно пользоваться:

```php
use Bluz\Proxy\Acl;

Acl::isAllowed('news', 'edit');
```