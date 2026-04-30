## SKY-приложения, папка wares и версирование

SKY-приложения могут свободно использовать код из папки **_vendor_**. А в папке **_wares_**, может храниться код продуктов, которые можно скачать из глобального репозитория, подобно пакетам _composer_. В данный момент, для хранения продуктов, используется основной репозиторий _Composer_, аккаунт **coresky**. Продукты - это код для повторного использования, предназначенный для конкретных или любых SKY-приложений. Продукты типа **prod**, могут представлять собой полнофункциональные **встраиваемые sub-приложения** с контроллерами, настраиваемой адресацией, моделями и шаблонами представлений, что не предусмотрено системой контроля _composer_. Продукты типа **dev**, всегда предназначены для любого SKY-приложения, это, по сути, просто плагины для DEV-tools. Продукты не классифицируется по производителю (как код из папки **_vendor_**) и имеют имя в соответствии с регулярным выражением: `\w+`, например "**mercury**". Имя продукта определяет папка в которой он находится, например: **wares/mercury**.

В _Coresky_, полная адресация действий, включает имя ware: `ware.controller.action`. Основное приложение всегда имеет имя ware - **main**. Продакшн-продукты похожи на модули Zend/Laminas framework, но в _Coresky_ осуществляется попытка применить полный комплекс мер для успешного повторного использования функционального кода. Это и установка продуктов с помощью dev-tool, которая может включать начальную инициализацию или интеграцию продуктов в основное приложение. Специальные методики для взаимодействия продуктов и т.д.

Все SKY-приложения имеют имя с суффиксом "**SKY.**" и версию, например "**ἄλφα.0.7798.AB.SKY.**". Если продукт предназначен для конкретного SKY-приложения, он содержит в своем плане **app** указатель _target_, например: `'target' => 'AB.SKY.'`. Версия кода _Coresky_ прописана в `SKY::CORE` и каждая версия SKY-приложений, зависит от конкретной версии _Coresky_. Некоторые отдельные классы _Coresky_, также могут иметь собственную версию, например: `Jet::version`.

Точный контроль версий продуктов отсутствует, в отличие от пакетов _composer_. Поэтому однажды скачанный и настроенный продукт для SKY-приложения, необходимо сохранять вместе с кодом приложения, как и код _Coresky_. Это не доставит неудобств, так как, размер дополнительного кода минимален. В глобальном репозитории продуктов, на сайте https://coresky.net/, хранится только самая свежая версия каждого продукта. Возможны специальные методы обновлений продуктов в SKY-приложениях, а условный контроль версий - по времени загрузки продукта в репозиторий. Также возможны различные оповещения о критических ошибках в старых продуктах и SKY-приложениях.

Код _Coresky_ (и приложения), имеют собственную систему версирования на основе простого real-числа, но параллельно можно использовать и стандартную систему версирования. Если после запятой четыре цифры, - подразумевается альфа-версия (текущая разработка), если три - бета-версия. Релиз-кандидаты и стабильные версии - 1 или 2 чисел после запятой. Стабильные версии предлагается помечать, как "красивые номера" автомобилей, с помощью повторяющихся чисел, например 3.3 или 5.88, а релиз-кандидаты с нулём в конце, например 1.0 или 2.10. Если код имеет явные недоработки, версия должна быть менее единицы, а первый релиз-кандидат всегда - 1.0.

## Структура размещения кода приложений

Выполнение web-скриптов начинается в файле **index.php**, который "лежит" в папке "**public**", но эта папка может иметь любое имя. Оно устанавливается в константе **WWW**, в файле **var/cache/sky_plan.php**. Эта папка может по разному называться на DEV и на PROD, инсталлятор **moon.php** учитывает это обстоятельство. В **bootstrap.php**, определяется константа **DIR** - главная директория приложения, указывающая на один уровень выше **WWW**. Все скрипты SKY-приложений, выполняются из этой директории и в дальнейшем все другие пути будут указаны относительно этой директории. Стандартный код файла **public/index.php**:

```php
<?php

define('START_TS', microtime(true));
require __DIR__ . '/../bootstrap.php';
new HEAVEN; # write here `new SKY` for console scripts
```

Примерный код **bootstrap.php**:
```php
<?php

define('DIR', __DIR__);
chdir(DIR);
define('EXTRA', 0); # 0 - off, 1 - on
define('DIR_S', 'vendor/energy/air');
define('DIR_M', 'main');
# for blue/green deploy:
# define('DIR_M', is_file('.blue') ? 'blue' : 'green');

require DIR_S . '/sky.php';
```

Стандартный код **public/.htaccess** для Apache:

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php         [L,QSA]
```

Код приложений, обычно размещается в папке **main**, но эта папка, также может иметь любое имя. Можно легко организовать _blue-green_ deploy для _SKY-приложений_, создав две копии кода приложения. Имя этой папки всегда содержится в **DIR_M**. План приложений **app**, всегда указывает на эту папку, а _ware_ всегда называется **main**, несмотря на то что имя папки может отличаться от **main**.

Местоположение кода _Coresky_ прописывается в **DIR_S** и он может располагаться в любом месте, например в **vendor/energy/air**. Папка **DIR_S** может также указывать на одно и то-же место с **DIR_M**. Это значит, что код приложений может располагаться в одной папке, вместе с кодом _Coresky_.

Продукты располагаются в папке **wares** - фиксированное имя. Но для продуктов предусмотрено две папки, вторая может располагаться где угодно. Её местоположение прописывается в инструментах разработчика. При установке пакета _composer_ **"coresky/hole"**, её первоначальное значение - **vendor/coresky**.

Местоположение других папок, определяется планами и они могут располагаться в любом месте. Если план не определен, то местоположение определяется планом по умолчанию. В документации используются стандартные имена папок, но необходимо помнить, что _имена многих папок могут отличаться_.

## Планы Coresky

С помощью планов _Coresky_, можно изменять местоположение сущностей приложений, добавлять стили визуализаций, подключать продукты к приложениям или настраивать кэш. В качестве "движков" для планов, могут быть использованы: файловая система компьютера или базы данных NoSQL. В конфигурационном файле приложений **main/config.yaml**, помимо определения соединений с реляционными базами данных, также можно определить планы в `core/plans`, например:
```yaml
core:
  plans:
    jet: {path: var/some/place}

# Значения стандартных планов по умолчанию для основного приложения (ware=main):
    app: {path: $DIR_M} # код приложения
    view: {path: $DIR_M/mvc/view} # представления Jet
    cache: {path: var/cache} # очищаемый кэш
    mem: {path: var/mem} # хранимые генерируемые данные, например отчеты Globals
    jet: {path: var/jet} # компилированные шаблоны
    gate: {path: var/gate} # компилированные контроллеры
```

Для планов **'app'**, _path_ всегда устанавливается автоматически, исходя из значения константы DIR_M для приложений, или указателя на папку для wares, откуда была произведена инсталляция. Продукты, в своём файле **config.yaml**, могут иметь собственные определения перечисленных планов или наследовать планы приложения. И SKY-приложения и подключаемые продукты, **могут иметь свои собственные имена планов**, для работы их кода. В основном, это разного рода кэш. Для планов, драйвер для которых не указан, по умолчанию, используется _dc\_file_. Поле **path** - обязательно для любого плана. В конфигурациях, могут присутствовать такие поля:
* **path** - путь к файлам или записям в NoSQL DB;
* **pref** - префикс для имени, по умолчанию пустая строка;
* **ttl** - время жизни кэша в секундах, по умолчанию -1 (бесконечность);
* **driver** - драйвер, по умолчанию _dc\_file_;
* **dsn** - для подключения драйверов, использующих dsn;
* **use** - использовать соединение другого плана, в котором задействован нестандартный драйвер. По умолчанию - пустая строка, основной объект _dc\_file_;

Дополнительные поля конфигураций для планов **'app'**:
* **type** - view/dev/prod - обязательное поле для продуктов. Не используется в описании ware=main основного приложения;
* **require** - требуемые классы. Ware не будет установлено, если не найдены указанные классы;
* **target** - целевое приложение. Если отсутствует, то ware предназначено для всех SKY-приложений.
* **databases** - поле для описания собственных соединений с реляционными базами данных в подключаемых продуктах;
* **flags** - булевы свойства продуктов: массив идентификаторов, записанных через пробел;

Поля для планов **'app'** в выбранных конфигурациях продуктов (файл **main/wares.php**):
* **tune** - префикс настраиваемой адресации продуктов типа "prod". Может отсутствовать (использование без префикса). Если продукт поддерживает (необязательно обязан) настраиваемую адресацию, то **flags** обязан содержать идентификатор "_tune_"

В систематизированных wares/plans, в файле **var/cache/sky_plan.php** сохраняется ассоциативный массив, в котором ключами верхнего уровня являются имена продуктов. Основное приложение (ware=main), содержит и идентификаторы не являющиеся планами, которые содержат информацию для работы ядра _Coresky_:
* **rewrite** - объединенный код реврайтов
* **class** - экспортируемые классы, где ключ - имя класса, значение - имя ware, где он определен. Могут перекрестно использоваться продуктами. Обычно здесь указывается 0|1 класс из папки **w3** на один продукт для его инициализирования;
* **ctrl** - полный список прото-имен контроллеров (ключ) с указанием ware (значение), где они определены. Если prod-ware используется с префиксом, для настраиваемой адресации, ключ этого массива содержит "префикс/прото_имя_контроллера", например, `'my-board/topic' => 'forum'`, второй пример: `'u/*' => 'upload'`;

![Coresky wares](https://github.com/energy-coresky/air/blob/master/etc/img/wares.png?raw=true)

## Комбинированное использование кода

В пределах одного prod-ware имена контроллеров уникальны, но разные ware могут содержать совпадающие имена контроллеров. Каждое протекание скрипта, может задействовать лишь один мастер-контроллер, а общий контроллер приложения **main/mvc/common_c.php**, задействован всегда. Поэтому, совпадающие имена контроллеров - не проблема. В такой ситуации, необходимо обязательно настроить префикс адресации для продукта и использовать реврайт, пример:
```php
if ($cnt && 'my-board' == $surl[0]) {
    common_c::$tune = array_shift($surl);
    $cnt--;
}
# sample: http://example.com/my-board/topic?id=1
# where "my-board"-prefix, "topic"-controller-proto-name, "id"-action-proto-name
```

Для j-top-view действий контроллеров, префикс передается не в адресной части запроса (реврайт не используется), а в значении заголовка _X-Action-J_, который по умолчанию содержит пустую строку. При детектировании j-top-view действия, `common_c::$tune` заполняется автоматически.

Для использования кода ware другими ware или основным приложением, ware могут экспортировать классы.

Такая система распределения ролей, позволяет внедрить объемный prod-ware, например форум, в систему адресации (и основной layout) произвольного приложения. А также, на произвольных страницах приложения, внедрять части визуализаций поставляемые другими ware.

## Типы продуктов и их инициация

У всех SKY-приложений, ware всегда называется **main** и является _master-ware_. Подключаемые ware всегда slave (ведомые), могут быть следующих типов:

* **view** - альтернативный стиль для приложения
* **dev** - расширения для разработки
* **prod** - встраиваемое sub-приложение или просто экспортируемые классы (повторно-используемый код), может иметь один или несколько контроллеров. Такие ware, могут использоваться на production, но во время установки, можно выбрать "использование только для DEV"

Тем не менее, инициатором установки продукта может быть как приложение, так и сам продукт. Код приложения может подразумевать, что он работоспособен только при установленном продукте (prod или view), но это не всегда так. Инициатором установки DEV-продуктов, всегда являются сами продукты. Т.е. приложение, всегда работоспособно на продакшн, без установленного DEV-продукта.

В конфигурационных файлах любых продуктов, как правило, не нужно настраивать планы **jet** и **gate**, так как, например имена файлов компилированных шаблонов, содержат имя ware и эти имена никогда не пересекутся. Т.е. нужно наследовать планы основного приложения. Вот пример конфигурационного файла dev-продукта "Earth":
```yaml
core:
  plans:
    app:
      type: dev
      require: SQLite3 Parsedown
    view: {path: $SELF/mvc}
    cfg: {path: $SELF/mvc}
  databases:
    driver: sqlite3
    dsn: $SELF/earth.base
```
Здесь планы возвращаются в массиве, а собственные соединения с БД указываются в ключе `databases`. DEV-продукты не могут экспортировать классы, а только импортировать.

Во время установки продуктов, выбранные конфигурации записываются в файл **main/wares.php**. А полный систематизированный _SKY::$plans_ по всем установленным wares, кэшируется в файле **var/cache/sky_plan.php**. Во время операции "Drop all cache", он удаляется со всем кэшем, но генерируется заново, при первой необходимости.

## Переключение Ware

Код приложения продуктов, так же как и код основного приложения, может располагаться в папках **w3** и **mvc**. При этом, автозагрузчик Coresky иногда использует значение свойства `Plan::$ware` для поиска классов. Если загружается **контроллер продукта**, то в `Plan::$ware` (и `Plan::$view`) **автоматически** записывается имя ware. А если необходимо использовать единичный класс ware, в контексте другого ware, то переключение ware **не происходит автоматически**. При этом, автозагрузка класса, может происходить с использованием реестра экспортированных классов или на основе пространства имен в имени класса, совпадающего с именем ware. Если, в последнем случае, все-таки необходимо явное переключение ware, из-за того, что инициированный класс использует много кода "своего" ware, можно использовать метод `Plan::set(..)` для временного переключение ware:
```php
return Plan::set('warename', fn($oldware) => self::waremethod());
```
Такой вызов, вначале переключает ware, затем выполняет Closure и затем устанавливает "старый" ware, тот который был вначале обработки. Метод `Plan::set(..)` возвращает значение, возвращенное Closure.

## Разрешение коллизий в именах классов

Как указано выше, имена классов любых контроллеров должны быть объявлены в глобальном пространстве имен. Коллизий не будет, так как каждый запрос может активировать только один мастер контроллер. Классы DEV-продуктов также, обычно, не используют namespace, так как они не запускают код приложения, а классы _Coresky_ известны.

Модели в директории **mvc** и классы в **w3** PROD-продуктов, могут использовать пространства имен, так как, продукты предназначенные для любых SKY-приложений не могут предполагать используемые имена классов в приложениях. Автозагрузчик _Coresky_, умеет работать с классами, где _namespace_ соответствует имени продукта. Пространство имен и имя класса, должны быть объявлены в нижнем регистре, смотрите например объявление класса `upload\ant` продукта **Upload**:
```php
<?php

namespace upload;
use Plan;

class ant
{
. . .
}
```
Использование таких классов, также, автоматически выбирает нужный ware, экспорт не требуется:
```php
# в коде приложения (ware = 'main'):
$ant = new upload\ant; # использование кода ware = 'upload'
```

Для автоматического создания экземпляра моделей (смотрите код класса `MVC_BASE`), **T** и **M** модели, могут быть помещены в файл с префиксом **x_**, если эти модели, в своем объявлении используют namespace. Читайте об этом подробнее в статье "Модели в Coresky".

В любом случае, рекомендуется периодически запускать утилиту "Отчет о глобальных определениях", которая покажет возможные коллизии в именах классов, констант и пр. Этот отчет, также покажет использование классов, функций и пр., определение которых не существует, а также некоторые другие потенциальные ошибки.

## Методы класса Plan

Класс **Plan**, в некотором роде, - движок абстрактного кэша, использует драйверы с префиксом _dc\__, например смотрите **w2/dc\_file.php**. Интерфейс, который имплементируют драйверы:
```php
interface DriverCache
{
    function info();
    function setup($obj);
    function test($name); # для dc_file делается PHP is_file(..)
    function get($name);
    function run($name, $vars = false);
    function mtime($name);
    function append($name, $data);
    function put($name, $data, $ttl = false);
    function glob($mask = '*');
    function drop($name);
    function drop_all($mask = '*');
}
```

В классе **Plan**, определен магический метод `__callStatic(..)`, с помощью которого делается основное управление планами, в соответствии с методами драйверов. До подчеркивания, указывается план, а после операция, план **app** можно не писать:
```php
Plan::cache_g('name'); # выполнить get(..) плана cache текущего ware
Plan::cache_g(['main', 'name']); # то-же, но ware указано явно
Plan::gate_m($fn_dst); # выполнить mtime(..) плана gate текущего ware
Plan::_r("w3/$a0"); # выполнить run(..) плана app текущего ware
```

Основной список операций:
* ::plan_t - выполнить `test(..)`, - проверить наличие объекта
* ::plan_s - выполнить `set(..)` - в dc_redis mtime будет неверно работать
* ::plan_p - выполнить `put(..)` - в dc_redis возможно использование mtime
* ::plan_a - выполнить `append(..)` - дописать в конец файла
* ::plan_g - выполнить `get(..)`
* ::plan_gq - выполнить `get(..)`, но сначала проверить, если объекта нет - не генерировать ошибку, а вернуть _пустую строку_
* ::plan_r - выполнить `run(..)`, в драйвере **dc\_file** выполняется `require '..'`
* ::plan_rq - выполнить `run(..)`, с проверкой на существование (quiet)
* ::plan_m - выполнить `mtime(..)`
* ::plan_mq - выполнить `mtime(..)` с quiet
* ::plan_d - выполнить `drop(..)`
* ::plan_dq - выполнить `drop(..)` с quiet
* ::plan_da - drop all, удаление по маске
* ::plan_b - выполнить `glob(..)` - выдать список объектов по маске
* ::plan_obj - вернуть объект плана (основную конфигурацию)

Для методов с модификатором **q** (quiet), вторым или третьим (только для **_rq**) параметром, можно указать значение, которое будет возвращено, если объект не существует. Но если такое значение по умолчанию не указано, то для **_gq** вернется пустая строка, для **_rq** пустой массив, для **_mq** и **_dq** вернется ноль.

Имя текущего продукта всегда содержится в **Plan::$ware**, а имя продукта из которого берется текущий план `view` в **Plan::$view**. Первоначально, оба свойства содержат значение 'main'. Если шаблон не найден в плане 'view' текущего ware, который отличный от 'main', поиск шаблона продолжается в плане 'view' основного приложения. Это дает возможность, например, использовать общий layout для всех DEV-TOOLS в продуктах Mercury, Earth и т.д.

## Использование Redis

Для более быстрого отклика, информацию планов можно поместить в оперативную память с помощью Redis. Параметры плана **cache** нужны для создания файла **sky_plan.php**, поэтому, значения планов следует указать в **bootstrap.php**, а не в **config.yaml**:
```php
# use Redis
SKY::$plans['cache'] = ['path' => 'L/cache', 'driver' => 'redis', 'dsn' => 'localhost'];
SKY::$plans['gate'] = ['path' => 'L/gate', 'use' => 'cache']; # use the same single connection
SKY::$plans['jet'] = ['path' => 'L/jet', 'use' => 'cache']; # use the same single connection
```

Синтаксис DSN: `hostname:port:password`, но если порт стандартный и нет пароля, достаточно указать только имя хоста или IP. Для управления планами, предпочтительно использовать "обёртки" класса `Plan` в том числе для Redis. Но код приложения волен использовать все возможности классов модуля Redis для PHP, например:
```php
# take Redis object via ::open(..) method:
$redis = Plan::open('cache', 'main')['dc']->conn;
# or this way, for current ware (shortest code):
$redis = Plan::cache_obj('dc')->conn;
# and for selected ware 'main':
$redis = Plan::cache_obj(['main', 'dc'])->conn;
# or this way
$redis = Plan::cache_obj(['main'])->dc->conn;
# use redis.so module Classes/Methods:
echo "This database has " . $redis->dbSize() . " keys\n";
```

Планы `app` могут использовать _только драйвер_ **dc_file**, для них нельзя использовать Redis. Очередность использования планов в ядре такая: cache, gate, jet. Использование `use` возможно только для планов, которые ссылаются на "активированный" план к тому моменту, когда "активируется" план использующий `use`.

Замечание: планируется добавить возможность помещать данные таблиц `memory` и `visitors` реляционных БД, в NO-SQL базы данных.

## Код продуктов

Продукты типа `dev` всегда содержат один контроллер с прототипом имени продукта и суффиксом **"\_c"**. Например, продукт Mercury содержит один контроллер **mvc/mercury_c.php**. Такие продукты не используют SKY-Gate. Продукты `prod`, могут содержать множество контроллеров с префиксом **"c\_"**, используют SKY-Gate, и могут подстраивать свои endpoints с помощью _Coresky_ _rewrites_.

Все продукты, могут использовать автозагрузку классов, аналогичную основному приложению. Код может находиться в папках **mvc** и **w3**. Если некоторый класс не найден в коде продукта, поиск будет продолжен в коде основного приложения и экспортируемых классах. Так, например Earth-ware использует класс `Parsedown`.

## Ware как средство дизайна

С помощью ware типа view, можно добавлять альтернативные стили для SKY-приложений. При этом, файлы Jet, могут располагаться в любом месте файловой системы. Список стилей можно получать так:
```php
$styles = [];
foreach (SKY::$plans as $key => $val) {
    if ('main' == $key || 'view' == $val['app']['type'])
        $styles[] = $key;
}
```

Выбранный пользователем стиль, можно сохранять, например, в `$user->v_style`, а активировать выбранный стиль в системе так:

```php
Plan::$view = $user->v_style ?: 'main';
# or.. (if production ware used):
if ('main' == Plan::$view && $user->v_style)
    Plan::$view = $user->v_style;
```

## Метод Rare::cache

Метод `Rare::cache(..)`, используется при работе оператора Jet `@cache(..) .. ~cache`, использует план **'cache'**. В этом методе, ttl может быть параметром метода или использовать TTL указанный в БД: `$sky->s_cache_sec`. Для оператора Jet, также, автоматически добавляется префикс **jet_**, хотя в определении плана по умолчанию, указано: время жизни кэша - бесконечность и нет префикса. Пример использования по схеме @cache(..) .. ~cache в Jet:
```php
<?php

if (Rare::cache('the_ob')): /* TTL will takes from $sky->s_cache_sec */ ?>

    This contents goes directly to output buffer

    <?php echo sqlf('+select txt from article where id=9') ?>

    This line after SQL query..

<?php Rare::cache(); endif ?>
```
Этот метод, также, можно использовать для обычной схемы кэширования. Пример использования метода `Rare::cache(..)` для кеширования SQL запроса:
```php
$users = false;
$cfg = [
    'cache', # plan name
    'users', # cache name
    'sql_', # prefix for name (overwrite default plan's prefix)
];
# 600 - 10 minutes TTL
$serialized = Rare::cache($cfg, 600, function() use (&$users) {
    return serialize($users = sqlf('@select * from $_users'));
});

$users or $users = unserialize($serialized);
```

## Автозагрузка из папки vendor

Автозагрузчик _composer_ можно добавить в файл **bootstrap.php**:
```php
require 'vendor/autoload.php';
```

Но лучше сделать вызов `Plan::vendor()` из `::head_y(..)` контроллеров, моделей или общего контроллера. Это сделает код более производительным:
```php
<?php

use Some\Vendors\Classes;

class common_c extends Controller
{
    function head_y($action) {
        Plan::vendor();
        . . .
        # in other controller you must return parent
        # return parent::head_y($action);
    }
    ...
}
```

Этот метод регистрирует автозагрузчик _composer_ с помощью кода `require 'vendor/autoload.php'`, затем отменяет регистрацию, но запоминает хендлер автозагрузчика. Всей автозагрузкой будет управлять автозагрузчик _Coresky_: если ищется класс в глобальной области видимости или пространство имен в имени класса соответствует используемому в _Coresky_ - приоритетно, поиск будет осуществлять автозагрузчик _Coresky_, иначе,  приоритет в поиске класса будет отдан автозагрузчику _composer_.

***

## SKY Applications, Wares Folder, and Versioning

SKY applications can freely use code from the **_vendor_** folder. The **_wares_** folder can store product code that can be downloaded from a global repository, similar to _composer_ packages. Currently, the main _Composer_ repository is used for storing products under the **coresky** account. Products are code for reuse, intended for specific or any SKY applications. **prod** type products can represent fully functional **embedded sub-applications** with controllers, configurable addressing, models, and view templates, which is not provided by the _composer_ control system. **dev** type products are always intended for any SKY application; they are essentially just plugins for DEV-tools. Products are not classified by manufacturer (like code from the **_vendor_** folder) and have names according to the regular expression: `\w+`, for example "**mercury**". The product name is determined by the folder it's located in, for example: **wares/mercury**.

In _Coresky_, full action addressing includes the ware name: `ware.controller.action`. The main application always has the ware name - **main**. Production products are similar to Zend/Laminas framework modules, but _Coresky_ attempts to apply a full set of measures for successful reuse of functional code. This includes product installation using dev-tool, which may include initial initialization or integration of products into the main application. Special techniques for product interaction, etc.

All SKY applications have names with the suffix "**SKY.**" and a version, for example "**ἄλφα.0.7798.AB.SKY.**". If a product is intended for a specific SKY application, it contains a _target_ pointer in its **app** plan, for example: `'target' => 'AB.SKY.'`. The _Coresky_ code version is written in `SKY::CORE` and each SKY application version depends on a specific _Coresky_ version. Some individual _Coresky_ classes may also have their own version, for example: `Jet::version`.

Precise version control for products is absent, unlike _composer_ packages. Therefore, once downloaded and configured, a product for a SKY application must be saved together with the application code, as well as the _Coresky_ code. This won't cause inconvenience, as the size of additional code is minimal. In the global product repository on the site https://coresky.net/, only the latest version of each product is stored. Special methods for updating products in SKY applications are possible, with conditional version control based on the product upload time to the repository. Various notifications about critical errors in old products and SKY applications are also possible.

_Coresky_ code (and applications) has its own versioning system based on a simple real number, but the standard versioning system can be used in parallel. If there are four digits after the decimal point, an alpha version (current development) is implied; if three - a beta version. Release candidates and stable versions have 1 or 2 numbers after the decimal point. It's suggested to mark stable versions like "vanity" car license plates using repeating numbers, for example 3.3 or 5.88, and release candidates with zero at the end, for example 1.0 or 2.10. If the code has obvious deficiencies, the version should be less than one, and the first release candidate is always 1.0.

## Application Code Structure

Execution of web scripts begins in the **index.php** file, which "lies" in the "**public**" folder, but this folder can have any name. It's set in the **WWW** constant in the **var/cache/sky_plan.php** file. This folder can be named differently in DEV and PROD; the **moon.php** installer takes this circumstance into account. In **bootstrap.php**, the **DIR** constant is defined - the main application directory pointing one level above **WWW**. All SKY application scripts execute from this directory, and hereinafter all other paths will be specified relative to this directory. Standard **public/index.php** file code:

```php
<?php

define('START_TS', microtime(true));
require __DIR__ . '/../bootstrap.php';
new HEAVEN; # write here `new SKY` for console scripts
```

Sample **bootstrap.php** code:
```php
<?php

define('DIR', __DIR__);
chdir(DIR);
define('EXTRA', 0); # 0 - off, 1 - on
define('DIR_S', 'vendor/energy/air');
define('DIR_M', 'main');
# for blue/green deploy:
# define('DIR_M', is_file('.blue') ? 'blue' : 'green');

require DIR_S . '/sky.php';
```

Standard **public/.htaccess** code for Apache:

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php         [L,QSA]
```

Application code is usually placed in the **main** folder, but this folder can also have any name. You can easily organize _blue-green_ deployment for _SKY applications_ by creating two copies of application code. The name of this folder is always contained in **DIR_M**. The application **app** plan always points to this folder, and the _ware_ is always called **main**, despite the fact that the folder name may differ from **main**.

The _Coresky_ code location is written in **DIR_S** and it can be located anywhere, for example in **vendor/energy/air**. The **DIR_S** folder can also point to the same place as **DIR_M**. This means that application code can be located in one folder together with _Coresky_ code.

Products are located in the **wares** folder - a fixed name. However, two folders are provided for products; the second can be located anywhere. Its location is written in the developer tools. When installing the _composer_ package **"coresky/hole"**, its initial value is **vendor/coresky**.

The location of other folders is determined by plans and they can be located anywhere. If a plan is not defined, then the location is determined by the default plan. The documentation uses standard folder names, but it must be remembered that _many folder names may differ_.

## Coresky Plans

Using _Coresky_ plans, you can change the location of application entities, add visualization styles, connect products to applications, or configure cache. Computer file systems or NoSQL databases can be used as "engines" for plans. In the application configuration file **main/config.yaml**, in addition to defining connections to relational databases, you can also define plans in `core/plans`, for example:

```yaml
core:
  plans:
    jet: {path: var/some/place}

# Default standard plan values for the main application (ware=main):
    app: {path: $DIR_M} # application code
    view: {path: $DIR_M/mvc/view} # Jet views
    cache: {path: var/cache} # clearable cache
    mem: {path: var/mem} # stored generated data, e.g., Globals reports
    jet: {path: var/jet} # compiled templates
    gate: {path: var/gate} # compiled controllers
```

For **'app'** plans, _path_ is always set automatically based on the DIR_M constant value for applications, or a pointer to the folder for wares from where installation was performed. Products in their **config.yaml** file can have their own definitions of the listed plans or inherit application plans. Both SKY applications and connected products **can have their own plan names** for their code to work. Mainly, these are various types of cache. For plans whose driver is not specified, _dc_file_ is used by default. The **path** field is mandatory for any plan. Configurations may contain the following fields:

* **path** - path to files or records in NoSQL DB
* **pref** - name prefix, empty string by default
* **ttl** - cache lifetime in seconds, -1 by default (infinity)
* **driver** - driver, _dc_file_ by default
* **dsn** - for connecting drivers using dsn
* **use** - use the connection of another plan that uses a non-standard driver. By default - empty string, main _dc_file_ object

Additional configuration fields for **'app'** plans:
* **type** - view/dev/prod - mandatory field for products. Not used in ware=main main application description
* **require** - required classes. Ware won't be installed if specified classes are not found
* **target** - target application. If absent, the ware is intended for all SKY applications
* **databases** - field for describing own connections to relational databases in connected products
* **flags** - boolean product properties: array of identifiers written separated by spaces

Fields for **'app'** plans in selected product configurations (**main/wares.php** file):
* **tune** - prefix for configurable addressing of "prod" type products. May be absent (use without prefix). If the product supports (not necessarily required) configurable addressing, then **flags** must contain the "_tune_" identifier

In systematized wares/plans, an associative array is saved in the **var/cache/sky_plan.php** file, where the top-level keys are product names. The main application (ware=main) contains identifiers that are not plans, which contain information for the _Coresky_ core to work:

* **rewrite** - combined rewrite code
* **class** - exported classes, where the key is the class name, value is the ware name where it's defined. Can be cross-used by products. Usually 0|1 class from the **w3** folder per product is specified here for its initialization
* **ctrl** - complete list of controller proto-names (key) indicating the ware (value) where they're defined. If prod-ware is used with a prefix for configurable addressing, the key of this array contains "prefix/controller_proto_name", for example, `'my-board/topic' => 'forum'`, second example: `'u/*' => 'upload'`

![Coresky wares](https://github.com/energy-coresky/air/blob/master/etc/img/wares.png?raw=true)

## Combined Code Usage

Within one prod-ware, controller names are unique, but different wares can contain matching controller names. Each script flow can only use one master controller, and the application's common controller **main/mvc/common_c.php** is always used. Therefore, matching controller names are not a problem. In such a situation, you must configure an addressing prefix for the product and use rewrite, example:

```php
if ($cnt && 'my-board' == $surl[0]) {
    common_c::$tune = array_shift($surl);
    $cnt--;
}
# sample: http://example.com/my-board/topic?id=1
# where "my-board"-prefix, "topic"-controller-proto-name, "id"-action-proto-name
```

In the common controller, you can define constants for use in product code. Example for a product named "**forum**":
```php
<?php

class common_c extends Controller
{
    const FORUM_USERS_LOGO = 15;
    . . .
```

The value of such constants can be received in the product code:
```php
<?php

class c_topic extends Controller
{
    function a_list() {
        echo MVC::$cc::FORUM_USERS_LOGO;
    }
}
```

Also, static properties of the common controller `MVC::$cc` can be used, but this is less preferable than constants, because they can be overwritten. If several products use similar constants, you can follow a naming scheme, for example: `FORUM_USERS_LOGO`, `FORUM_USERS_CAP`, `UPLOAD_SRC`, `UPLOAD_MAX_BYTES`, etc. This naming rule is not mandatory, but convenient.

The main application code can use controller actions from products via `MVC::handle(..)` and import their views/blocks via `@view(..)`, `@each(..)` directives in Jet templates. Product code, in turn, can import views/blocks from the main application code or other products. After installing a product, if it contains classes in the **w3** folder, you need to set a similar class in the application plan **app**, as an export (meaning the export section in **config.yaml** will indicate the product name):

```yaml
core:
  plans:
    app:
      class: # export, product code in w3 folder, e.g. User class
        User: some_ware # 'some_ware' is the name of the connected product
        Shop: shop # second sample
```

Products (as well as the main application) can have their own autoloader. Such autoloading from the **mvc** and **w3** folders occurs in a special order: first in the product code where the search was launched, then in the main application code, then in other products; exporting classes of these products. The same class can be defined in the application and in the connected product. In this case, application code classes take precedence. Similarly, a class can have one definition within a product and a different definition exported by the product, in which case the product's own classes take precedence.

For product installation and code connection management, a visual utility is used, which is part of the development tools. There you can see systematized plans and select products for connection to the application.

## Plans and NoSQL Databases

For faster response, plan information can be placed in RAM using Redis. The **cache** plan parameters are needed to create the **sky_plan.php** file, therefore plan values should be specified in **bootstrap.php**, not in **config.yaml**:

```php
# use Redis
SKY::$plans['cache'] = ['path' => 'L/cache', 'driver' => 'redis', 'dsn' => 'localhost'];
SKY::$plans['gate'] = ['path' => 'L/gate', 'use' => 'cache']; # use the same single connection
SKY::$plans['jet'] = ['path' => 'L/jet', 'use' => 'cache']; # use the same single connection
```

DSN syntax: `hostname:port:password`, but if the port is standard and there's no password, it's sufficient to specify only the hostname or IP. For plan management, it's preferable to use `Plan` class "wrappers" including for Redis. However, application code is free to use all capabilities of PHP Redis module classes, for example:

```php
# take Redis object via ::open(..) method:
$redis = Plan::open('cache', 'main')['dc']->conn;
# or this way, for current ware (shortest code):
$redis = Plan::cache_obj('dc')->conn;
# and for selected ware 'main':
$redis = Plan::cache_obj(['main', 'dc'])->conn;
# or this way
$redis = Plan::cache_obj(['main'])->dc->conn;
# use redis.so module Classes/Methods:
echo "This database has " . $redis->dbSize() . " keys\n";
```

`app` plans can use _only the_ **dc_file** _driver_; Redis cannot be used for them. The order of plan usage in the core is: cache, gate, jet. Using `use` is only possible for plans that reference an "activated" plan by the time the plan using `use` is "activated".

Note: it's planned to add the ability to place `memory` and `visitors` table data from relational DBs into NO-SQL databases.

## Product Code

Products of type `dev` always contain one controller with the product name prototype and suffix **"_c"**. For example, the Mercury product contains one controller **mvc/mercury_c.php**. Such products don't use SKY-Gate. `prod` products can contain many controllers with the **"c_"** prefix, use SKY-Gate, and can adjust their endpoints using _Coresky_ _rewrites_.

All products can use class autoloading similar to the main application. Code can be located in **mvc** and **w3** folders. If a class is not found in product code, the search will continue in main application code and exported classes. For example, Earth-ware uses the `Parsedown` class.

## Ware as a Design Tool

Using view type wares, you can add alternative styles for SKY applications. At the same time, Jet files can be located anywhere in the file system. You can get a list of styles like this:

```php
$styles = [];
foreach (SKY::$plans as $key => $val) {
    if ('main' == $key || 'view' == $val['app']['type'])
        $styles[] = $key;
}
```

The style chosen by the user can be saved, for example, in `$user->v_style`, and the selected style can be activated in the system like this:

```php
Plan::$view = $user->v_style ?: 'main';
# or.. (if production ware used):
if ('main' == Plan::$view && $user->v_style)
    Plan::$view = $user->v_style;
```

## Rare::cache Method

The `Rare::cache(..)` method is used when working with the Jet `@cache(..) .. ~cache` operator, uses the **'cache'** plan. In this method, ttl can be a method parameter or use the TTL specified in the DB: `$sky->s_cache_sec`. For the Jet operator, the **jet_** prefix is also automatically added, although in the default plan definition it's specified: cache lifetime - infinity and no prefix. Example of using the @cache(..) .. ~cache scheme in Jet:

```php
<?php

if (Rare::cache('the_ob')): /* TTL will take from $sky->s_cache_sec */ ?>

    This content goes directly to output buffer

    <?php echo sqlf('+select txt from article where id=9') ?>

    This line after SQL query..

<?php Rare::cache(); endif ?>
```

This method can also be used for the usual caching scheme. Example of using the `Rare::cache(..)` method for caching SQL queries:

```php
$users = false;
$cfg = [
    'cache', # plan name
    'users', # cache name
    'sql_', # prefix for name (overwrite default plan's prefix)
];
# 600 - 10 minutes TTL
$serialized = Rare::cache($cfg, 600, function() use (&$users) {
    return serialize($users = sqlf('@select * from $_users'));
});

$users or $users = unserialize($serialized);
```

## Autoloading from Vendor Folder

The _composer_ autoloader can be added to the **bootstrap.php** file:
```php
require 'vendor/autoload.php';
```

But it's better to make a `Plan::vendor()` call from controllers' `::head_y(..)`, models, or the common controller. This will make the code more performant:

```php
<?php

use Some\Vendors\Classes;

class common_c extends Controller
{
    function head_y($action) {
        Plan::vendor();
        // ...
        # in other controller you must return parent
        # return parent::head_y($action);
    }
    ...
}
```

This method registers the _composer_ autoloader using the code `require 'vendor/autoload.php'`, then unregisters it but remembers the autoloader handler. All autoloading will be managed by the _Coresky_ autoloader: if a class is being searched in the global scope or the namespace in the class name corresponds to that used in _Coresky_ - priority search will be performed by the _Coresky_ autoloader, otherwise priority in class search will be given to the _composer_ autoloader.
