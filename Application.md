## Описание
Наше приложение

## Настройка
Начинаем все с document root'a:

```
# setup environment
# for mixed app.APPLICATION_ENV.php with application.php
SetEnv APPLICATION_ENV production
 
Options +FollowSymlinks
Options -Indexes
 
<IfModule mod_rewrite.c>
 
RewriteBase /public/
RewriteEngine On
 
# loop stopping
RewriteCond %{ENV:REDIRECT_STATUS} 200
RewriteRule .* - [L]
 
RewriteCond %{REQUEST_FILENAME} -s [OR]
RewriteCond %{REQUEST_FILENAME} -l [OR]
RewriteCond %{REQUEST_FILENAME} -d [OR]
RewriteCond %{REQUEST_URI} ^/(css|scripts|images|uploads) [OR]
RewriteCond %{REQUEST_URI} \.(jpe?g|png|gif|ico)$
RewriteRule ^.*$ - [NC,L]
RewriteRule ^.*$ index.php [NC,L]
 
</IfModule>
```

```
<?php
// public/index.php
// Environment
define('APPLICATION_ENV', (getenv('APPLICATION_ENV') ? getenv('APPLICATION_ENV') : 'production'));
define('DEBUG', true);
 
// Paths
define('PATH_ROOT', realpath(dirname(__FILE__). '/../'));
define('PATH_APPLICATION', PATH_ROOT . '/application');
define('PATH_DATA', PATH_ROOT . '/data');
define('PATH_LIBRARY', PATH_ROOT . '/library');
define('PATH_PUBLIC', PATH_ROOT . '/public');
 
// Use correct rules
if (defined('DEBUG') && DEBUG) {
    error_reporting(E_ALL);
    ini_set('display_errors', '1');
} else {
    error_reporting(0);
    ini_set('display_errors', '0');
}
 
try {
    // init loader
    require_once PATH_LIBRARY . '/Bluz/_loader.php';
    require_once PATH_APPLICATION .'/Bootstrap.php';
 
    $app = new Bootstrap();
    $app -> init(APPLICATION_ENV);
    $app -> process();
    $app -> render();
 
} catch (Exception $e) {
    header("HTTP/1.1 503 Service Temporarily Unavailable");
    header('Retry-After: 600');
    require_once 'error.php';
}
```

Создаем симлинку на `public` либо изменяем `baseUrl` в конфигурационном файле и `.htaccess`. И запускаем скрипт `install.sh`

## Использование
Методы/геттеры инициализации пакетов фреймворка:

* getAcl
* getAuth
* getLoader
* getCache
* getDb
* getRequest
* getRouter
* getSession
* getView

Методы для работы с выводом:

* useLayout($flag) - вкл/выкл лейаут
* useJson($flag) - вкл/выкл вывод в формате JSON (все данные из view будут закинуты в JSON)

Уведомления:

* addNotice($text)
* addWarning($text)
* addError($text)