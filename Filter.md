## Описание

### Validate
Удобная проверялка входных данных

### Sanitize
Класс для зачистки данных при выводе

## Настройки

## Использование
Предположение!:

```
<?php
Validate::isEmail($_POST['email']);
Sanitize::asEmail($_POST['email']);
```

```
<?php
$foo->bar = "<script>alert(123)</script>";
$foo = new Sanitize($foo);
echo $foo->bar; // &lt;script&gt;alert(123)&lt;/script&gt;
```

