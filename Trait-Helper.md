## Назначение
Реализация поддержка Helper'ов для класса, есть наверное и для этого патерн, но я его не знаю, а по факту это отдельные методы в отдельных файлах

## Использование

Код класса:

```
<?php
namespace Application;
/**
 * @method void foo(string $text)
 */
class My {
    use Helper;
    public function __construct()
    {
        // initial default helper path
        $this->addHelperPath(dirname(__FILE__) . '/Helper/');
    }
}
```

Код помощника в файле `/Helper/Foo.php`

```
<?php
return function ($text) {
    print($text);
}
```

Использование:

```
<?php
$my = new My();
$my->foo('Hello!'); // => Hello!
// or call static
My::foo('World!'); // => World!
```

## Внимание
При добавление помощников в репозиторий, следует [описать метод][1] в doccomment'ах расширяемого файла, что позволит использовать автодополнение в IDE

[1]: http://manual.phpdoc.org/HTMLSmartyConverter/HandS/phpDocumentor/tutorial_tags.method.pkg.html