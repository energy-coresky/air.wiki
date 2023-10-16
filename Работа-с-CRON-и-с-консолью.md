Задачи _cron_ обычно находятся в **_main/cron.php_**, файл запускается раз в минуту, но время выполнения каждой задачи указывается непосредственно перед лямбда-функцией с помощью cron-синтаксиса. Задачи выполняются в отдельных потоках, возможно параллельно несколько сразу (обеспечивается с помощью функции PHP `popen(..)`), поэтому даже фатальные ошибки отдельной задачи не нарушают работу остальных задач и регистрируются в системе регистрации ошибок. Функционал реализован в классе _Schedule_ см. файл **_main/w2/schedule.php_**. Пример файла **cron.php**:

```php
<?php

#'cli' == PHP_SAPI or exit;
$argv[0] = __FILE__; # correct value
define('DIR', dirname(__DIR__));
chdir(DIR);
require 'main/conf.php';
$sky  = new SKY;
($cron = new Schedule)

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
В консольных скриптах для создания центрального объекта, всегда используется класс SKY, в отличие от веб скриптов, где всегда используется класс HEAVEN, расширяющий класс SKY.

В задачах вместо глобальной функции `sql()`, можно использовать `$cron->sql()`, используя тот-же синтаксис, но вторая еще логирует свое исполнение в cron-логе, например:
```
2018-05-01 00:02:01 [0] 0.001 sec <= 2423 <= delete from visitors where ...
```
Также, чтобы записать произвольную строку в лог, можно использовать `$cron->write(..)` или `echo`.

С помощью функции `$cron->mail_error()` можно организовать задачу отсылки письма, если на продакшн, появились новые ошибки и они не просмотрены в логе ошибок.

### Запуск CRON-задач

Стандартная строка запуска в crontab:

```
* * * * * php /path-to-project/main/cron.php @ 2>&1
```

Здесь амперсанд перенаправляет весь вывод из _stdout_ в крон лог. Во время разработки, задачи можно запускать так: `php cron.php`, в этом случае, весь вывод в _stdout_ и _stderror_  будет в консоле.

Для того, чтобы задача гарантированно запустилась при любом вызове `php cron.php`, необходимо первым символом расписания, указать **+** (плюс). Чтобы полностью отключить задачу (но при этом не затереть ее расписание), можно первым символом указать **-** (минус).

Для имитации использования _Unix_ утилиты _flock_, можно первым символом расписания указать **f**. Такие запущенные задачи, записывают файл с временем запуска **_var/cron/task\_N_** (N - цифра, номер задачи в цепочке лямбда функций) и после окончания выполнения удаляют его.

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

В CORESKY имеется консольный скрипт **sky** и "батник" для Windows **sky.bat**. В классе Console имплементировано для него несколько базовых команд:
```bash
>sky
Usage: sky command [param ...]
Commands are:
  a              Show top-view actions (routes)
  app _test      Test without DB
  app test       This is just test
  c              Show controllers
  d              List dirs (from current dir)
  drop           Drop all cache
  e              Search for errors using all possible methods
  eval           Eval PHP code, example: sky eval "echo $sky->s_online;"
  fr             Write "first run" into index.php
  g              Check globals
  gate           Write default gate.php
  m              Read tmemo cell from $_memory
  master         Push ware `venus` to remote origin master
  php            Lint PHP files (from current dir)
  rewrite        Write default rewrite.php
  s              Run PHP web-server
  sql            Execute SQL, example: sky sql "+select 1+1" [con-name] [ware]
  v              Show Coresky version
  venus base     Work with database
  venus caret    Friend classes
  venus im       Debug Maxwell indexes
  venus iv       Debug Vesper index
  venus parse    Parse css
  venus s        Search (list) Vesper css classes
  venus t        Show Venus tables
  venus test     Test Maat parser
  venus tw       Generate Vesper(Tailwind) classes
  w              List installed wares
  warm           Warm all cache
Coresky app: βῆτα.0.788.AB.SKY. (ab.sky)
Coresky ware: venus
Repository: https://github.com/energy-coresky/venus.git
```

SKY-приложения могут расширить список этих команд в классе с фиксированным именем `App`, _**main/w3/app.php**_. Пример класса App:
```php
<?php

class App extends Console
{
    /** This is just test */
    function a_test() {
        var_dump(SKY::$dd);
    }

    /** Test without DB */
    function a__test() {
        var_dump(SKY::$dd);
    }
}
```

Методы для команд начинаются с "**a_**", а в DOC-comment блоке можно описать назначение команд. Если описание сделано, такие команды будут представлены во время вывода "USAGE". Командам приложений предшествует "_app_", например: `sky app test`. Если команда начинается с подчеркивания, автоматическое подключение к базе данных **не будет выполнено**: `sky app _test`.

Продукты также могут содержать расширения для скрипта `sky`, аналогичные классам `App` приложений. Для этого нужно создать класс соответствующий имени продукта в папке **w3**. Например ware `Venus`, содержит файл **w3/venus.php**, а при запуске команд вместо префикса _app_, нужно использовать префикс, соответствующий имени продукта - _venus_.

```php
<?php

class Venus extends Console
{
    function __construct($argv = [], $found = []) {
        Plan::$ware = 'venus';
        parent::__construct($argv, $found);
        Plan::$ware = 'main';
    }

    /** Parse css */
    function a_parse() { # "sky venus parse"
        new Maat;
    }
}
```

Если в переменную окружения _PATH_ внести путь к скрипту `sky`, то его можно будет запускать с любого места в файловой системе. При этом, скрипт может находить SKY-приложения, SKY-продукты и просто репозитории git, двигаясь вверх по иерархии папок. Для SKY-приложений, список команд наиболее широкий. В конфигурационных файлах продуктов, в плане **app**, можно указать ключ `cli`, а в значении ключа - полный путь к некоторому приложению, к которому подключён этот продукт. В этом случае, скрипт `sky`, предоставит возможность запускать команды этого приложения для найденного _ware_:
```php
<?php

return [
    'view' => ['path' => __DIR__ . '/mvc'],
    'mem' => ['path' => __DIR__ . '/mvc'],
    'app' => [
        'type' => 'dev',
        'cli' => 'c:/web/ab', # you can edit this
        'require' => 'Parsedown SQLite3',
        'databases' => [
            'w' => ['driver' => 'sqlite3', 'dsn' => __DIR__ . '/venus.base'],
        ],
    ],
];
```

### Работа с PHP web-сервером

SKY-приложения могут работать со встроенным в PHP development-сервером. Для этого необходимо выполнить: `sky s`.

### Типы консольных скриптов

Итак, для консольных скриптов, активирующихся **планировщиком _CRON_** имеется специальная схема и класс `Schedule`. Главное преимущество: простое обслуживание и возможность запускать несколько скриптов параллельно, в отдельных процессах PHP, запуск которых совпал на одно и тоже время. Кроме того класс `Schedule`, содержит весь другой типичный функционал, который может потребоваться для таких задач.

Также, имеется класс `Console` и специальная схема для консольного скрипта **sky**. Скрипт "инициатор", можно запускать из любого места в файловой системе, если прописать к нему путь в _PATH_. Эта схема, также, инкапсулирует все типичные консольные задачи, которые могут потребоваться во время работы с _Coresky_. Класс `Console` имеет удобную систему описания назначения скриптов (в DOC-комментариях), которая используется во время вывода "Usage".

Консольные скрипты, также, можно организовать **"натурально"**. Ниже, пример скрипта для генерации gate-кеш контроллера `default_c`. Фреймворк, также сгенерирует кеш `SKY::$plans`, который используется всегда:
```php
<?php

define('DIR', dirname(__DIR__));
chdir(DIR);
require 'main/conf.php';
new SKY;

Plan::gate_p('main-default_c.php', Gate::instance()->parse('main', 'mvc/default_c.php', false));
```

### Скрипт `First-Run` page

Для тестирования окружения на новых инсталляциях SKY-приложений, Coresky умеет автоматически генерировать скрипт "First-Run" page, вместо **public/index.php**.

Для генерации этого скрипта с целью тестирования, можно запустить в консоле `sky fr`.

При запуске `sky master` (только для SKY-приложений, но не wares), перед коммитом и пушем в удаленный репозиторий, эта команда вызывает `common_c::make_h(true);` и также `common_c::make_h(false);` в конце обработки. Если этот метод трейта `HOOK_C` не переопределен, то будет происходить стандартная обработка: вызывается метод `Install::make($forward = true, Array $plus = [])`. Когда `$forward = true` - **public/index.php** заменяется скриптом "First-Run" page. А когда `$forward = false` - код **public/index.php** восстанавливается.

Стандартная обработка включает проверку версии _PHP_ и перечень необходимых PHP-extensions. Эти настройки устанавливаются в "Open SkyProject". А список необходимых расширений _PHP_, можно найти автоматически с помощью "Global Reports".

Метод `common_c::make_h($forward);` можно переопределить:

```php
<?php

class common_c extends Controller
{
    use HOOK_C;
. . .

    static function make_h($forward) {
        sqlf('delete from $_visitors');
        sqlf('vacuum');
        // + other: prepare for new instance
        Install::make($forward, ['common_c::trivial']);
    }

    static function trivial() {
        return ['This is a trivial test. Hit "Run app anyway" if all other OK', false];
    }
}
```

В примере выше, в параметре `$plus`, в массиве, передаётся дополнительный тест, код которого будет включён в "First-Run" код. Можно указать несколько дополнительных тестов (или код для начальной инициализации приложения).

Если все тесты "First-Run" прошли без ошибок, то **public/index.php** принимает свой обычный код, который содержится в конце файла "First-Run", после `halt_compiler();`.

При создании **\*.sky** файла с помощью "Open SkyProject", файл **public/index.php** также как и при `sky master`, может замениться "First-Run" скриптом с помощью вызова `common_c::make_h(true);`.