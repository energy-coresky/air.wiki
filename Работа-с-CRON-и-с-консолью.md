Задачи _cron_ обычно находятся в **_main/cron.php_**, файл запускается раз в минуту, но время выполнения каждой задачи указывается непосредственно перед лямбда-функцией с помощью cron-синтаксиса. Задачи выполняются в отдельных потоках, возможно параллельно несколько сразу (обеспечивается с помощью функции PHP `popen(..)`), поэтому даже фатальные ошибки отдельной задачи не нарушают работу остальных задач и регистрируются в системе регистрации ошибок. Функционал реализован в классе _Schedule_ см. файл **_main/w2/schedule.php_**. Пример файла **cron.php**:

```php
<?php

#'cli' == PHP_SAPI or exit;
$argv[0] = __FILE__; # correct value with full path
define('DIR', dirname(__DIR__));
chdir(DIR);
require 'main/conf.php';
$sky  = new SKY;
$cron = new Schedule;
$cron

->at('0 2,3', function() use ($cron) { # run task at 2:00 and 3:00 every night
    $cron->sql('delete from visitors where dt_l + interval $. day < now()', $cron->n_clear_nc);
})
->at('3', false, function() { # second param is false
    new This_task_dont_load_database;
})
->at('30 5', function() use ($cron) {
    $cron->mail_error();
})
->turn(function() {
    return false;
}) 
->at('+', function() {
    # this task never run
})
->turn(function() {
    return true;
}) 
->at('+', function() {
    # this task run every times
})

# .. other tasks
?>

```

В задачах вместо глобальной функции `sql()`, можно использовать `$cron->sql()`, используя тот-же синтаксис, но вторая еще логирует свое исполнение в cron-логе, например:
```
2018-05-01 00:02:01 [0] 0.001 sec <= 2423 <= delete from visitors where ...
```
Также, чтобы записать произвольную строку в лог, можно использовать `$cron->write(..)`.

С помощью функции `$cron->mail_error()` можно организовать задачу отсылки письма, если на продакшн, появились новые ошибки и они не просмотрены в логе ошибок.

### Запуск CRON-задач

Стандартная строка запуска в crontab:

```
* * * * * php /path-to-project/main/cron.php @ 2>&1
```

Здесь амперсанд перенаправляет весь вывод из _stdout_ в крон лог. Во время разработки, задачи можно запускать так: `php cron.php`, в этом случае, весь вывод в _stdout_ будет в консоле.

Для того, чтобы задача гарантированно запустилась при любом вызове `php cron.php`, необходимо первым символом расписания, указать **+** (плюс). Чтобы полностью отключить задачу (но при этом не затереть ее расписание), можно первым символом указать **-** (минус).

Для имитации использования _Unix_ утилиты _flock_, можно первым символом расписания указать **f**. Такие запущенные задачи, записывают файл с временем запуска **_var/cron/task\_N_** (N - цифра, номер задачи в цепочке лямбда функций) и после выполнения удаляют его.

### Выполнение задач в едином потоке

Иногда функция PHP `popen()` может быть отключена по соображениям безопасности у некоторых хостинг провайдеров. В этом случае выполнение задач будет происходить последовательно в одном процессе PHP (для задач, запуск который совпал на одно и то-же время).

Задать выполнение задач в одном процессе, можно также в конструкторе класса _Schedule_, хотя это не очень хорошая идея - предпочтительно использовать возможности `popen()`.

Организовать выполнение задач в одном потоке можно также с помощью HTTP запросов:

```
* * * * * curl http://example.net/proxy.php
```

Где файл **_proxy.php_** выглядит примерно так:

```php
<?php

'ip_addr' == $_SERVER["REMOTE_ADDR"] or exit; # где ip_addr - ip адрес сервера

require '../main/cron.php';
```

### Методы для организации цепочки задач

Единственный метод для определения задач - `->at(..)`. Первый параметр - расписание. Второй параметр, если _false_ - доступ к БД не инициируется, если _true_ или второй параметр Closure - доступ к БД инициируется и задача может использовать главное соединение к БД. Ежеминутный запуск файла **_cron.php_**, сам по себе, также не инициирует доступ к базам данных. Внутри последнего параметра, Closure, описывается код задачи. Можно в параметре лямбда функции указать переменную, которая будет содержать номер задачи в цепочке (нумерация начинается с нуля).

Второй метод, который может участвовать в построении цепочки задач - `->turn()`. Если в этом методе (его лямбда функции) вернуть false, то все задачи после него в цепочке не будут выполняться. Однако можно указать второй `->turn()`, который разрешит (если вернет _true_) выполнение задач в дальнейшей цепочке.

### Конфигурационные переменные класса Schedule

Класс Schedule имеет собственный реестр переменных, который организован с помощью ghost SQL. Значения сохраняются в _memory.9_ (стандартная таблица _memory_, ряд с ID равный _9_). Переменные можно посмотреть в консоли `sky m 9` или изменить: `sky eval "SKY::n('clear_nc', null);"`. Для доступа к переменным, нужно использовать префикс **_n\__**, объект - `$cron` или `$sky`:

```php
$cron->n_some_var = 'test'; # write var to database
echo $sky->n_some_var; # read var from database
```

### Класс Console и скрипт `sky`

В пакете CORESKY имеется консольный скрипт **sky** и пакетный роутер для Windows **sky.bat**. В классе Console имплементировано для него несколько базовых команд:
```
>sky
Usage: sky command [param ...]
Commands are:
  a              Show top-view actions (routes)
  c              Show controllers
  cache          Drop all cache
  d              List dirs (from current dir)
  eval           Eval PHP code, example: sky eval "SKY::s('statp','1011p');"
  g              Check globals
  m              Read tmemo cell from $_memory
  master         Push new CORESKY version to remote origin master
  php            Lint PHP files (from current dir)
  s              Run PHP web-server
  sql            Execute SQL, example: sky sql "+select 1+1"
  warm           Warm all cache
```

SKY-приложения могут расширить список этих команд в классе с фиксированным именем `App`, _**main/w3/app.php**_. Пример класса App:
```php
<?php

class App
{
    function __construct($args = []) {
        $args && call_user_func_array([$this, "_$args[0]"], array_slice($args, 1));
    }

    function __call($name, $args) {
        echo "Command `app " . substr($name, 1) . "` not found";
    }

    /** This is just test */
    function _test($php=11) {
        var_dump(SKY::$dd);
    }

    /** This is test 2 */
    function __test() {
        var_dump(SKY::$dd);
    }
}
```

Методы для команд начинаются с подчёркивания, а в DOC-comment блоке можно описать назначение команд. Если описание сделано, такие команды будут представлены во время вывода "USAGE". Команды приложений предваряются _app_, например: `sky app test`. Если команда начинается с подчеркивания, автоматическое подключение к базе данных **не будет выполнено**: `sky app _test`.

Если в переменной окружения PATH внести путь к скрипту `sky`, то его можно будет запускать с любого места в файловой системе. При этом, скрипт может находить SKY-приложения, SKY-продукты и просто репозитории git, двигаясь вверх по иерархии папок. Для SKY-приложений список команд наиболее широкий.

### Работа с PHP web-сервером

SKY-приложения могут работать со встроенным в PHP development-сервером: `sky s 8000` (запускать из папки public). Для этого, в самом начале файла **_public/index.php_**, необходимо дописать код:
```php
if ('PHP' == substr($_SERVER['SERVER_SOFTWARE'], 0, 3)) {
    $uri = urldecode(parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH));
    if ('/' !== $uri && file_exists(__DIR__ . $uri))
        return false;

    if (preg_match("@^/(\d{4}p)/([\w\d_\.]+\.(js|css))$@", $uri, $m)) {
        if (is_file($fn = "pub/$m[2]")) {
            if ('js' == $m[3])
                header('Content-Type: application/javascript');
            if ('css' == $m[3])
                header('Content-Type: text/css');
            readfile($fn);
            return;
        }
        $_SERVER["SCRIPT_NAME"] = '/index.php';
    }
}
```

Этот скрипт заменяет стандартный код mod-rewrite для Apache в **.htaccess**:
```
AddDefaultCharset utf-8
DirectoryIndex index.php

<IfModule mod_rewrite.c>
    RewriteEngine On

    RewriteRule ^\d{4}p\/([a-z\.\d]+\.(css|js))$ pub/$1 [L]

    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^ index.php         [L,QSA]
</IfModule>
```
