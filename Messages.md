## Описание

Компонент для организации так называемых flash-сообщений - т.е. уведомлений от системы пользователю. Данные сообщения завязаны на [Translator](https://github.com/bluzphp/framework/wiki/Translator), так что нет необходимости лишний раз его дёргать.

## Настройки

## Использование

Данные сообщения одинаково работают как с обычными HTTP запросами, так и с AJAX запросами:
```
<?php
// from controller
$this->getMessages()->addNotice($text)
$this->getMessages()->addWarning($text)
$this->getMessages()->addError($text)
```