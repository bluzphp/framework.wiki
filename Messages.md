## Описание

Компонент для организации так называемых flash-сообщений - т.е. уведомлений от системы пользователю

## Настройки

## Использование

```
<?php
// from controller
$this->getMessages()->addNotice($text)
$this->getMessages()->addWarning($text)
$this->getMessages()->addError($text)
```