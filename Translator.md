## Описание

Я думаю, это должен быть пакет, который являет собой лишь оболочкой для настройки gettext, хотя использования адаптеров типа array и(или) Db я не исключаю, но надо дважды подумать, чтобы не написать велосипед.

Я использовал в проекте простые функции _n() и __() как враперы для translate, но как бы в фреймворке появлений функций не комильфо - ~~но кто нам тут указ~~ - создать функцию в NS можно, но использовать неудобно, проще статический класс с набором функций, но тоже много буков, так что встречайте +2 функции в глобальной области видимости.

## Настройки

```
<?php
"translator" => array(
    "domain" => "messages",
    "locale" => "ru_RU",
    "path" => PATH_DATA .'/locale'
)
```

## Использование

Функция-враппер для `gettext`:
```
<?php
// simple
// equal to gettext('Message')
__('Message');

// simple replace of one or more argument(s)
// equal to sprintf(gettext('Message to %s'), 'Username')
__('Message to %s', 'Username');
```

Ну и для `ngettext`:
```
<?php
// plural form + sprintf
// equal to sprintf(ngettext('%d comment', '%d comments', 4), 4)
_n('%d comment', '%d comments', 4, 4)

// plural form + sprintf
// equal to sprintf(ngettext('%d comment', '%d comments', 4), 4, 'Topic')
_n('%d comment to %s', '%d comments to %s', 4, 'Topic')
```
