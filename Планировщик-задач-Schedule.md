Задачи _cron_ обычно находятся в **_main/cron.php_**, файл запускается раз в минуту, но время выполнения каждой задачи указывается непосредственно перед лямбда-функцией с помощью cron-синтаксиса. Задачи выполняются в отдельных потоках, возможно параллельно несколько сразу (обеспечивается с помощью функции PHP `popen(..)`), поэтому даже фатальные ошибки отдельной задачи не нарушают работу остальных задач и регистрируются в системе регистрации ошибок. Функционал реализован в классе _Schedule_ см. файл **_main/w2/schedule.php_**. Пример файла **cron.php**:

```php
<?php

'cli' == PHP_SAPI or exit;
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
    return $bool_rule; # ->turn() can lock all tasks bellow
}) 
->at('1', function() {
    # task code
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
