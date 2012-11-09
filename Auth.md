## Описание
Система авторизация должна поддерживать следующие провайдеры:
* по умолчанию - связка логин/пароль - данный функционал вынесен в \Application\Auth\Table
* LDAP - проверка через LDAP сервер - данный функционал вынесене в api ldap/auth
* Facebook
* Twitter - данный функционал вынесен в контроллер twitter\auth
* LinkedIn
* VKontakte
* OpenID

## Настройки
Пример настроек для использования авторизации через базу данных

```
<?php
    "auth" => array(
        "equals" => array(
            "encryptFunction" => function($password, $salt) {
                return md5(md5($password) . $salt);
            }
        )
    )
```

## Использование
В контроллере авторизации:

```
<?php
// login/password
Auth\Table::getInstance()->authenticateEquals($login, $password);

// ldap
$ldapAuth = $this->api('ldap', 'auth');
if (!$ldapAuth($login, $password)) {
    throw new Exception('Wrong credentials');
}
```

Проверка на "вшивость":
```
<?php
if ($identity = $auth->getIdentity()) {
    // all ok
}
```