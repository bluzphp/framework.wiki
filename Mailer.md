## Описание
На данный момент Bluz\Mailer является всего-лишь обёрткой для пакета [PHPMailer](https://github.com/Synchro/PHPMailer), в его задачи входит применение глобальных настроек для каждого создаваемого объекта PHPMailer.

## Настройки

Пример настроек для работы Mailer'а через SMTP сервер (больше информации по настройкам на страничке [PHPMailer](https://github.com/Synchro/PHPMailer)):

```
<?php
"mailer" => array(
        "subjectTemplate" => "Bluz - %s",
        // email is required
        "from" => [
            "email" => "no-reply@domain.com",
            "name" => "Bluz"
        ],
        // PHPMailer settings
        // read more at https://github.com/Synchro/PHPMailer
        "settings" => [
            "CharSet" => "UTF-8",
            "Mailer" => "smtp", // mail, sendmail, smtp, qmail
            "SMTPSecure" => "ssl",
            "Host" => "10.10.0.114",
            "Port" => "2525",
            "SMTPAuth" => true,
            "Username" => "user@domain.com",
            "Password" => "pass",
        ],
        // Custom Headers
        "headers" => [
            "PROJECT" => "Bluz",
        ],
    )
```

## Использование

Приведу код контроллера /test/mailer/:

```
<?php
try {
    $mail = $this->getMailer()->create();
    // subject
    $mail->Subject = "Example of Bluz Mailer";
    $mail->MsgHTML("Hello!<br/>How are you?");
    $mail->AddAddress($email);
    $this->getMailer()->send($mail);
    $this->getMessages()->addSuccess("Email was send");
} catch (\Exception $e) {
    $this->getMessages()->addError($e->getMessage());
}
```

## TODO TBD
* Добавить поддержку очередей отправки ([issues #17](https://github.com/bluzphp/framework/issues/17))