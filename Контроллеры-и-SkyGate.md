В SKY-приложениях, классический роутинг отсутствует. Первых два параметра адреса запроса, определяют соответственно активный контроллер и действие в нем (метод контроллера). Если нужно, эту простую схему, можно изменить под любые требования системы адресации с помощью **реврайтов Coresky**. Для фильтрации, подготовки и ограничений внешних входных данных (в том числе postfields и "сырых" входящих данных приложений), используются небесные врата - **SkyGate**. Управление вратами производится с помощью удобной визуальной утилиты. Файлы контроллеров приложений компилируются также как и файлы представлений, и исполняются из папки **_var/gate_**. Компилированные файлы содержат оригинальный код контроллеров (код программиста из папки _mvc_), дополненный наследниками класса **_Guard_** (для врат), код в которых генерируется автоматически из данных полученных на этапе визуального редактирования.

![The gate](https://github.com/energy-coresky/air/blob/master/etc/img/gate.png?raw=true)

## Контроллеры и URL
Части семантических URL и query string, доступны в SKY приложениях сплошным потоком из `$sky->_0`, `$sky->_1` и т.д., смотрите рисунок:

![URI parts](https://github.com/energy-coresky/air/blob/master/etc/img/uri.png?raw=true)

Часть URL | Описание
:----- | :-----
1\. указатель языка и/или мобильной версии | присутствуют при необходимости
2\. субдомен  | то-же самое
3\. домен  | имеется всегда, главная часть общего адреса запроса
4\. путь к проекту  | константа PATH на продакшн обычно имеет значение "/", т.е. эта часть URL не используется. Но на DEV удобно помещать проекты в под-папки одного виртуального сервера, поэтому PATH обычно содержит имя проекта и папку **www**, ту которая подразумевается корнем HTTP сервера на продакшн. Она также часто называется **public** или **public_html**. В SKY-приложениях, ее можно переименовать как угодно.
5\. семантическая часть URL  | $sky->surl, если не FALSE, то содержит части семантического URL. Его первые части могут определять контроллер, и возможно, действие (если не первый ключ query string). Для URL на рисунке выше, можно создать мастер контроллер **c\_page.php** и действие в нем **a\_act()**.
6\. строка запроса  | Query String, все что после знака вопроса, заполняет массив $_GET в ядре PHP. При использовании семантических URL, может отсутствовать. Если отсутствует семантическая часть URL, то первые ключ-значение из $_GET, определяют соответственно контроллер и действие.

В Coresky, любая обработка web-запроса _обычно_ задействует два контроллера: мастер и общий. Хотя использование общего контроллера можно отключить совсем, если определить пустые методы `head_y(..)` и `tail_y(..)` в мастер-контроллере. Класс _любого_ контроллера **всегда** наследует абстрактный класс **Controller**:
```php
<?php

class c_page extends Controller
{
    function head_y($action) {
    }
    . . .

    function tail_y() {
    }
}
```

Большинство имен контроллеров в Coresky приложениях, являются прото-именами данных из `$sky->_0` с префиксом **c\_**. Необходимо учитывать, что в случае использования **rewrite**, данные в `$sky->_0` могут быть изменены в сравнении с внешним адресом запроса. Уточнение относительно семантического URL или query-string выполняется в SkyGate: для первого варианта установите чекбокс "Address has semantic part" и/или оставьте пустым поле "значение ключа". Контроллеры могут иметь три типа действий. Любые такие действия могут подготавливать переменные для шаблонов Jet или выполнять `echo` в STDOUT:
* **top-view** - мастер действия, выполнение которых активируется непосредственно ядром, они всегда запускаются первыми. Такие действия не имеют смысла в общем контроллере. Только для этих действий настраиваются врата и только в них передаются внешние данные запроса из SkyGate.
* **sub-view** - дополнительные действия, активация которых происходит с помощью функции `view(..)` или директивы Jet **@view(..)**. Возможно использовать вложенные вызовы.
* **blk-view** - действия активируются при использовании функционала блоков Jet, имеющих указатели на хендлеры. Эти действия не создают объект класса MVC, в отличие от двух предыдущих.

Для реализации web-интерфейса "Development tools", код Coresky содержит контроллер **w2/dev_c.php**, который может быть задействован только при `DEV==true`. Этот контроллер не использует реврайты или SkyGate, но использует трейт `use HOOK_D;`. Код этого трейта дополняет код контроллера стандартными действиями. Например для отображения страницы _"crash"_, если произошло фатальное завершение работы скрипта.

SKY-приложения, обычно имеют два контроллера с фиксированными именами и постфиксом:
* **c\_**`$sky->_0`**.php** - мастер контроллеры с префиксом; 
* **_default\_c.php_** - мастер контроллер с фиксированным именем, всегда использует трейт `use HOOK_D;`
* **_common\_c.php_** - общий контроллер, всегда использует трейт `use HOOK_C;` Его методы могут быть вызваны перед (и после) вызовом любого мастер действия **top-view**.

Необходимость специального мастер контроллера **_default\_c.php_** обусловлена тремя причинами:
* действие `default_c::empty_a` определяет главную страницу, которая имеется в любом web-приложении;
* этот контроллер использует `use HOOK_D;`, который дополняет код стандартными действиями. Наличие которых необходимо и достаточно для большинства приложений;
* прото-имена **top-view** действий в этом контроллере соответствуют `$sky->_0`. Представьте, что необходимо простое действие для адреса http://example.net/test. Чтобы не делать отдельный маленький контроллер **c\_test.php**, можно создать действие `default_c::a_test`. Наличие этого контроллера даёт возможность для выбора: создавать или нет отдельный контроллер для действия. Также, действие `default_c::default_a()` возможно определить только в этом контроллере.

Если, в общем случае, прото-имена контроллеров соответствуют `$sky->_0`, то прото-имена действий соответствуют `$sky->_1` (кроме действий в default_c и dev_c). Также имеются действия с фиксированными именами и постфиксом а не префиксом:

* **a\_**`$sky->_1` и **j\_**`$sky->_1` - мастер действия с префиксом.
* **empty\_a** и **empty\_j** - активируются, когда `$sky->_1` равно пустой строке
* **default\_a** и **default\_j** - здесь "default" означает "всё остальное". Если необходимое действие не определено в контролере, но определено дефолтное, то оно будет задействовано.

Если определено действие `default_c::default_a()`, то оно будет активировано для всех (любых) не CSN-AJAX запросов, для которых не будет найдено действие среди других определенных действий в других существующих контроллерах. Если имеется контроллер **_c\_list.php_** и действие `default_c::a_list()`, то последнее никогда не будет активировано. Ядро, всегда приоритетно пытается задействовать контроллер с префиксом.

В примерах Coresky приложений, часто используется реврайт, который задействует контроллер **_c\_main.php_** с методом `empty_a()` для главной страницы приложения. В этом контроллере, также рекомендуется размещать CSN-AJAX действия, которые должны быть доступны с различных страниц приложения (там где явно требуется указать контроллер, а не относительно, использовать "свой" контроллер).

Общий контроллер **_common\_c.php_**, в отличие от других, не компилируется и исполняется из плана приложения, папки **main/mvc**, а не **var/gate**. Этот контроллер не содержит actions с пре/постфиксами **_"a"_**, **_"j"_**, но содержит методы `head_y($action)`, `error_y()`, `tail_y()`, генерирующие переменные для layout (кроме `error_y()`). Объект этого контроллера находится в `MVC::$cc`, а объект мастер контроллера в `MVC::$mc`. Вышеуказанные три метода, могут присутствовать и в мастер контроллерах, и из них можно вызвать соответствующие методы общего контроллера с помощью `parent::`. С помощью метода `error_y()`, можно настроить представление мягких ошибок (таких как 404) для всего приложения в общем контроллере или части приложения в мастер контроллерах. Также, в общем контроллере, удобно размещать **sub-view** и **blk-view** действия, которые должны быть доступны из разных мастер контроллеров.

Запуск **sub-view** и **blk-view**, всегда производится с помощью метода `MVC::handle(..)`, как и поиск custom-директив для компилятора Jet. Этот метод, вначале пытается найти и запустить действие в "своём" мастер контроллере, в том, где был произведён запуск **top-view**. Если действие не найдено, то поиск продолжается в общем контроллере.


## Специальные методы контроллеров

Контроллеры SKY-приложений содержат различные методы с однобуквенными префиксами и постфиксами, которые имеют специальное значение. Но только для **top-view** действий, использующих **_"a"_** и **_"j"_** будет сгенерирован код SkyGate в компилированных контроллерах.

Префикс или постфикс | Описание
:----- | :-----
a | **top-view**: обычные action, какие имеются в большинстве популярных фреймворк, в том числе Laravel. Могут обрабатывать, в том числе, ajax запросы (но не CSN-AJAX)
j | **top-view**: специальные action для обработки CSN-AJAX, в котором имеется много дополнительного функционала для упрощения разработки. `$sky-fly == 1` для этого случая. Помимо того, что должны присутствовать HTTP заголовки _X\_Action\_J_ и _X\_Requested\_With_ == _xmlhttprequest_, в запросах, всегда отсутствует семантическая часть адреса, и метод HTTP запроса всегда POST.
x | **sub-view**: методы с префиксом x предназначены для действий sub-представлений. Префикс x назначается по умолчанию, если явно не указан никакой другой. Такие действия могут быть определены и в мастер и в общем контроллерах.
r | sub-view или block действия, включающие механизм RED-LABEL.
y | методы `head_y($action)`, `tail_y()`, `error_y()` могут быть определены и в мастер и в общем контроллерах. Методы `head_y($action)`, `tail_y()` выполняются соответственно до и после мастер-действия. Код в этих методах является общим для всех действий контроллера или всех действий приложения. Переменные в возвращенном массиве из этих методов, будут присвоены `MVC::$_y` и отражены, как правило, в _layout_. Если однобуквенный префикс явно не указан, в компилированном шаблоне Jet будет применен префикс `$y_`.
b | **blk-view**: рекомендуемый префикс для действий блоков Jet. Но для блоков, как и для **sub-view**, могут использоваться и другие буквы латинского алфавита. Для блоков нельзя использовать  буквы, которые используются для действий **top-view**. Нельзя также использовать буквы **"e"** и **"k"**, - первая используется для переменных итераторов-eVar, а вторая для переменных из `SKY::$vars`. Таким образом, доступные для блоков и sub-представлений буквы: **b**, c, d, f, g, h, i, l, m, n, o, p, q, **r**, s, t, u, v, w, **x**, z

Шпаргалка для быстрого ориентирования, **top-view flow**:

![MVC flow](https://github.com/energy-coresky/air/blob/master/etc/img/mvc.png?raw=true)

Выполнение кода начинается с передачи управления методу `::head_y(..)` мастер контроллера. Если этот метод не определен, то родительский метод `Controller::head_y(..)` запустит аналогичный метод общего контроллера. После этого запустится код SkyGate и только, если не было ошибок, управление будет передано мастер действию, смотрите код `MVC::top()`. Такая архитектура нивелирует понятие "_MiddleWare_" и позволяет очень гибко корректировать протекание запроса на всех уровнях. В `common_c::head_y(..)`, можно инициализировать класс USER, произвести проверку CSRF и выполнить прочие подобные действия. А в `common_c::tail_y()` в некоторой позиции обычно написано:
```php
    if (!MVC::$layout)
        return;
    // далее следует основная генерация переменных для layout
```
Для мастер действия `c_somecontr::a_someact(..)`, ядро автоматически предустановит шаблон представления `somecontr.someact`, это подразумевает имя файла шаблона "**\_somecontr.jet**" и маркер **.someact**, читайте подробнее в документации о шаблонизаторе Jet. Предустановка файла layout обычно выполняется в `common_c::head_y(..)` кода приложения. В SKY-приложениях, довольно редко приходится изменять предустановленные layout и body шаблоны Jet, так как возможно создавать алиасы для маркеров. Но изменить предустановленный _layout_ можно с помощью **MVC::$layout** и _body_ с помощью **MVC::body(..)**

С помощью действий **sub-view**, можно изолировать части визуализаций, с целью их использования на разных страницах веб-приложения или повторения на одной странице. А мощная система манипулирования блоками кода представлений шаблонизатора Jet, позволяет производить специальные действия **blk-view** для визуализации блоков.

## Трейты HOOK_C и HOOK_D

Как упоминалось ранее, трейт `HOOK_D` содержит стандартные действия. Их можно переопределить, но они могут быть полезны для большинства веб-приложений:
* **::a_crash()** - страница для визуализации фатальных ошибок. Используется в том случае, если без редиректа корректно отобразить ошибку невозможно из-за наличия непредвиденных данных в _STDOUT_;
* **::a_etc(..)** - позволяет загружать файлы под управлением реврайтов. Активно используется в "dev-tools", но метод полезен и на продакшн;
* **::j_init(..)** - после создания новой сессии, Coresky пытается сделать CSN-AJAX запрос, подтверждая, что клиент обрабатывает _javascript_. Выполняя эту цель, попутно на backend передается разрешение монитора и _Timezone_ из браузера клиента. Если, после создания сессии произошел вызов этого действия, то можно предполагать что мы имеем дело с реальным человеком. Если это бот, то по крайней мере не простой, а такой, который умеет обрабатывать _javascript_.

Трейт `HOOK_C` содержит хуки для настройки ядра Coresky:
* **::langs_h()** - используется в многоязычных веб-приложениях;
* **::rewrite_h(..)** - запускается всякий раз перед вызовом `MVC::top()`
* **::head_h()** - используется совместно с `HOOK_D::j_init(..)`;
* **::user_h(..)** - используется для создания объекта класса `User`;
* **::dd_h(..)** - вызывается всякий раз после создания соединений с реляционными базами данных;
* **::make_h(..)** - вызывается для генерации кода "first-run";

Хуки трейта `HOOK_C` позволяют перестраивать ядро Coresky таким образом, что имеется возможность создавать приложения произвольных типов: от микросервисов и API до сложных многоязычных веб-приложений. Подробная информация о методах трейтов имеется в документации, в соответствующих разделах.

## Коротко о SkyGate

Визуальная утилита, сохраняет конфигурацию врат в хеш-массиве, в файле **_main/gate.php_** (который является частью кода приложения), а компилятор файлов контроллеров, подобно компилятору шаблонов Jet, использует эту информацию и дополняет код контроллеров автоматически сгенерированным кодом врат. Этот код, утилитой SkyGate, предоставляется "на лету", во время редактирования.

Если в SKY-приложении открыть страницу, для которой не существует действие, - будет показана 404 ошибка. Но если создать пустое действие и попытаться открыть такую страницу, будет показана ошибка SkyGate и предложено настроить врата (только в режиме DEV):

![Gate error](https://github.com/energy-coresky/air/blob/master/etc/img/gate2.png?raw=true)

Для действий **_j_** HTTP метод фиксирован POST и выбирается утилитой автоматически, они не могут содержать семантическую часть в адресе запроса. 

Для действий **_a_** HTTP методы необходимо выбрать руками. Если семантическая часть адреса запроса, содержит две или более составляющих - просто не заполняйте ключи в параметрах или используйте чекбокс "address has semantic part".

Для переменных внешних данных, нужно использовать регулярные выражения. Такие параметры (но не постоянные) передаются из врат в мастер-действия через массив PHP. Для одного параметра используется одна переменная, но их можно объединить в массив или объект, если определить "key name / value name". Для частей запроса которые могут присутствовать, но могут и отсутствовать во входных данных, можно использовать чекбокс NS (Not Strict).

## Преимущества SkyGate

1. Для поиска роутера, подходящего к каждому HTTP запросу, всегда тратится процессорное время. SKY-Gate лишен этого недостатка, за исключением того, что подобное использование ресурсов, может быть необходимо для осуществления Coresky rewrites. Однако, часто, без реврайтов можно обойтись и алгоритм их работы более быстр.

2. Роутеры могут определять доступные HTTP методы и осуществлять фильтрацию данных в адресной части запроса, но не для postfields. SKY-Gate способен делать фильтрацию postfields, а также, концептуально, осуществлять полный комплекс мер по подготовке, фильтрации и т.д. любых входных данных. Код SKY-Gate генерируется один раз автоматически, во время компиляции контроллеров приложений. Рутинное программирование заменено визуальной настройкой с помощью веб-интерфейса, это предпочтительно.

3. Реврайты Coresky, которые являются логическим продолжением SkyGate, намного эффективнее решают сопутствующие проблемы адресаций в веб-приложениях (читайте ниже), чем это делается в системах с классическими роутерами. Хорошо, когда алгоритмы и процессор, "напрягаются" на DEV, а не на продакшн.

## Red label

Этот механизм полностью игнорируется на продакшн, а в режиме DEV, имеется возможность отключить часть кода и вместо его представления, показать на странице блоки &lt;DIV&gt; с красным фоном и именем метки. Это бывает полезно во время разработки, когда мешает js-код, осуществляющий запросы на внешние ресурсы: счетчики, информеры, код Google analytics или в других подобных случаях.

## Возвращаемые из контроллеров значения

Как упоминалось выше, возвращенный массив из методов `head_y($action)`, `tail_y()`, будет присвоен `MVC::$_y` (переменные _layout_). Если массив возвращается из действий **_a_**, **_j_** или **_x_** (действия _subview_), он будет добавлен к `$mvc_instance->_v` (переменные _body_).

Если вернуть `null` - это не произведет никаких специальных действий.

Возвращенная строка из `$mvc_instance->tail_y()` установит новый `MVC::$layout`, а из других методов установит `$mvc_instance->body`.

Возвращенный integer, например `return 404;` активирует "мягкую" ошибку приложения.

`return true;` - присвоит пустую строку и _body_ и _layout_. `return false;` - присвоит пустую строку только _layout_, смотрите код метода `MVC::set(..)`.

Перед запуском действий в контроллерах, включается буферизация вывода в _STDOUT_ с помощью `ob_start()` поэтому, если нужно выдать большой файл, делать это нужно по схеме:
```php
    function a_action() {
        . . .
        ob_end_clean();
        readfile("bigfile.zip");
        throw new Stop;
    }
```

## Coresky rewrites

Стандартный файл реврайтов, можно сгенерировать набрав в консоле: `sky rewrite`. Эта команда использует первые три реврайта из библиотеки.

Чтобы открыть визуальную утилиту для редактирования и тестирования реврайтов, кликните "**Show map**" в утилите SkyGate. Изменив реврайты, можно "поломать" работу dev-tools, поэтому будьте осторожны с R1 и R2:

![Rewrites](https://github.com/energy-coresky/air/blob/master/etc/img/rw_1.png?raw=true)

При сохранении реврайтов, делается проверка на корректность PHP кода. Кроме того, чтобы актуализировать новые реврайты, нужно нажать "Drop All Cache".

Настроенные реврайты сохраняются в массиве, в файле **_main/rewrite.php_**. Этот файл, как и **_main/gate.php_**, **_main/wares.php_** является частью кода приложения, поэтому используется план **main.app**. Во время генерации файла **_var/cache/sky\_plan.php_**, объединенный код реврайтов, записывается в `SKY::$plans['main']['rewrite']`. Этот код выполняется при каждом не консольном протекании скрипта, в конце конструктора HEAVEN, перед запуском `MVC::top()`. Для анализа внешнего, запрашиваемого адреса, можно использовать переменные:
```php
$cnt # кол-во частей семантического URI
$surl # массив частей семантического URI
$uri # полный URI запроса, необходимо считать что $uri === URI (константа, только чтение)
$sky->_0, $sky->_1 и т.д. # сплошной поток частей запроса (только чтение)
$_GET # query string superglobal array
```
Вместо константы URI, необходимо использовать переменную `$uri`, так как код реврайтов запускается много раз (за один клик), с <u>виртуально измененным адресом</u> запроса для получения карты внешних URI на странице "CORESKY REWRITES MAP". Виртуальное изменение адреса запроса, также делается во время тестов:

![Rewrite map](https://github.com/energy-coresky/air/blob/master/etc/img/rw_2.png?raw=true)

Чтобы сделать реврайт, для записи, необходимо использовать `$_GET` или `$surl` (по ссылке передаётся $sky->surl). Также, если реврайт изменил кол-во частей `$surl` - изменяйте `$cnt`, т.к. анализ этого значения, может понадобиться в последующих реврайтах.

## Типы реврайтов

Реврайты бывают: **терминальные**, **реверсивные**, **аддитивные**, **субстрактные** и **блокирующие**.

**Терминальные** реврайты не осуществляют непосредственно реврайт, но прекращают обработку, так чтобы она не происходила в дальнейших реврайтах. Это позволяет упростить (оптимизировать) код других реврайтов. Пример:
```php
if ('_' == $sky->_0[0]) # no rewrites for dev-tools
    return;
```

**Реверсивные** реврайты, делают такой реврайт, что при их двойном использовании, получаем первоначальный URI. Примеры:
```
пример 1: /1/2/three => /1/three/2 => /1/2/three

пример 2: /x/y/page.html => /x/y/page => /x/y/page.html

пример 3: /dash-surl/x/y => /nodash/x/y => /dash-surl/x/y
```
PHP код для примера 3:
```php
$rw = [
    'dash-surl' => 'nodash',
];
if ($cnt) {
    $rw += array_flip($rw);
    $p =& $surl[0];
    empty($rw[$p]) or $p = $rw[$p];
}
```
Такие реврайты использовать предпочтительно, так как сохраняется каноничность системы адресации (активация действий, как и до реврайта, возможна только по одному URI). К тому же, получение внешнего URI, на странице "CORESKY REWRITES MAP", гарантировано происходит только в 2 шага и без использования теста.

**Аддитивные** реврайты позволяют активировать контроллер/действие более чем по одному URI:
```php
if ($cnt && 'x' == $surl[0])
    $surl[0] = 'ctrl';
# can reach c_ctrl::... via two URI:
# /ctrl/... and /x/...
```
Чтобы получить внешние URI на странице "CORESKY REWRITES MAP", для таких реврайтов, нужно верно указать тест-подсказку. Для переменных частей URI, в тестах, нужно указывать `{цифра}` (где "цифра" - номер переменного параметра) или записывать только начало URI (определяющее контроллер), смотрите примеры в библиотеке. Отсутствие нужного внешнего URI на странице "CORESKY REWRITES MAP" не влияет на работоспособность кода приложения. Но все внешние URI, которые показаны - проходят проверку на реальных реврайтах, с виртуально измененным адресом запроса.

**Субстрактные** реврайты, в основном, выбирают информацию из URI не для адресных целей. Такие реврайты, так-же как и аддитивные, увеличивают количество вариантов URI для активации действий. Примеры PHP кода, можно посмотреть в библиотеке реврайтов в утилите SkyGate:
```
# take language from URI:
/en/ctrl/action => /ctrl/action

# take page number from URI:
/ctrl/page-2/action => /ctrl/action
```
Все тесты должны начинаться с символа **"/"**. Если указать пустую строку - тест не будет использоваться для поиска внешних URI. Если тестов не хватает - можно пустую строку ввести в поле реврайта, но заполнить тест. Это никоем образом не уменьшит производительность на продакшн.

**Блокирующие** реврайты, обычно используются совместно с аддитивными. Они блокируют активацию действия по прямому URI:
```php
if ($cnt && 'ctrl' == $surl[0])
    return $surl[0] = '404';
# cannot reach c_ctrl::... via /ctrl/... URI
```

## Реврайты для production-продуктов и для i18n

Реврайты удобно использовать для wares, чтобы разрешать возможные **коллизии в URI** и именах контроллеров. Представьте ситуацию: имеется Coresky-приложение с множеством контроллеров. Разработчик захотел присоединить production-продукт "Forum" с ещё десятью контроллерами. Контроллер **c_topic.php** имеется и в приложении и в форуме. Нет проблем: если production-продукт умеет работать с изменяемой адресацией, реврайты можно сделать так:
```
/variable-forum-key/topic/action => /topic/action
```
Трейт **_HOOK\_C_**, имеет статические свойства `HOOK_C::$lg`, `HOOK_C::$page`, `HOOK_C::$ware`. В эти переменные, необходимо заносить дополнительную информацию, полученную реврайтами для языка страниц, номера страницы pagination и ware соответственно. Код для получения языка из сематического URL:
```php
common_c::langs_h();
if ($cnt && in_array($surl[0], $sky->langs)) {
    common_c::$lg = array_shift($surl);
    $cnt--;
}
```

## Пагинация
Функция ядра `pagination(..)`, может помочь сделать пагинацию для любого типа адресации. Если, номер страницы необходимо указать в семантической части url, то нужно применить примерно такой реврайт:
```php
if ($cnt > 2 && preg_match("/^page\-\d+$/", $surl[1])) {
    common_c::$page = (int)substr($surl[1], 5);
    array_splice($surl, 1, 1);
    $cnt--;
}
```
Код выше модифицирует массив `$surl` и заносит номер страницы в `common_c::$page`. Если это проделано для страницы, где пагинация не используется, то код backend должен дать ответ 404. То-же самое, если пагинация используется, но указан несуществующий номер страницы. В будущем, этот функционал будет внесен в SkyGate, а сейчас это можно проделать разными способами. Например, сделать проверку так:
```php
<?php

class common_c extends Controller
{
    function head_y($action) {
        . . . # when pagination do not used for the action
        if (false !== self::$page && !$this->test_pagination($action))
            return 404;
    }
    . . .
    function tail_y() {
        . . .
        if (false !== self::$page) # when page not exist
            return 404;
    }
}
```
Заметим, что код в `tail_y()`, необходимо применять для любого типа адресации, например, когда номер страницы указывается в query string. Альтернативно, такую проверку можно делать непосредственно в действии, где используется функция `pagination(..)`.

## Папки `assets` на DEV
В режиме DEV, файлы статики (\*.css и \*.js), могут реально не находиться в папке public. А файлы статики DEV-wares никогда там не находятся, но браузер делает запросы в папку public. Если файл отсутствует, то запрос перехватится index.php, и с помощью реврайтов, Coresky вернет содержимое этих файлов браузеру из папок `assets`.

В самом начале трассировки, всегда можно увидеть урл реального запроса и как он трактуется кодом Coresky после реврайта.

При разработке Coresky, одна копия кода, подключается к нескольким приложениям. Это касается и файлов **sky.js**, **dev.js** и т.д. Поэтому, на DEV, удобно использовать реврайты для файлов статики. По похожим причинам, удобно делать подобную обработку и для файлов статики DEV-продуктов.

***

In SKY applications, traditional routing is absent. The first two parameters of the request address determine the active controller and its action (controller method) respectively. If needed, this simple scheme can be modified to meet any addressing system requirements using **Coresky rewrites**. For filtering, preparing, and restricting external input data (including postfields and "raw" incoming application data), the sky gates - **SkyGate** - are used. Gate management is performed using a convenient visual utility. Application controller files are compiled just like view files and executed from the **var/gate** folder. Compiled files contain the original controller code (programmer's code from the mvc folder), supplemented with descendants of the **Guard** class (for gates), whose code is generated automatically from data obtained during the visual editing stage.

![The gate](https://github.com/energy-coresky/air/blob/master/etc/img/gate.png?raw=true)

## Controllers and URLs

Parts of semantic URLs and query strings are available in SKY applications as a continuous stream from `$sky->_0`, `$sky->_1`, etc., see the diagram:

![URI parts](https://github.com/energy-coresky/air/blob/master/etc/img/uri.png?raw=true)

| URL Part | Description |
|:---------|:------------|
| 1. Language and/or mobile version indicator | Present when necessary |
| 2. Subdomain | Same as above |
| 3. Domain | Always present, the main part of the overall request address |
| 4. Project path | The PATH constant in production usually has a value of "/", meaning this URL part is not used. However, in DEV it's convenient to place projects in subfolders of a single virtual server, so PATH typically contains the project name and the **www** folder, which is assumed to be the HTTP server root in production. It's also often called **public** or **public_html**. In SKY applications, it can be renamed to anything. |
| 5. Semantic URL part | $sky->surl, if not FALSE, contains parts of the semantic URL. Its first parts can define the controller and possibly the action (if not the first query string key). For the URL in the diagram above, you can create a master controller **c_page.php** and an action in it **a_act()**. |
| 6. Query string | Everything after the question mark fills the $_GET array in the PHP core. When using semantic URLs, it may be absent. If the semantic URL part is absent, the first key-value pair from $_GET determines the controller and action respectively. |

In Coresky, any web request processing _typically_ involves two controllers: master and common. Although the use of the common controller can be completely disabled by defining empty `head_y(..)` and `tail_y(..)` methods in the master controller. The class of _any_ controller **always** inherits from the abstract **Controller** class:

```php
<?php

class c_page extends Controller
{
    function head_y($action) {
    }
    // ...

    function tail_y() {
    }
}
```

Most controller names in Coresky applications are proto-names of data from `$sky->_0` with the **c_** prefix. It should be noted that when using **rewrite**, the data in `$sky->_0` may be changed compared to the external request address. Clarification regarding semantic URL or query-string is performed in SkyGate: for the first option, check the "Address has semantic part" checkbox and/or leave the "key value" field empty. Controllers can have three types of actions. Any such actions can prepare variables for Jet templates or execute `echo` to STDOUT:

* **top-view** - master actions whose execution is activated directly by the core, they always run first. Such actions make no sense in the common controller. Only these actions have gates configured and only they receive external request data from SkyGate.
* **sub-view** - additional actions activated using the `view(..)` function or Jet directive **@view(..)**. Nested calls are possible.
* **blk-view** - actions activated when using Jet block functionality with handler pointers. These actions do not create an MVC class object, unlike the previous two.

For implementing the "Development tools" web interface, Coresky code contains the **w2/dev_c.php** controller, which can only be used when `DEV==true`. This controller doesn't use rewrites or SkyGate but uses the `use HOOK_D;` trait. This trait's code supplements the controller code with standard actions. For example, to display the _"crash"_ page if a fatal script termination occurred.

SKY applications typically have two controllers with fixed names and suffixes:

* **c_**`$sky->_0`**.php** - master controllers with prefix
* **_default_c.php_** - master controller with a fixed name, always uses the `use HOOK_D;` trait
* **_common_c.php_** - common controller, always uses the `use HOOK_C;` trait. Its methods can be called before (and after) any **top-view** master action call.

The need for the special **_default_c.php_** master controller is due to three reasons:

* The `default_c::empty_a` action defines the home page, which exists in any web application
* This controller uses `use HOOK_D;`, which supplements the code with standard actions. Their presence is necessary and sufficient for most applications
* Proto-names of **top-view** actions in this controller correspond to `$sky->_0`. Imagine you need a simple action for the address http://example.net/test. Instead of creating a separate small controller **c_test.php**, you can create an action `default_c::a_test`. The presence of this controller provides a choice: whether or not to create a separate controller for an action. Also, the `default_c::default_a()` action can only be defined in this controller.

If, in the general case, controller proto-names correspond to `$sky->_0`, then action proto-names correspond to `$sky->_1` (except for actions in default_c and dev_c). There are also actions with fixed names and a suffix rather than a prefix:

* **a_**`$sky->_1` and **j_**`$sky->_1` - master actions with prefix
* **empty_a** and **empty_j** - activated when `$sky->_1` equals an empty string
* **default_a** and **default_j** - here "default" means "everything else". If the required action is not defined in the controller but a default one is defined, it will be used.

If the `default_c::default_a()` action is defined, it will be activated for all (any) non-CSN-AJAX requests for which no action is found among other defined actions in other existing controllers. If there is a **_c_list.php_** controller and a `default_c::a_list()` action, the latter will never be activated. The core always prioritizes using a controller with a prefix.

In Coresky application examples, a rewrite is often used that engages the **_c_main.php_** controller with the `empty_a()` method for the application's home page. In this controller, it's also recommended to place CSN-AJAX actions that should be accessible from various application pages (where it's explicitly required to specify a controller rather than using the "own" controller relatively).

The common controller **_common_c.php_**, unlike others, is not compiled and executes from the application plan folder **main/mvc**, not **var/gate**. This controller doesn't contain actions with **_"a"_**, **_"j"_** prefixes/suffixes but contains `head_y($action)`, `error_y()`, `tail_y()` methods that generate variables for layout (except `error_y()`). This controller's object is located in `MVC::$cc`, and the master controller object in `MVC::$mc`. The three methods mentioned above can be present in both master and common controllers, and from them, you can call corresponding common controller methods using `parent::`. Using the `error_y()` method, you can configure the representation of soft errors (such as 404) for the entire application in the common controller or parts of the application in master controllers. Also, in the common controller, it's convenient to place **sub-view** and **blk-view** actions that should be accessible from different master controllers.

Launching **sub-view** and **blk-view** is always performed using the `MVC::handle(..)` method, as is the search for custom directives for the Jet compiler. This method first tries to find and launch an action in its "own" master controller, the one where **top-view** was launched. If the action is not found, the search continues in the common controller.

## Special Controller Methods

SKY application controllers contain various methods with single-letter prefixes and suffixes that have special meanings. However, SkyGate code will only be generated in compiled controllers for **top-view** actions using **_"a"_** and **_"j"_**.

| Prefix or Suffix | Description |
|:-----------------|:------------|
| a | **top-view**: regular actions found in most popular frameworks, including Laravel. Can handle ajax requests (but not CSN-AJAX) |
| j | **top-view**: special actions for handling CSN-AJAX, which has lots of additional functionality to simplify development. `$sky->fly == 1` for this case. In addition to requiring HTTP headers _X_Action_J_ and _X_Requested_With_ == _xmlhttprequest_, requests always lack the semantic address part, and the HTTP request method is always POST. |
| x | **sub-view**: methods with the x prefix are intended for sub-view actions. The x prefix is assigned by default if no other is explicitly specified. Such actions can be defined in both master and common controllers. |
| r | sub-view or block actions enabling the RED-LABEL mechanism. |
| y | Methods `head_y($action)`, `tail_y()`, `error_y()` can be defined in both master and common controllers. Methods `head_y($action)`, `tail_y()` execute before and after the master action respectively. The code in these methods is common to all controller actions or all application actions. Variables in the array returned from these methods will be assigned to `MVC::$_y` and reflected, typically, in the _layout_. If no single-letter prefix is explicitly specified, the compiled Jet template will use the `$y_` prefix. |
| b | **blk-view**: recommended prefix for Jet block actions. However, for blocks as well as **sub-view**, other Latin alphabet letters can be used. For blocks, you cannot use letters used for **top-view** actions. You also cannot use letters **"e"** and **"k"** - the first is used for eVar iterator variables, and the second for variables from `SKY::$vars`. Thus, available letters for blocks and sub-views are: **b**, c, d, f, g, h, i, l, m, n, o, p, q, **r**, s, t, u, v, w, **x**, z |

Quick reference for **top-view flow**:

![MVC flow](https://github.com/energy-coresky/air/blob/master/etc/img/mvc.png?raw=true)

Code execution begins with passing control to the master controller's `::head_y(..)` method. If this method is not defined, the parent `Controller::head_y(..)` method will launch the common controller's similar method. After that, SkyGate code runs, and only if there were no errors, control is passed to the master action, see the `MVC::top()` code. This architecture negates the concept of "*MiddleWare*" and allows very flexible correction of request flow at all levels. In `common_c::head_y(..)`, you can initialize the USER class, perform CSRF checks, and execute other similar actions. In `common_c::tail_y()` at a certain position, it's usually written:

```php
if (!MVC::$layout)
    return;
// The main layout variable generation follows
```

For the master action `c_somecontr::a_someact(..)`, the core automatically presets the view template `somecontr.someact`, which implies the template file name "**_somecontr.jet**" and marker **.someact**. Read more in the Jet template engine documentation. Layout file presetting is usually performed in the application code's `common_c::head_y(..)`. In SKY applications, it's quite rare to change preset layout and body templates for Jet, as it's possible to create aliases for markers. However, you can change the preset *layout* using **MVC::$layout** and *body* using **MVC::body(..)**.

Using **sub-view** actions, you can isolate parts of visualizations for use on different web application pages or repetition on one page. And the powerful block code manipulation system of the Jet template engine allows performing special **blk-view** actions for block visualization.

## Traits HOOK_C and HOOK_D

As mentioned earlier, the `HOOK_D` trait contains standard actions. They can be overridden, but they can be useful for most web applications:

* **::a_crash()** - page for visualizing fatal errors. Used when it's impossible to correctly display an error without redirect due to unexpected data in *STDOUT*
* **::a_etc(..)** - allows loading files under rewrite control. Actively used in "dev-tools", but the method is also useful in production
* **::j_init(..)** - after creating a new session, Coresky attempts to make a CSN-AJAX request, confirming that the client processes *javascript*. While achieving this goal, the backend simultaneously receives monitor resolution and *Timezone* from the client's browser. If, after session creation, this action was called, you can assume we're dealing with a real person. If it's a bot, at least it's not a simple one but one that can process *javascript*.

The `HOOK_C` trait contains hooks for configuring the Coresky core:

* **::langs_h()** - used in multilingual web applications
* **::rewrite_h(..)** - launched every time before calling `MVC::top()`
* **::head_h()** - used together with `HOOK_D::j_init(..)`
* **::user_h(..)** - used to create a `User` class object
* **::dd_h(..)** - called every time after creating connections to relational databases
* **::make_h(..)** - called to generate "first-run" code

The `HOOK_C` trait hooks allow restructuring the Coresky core in such a way that it's possible to create applications of arbitrary types: from microservices and APIs to complex multilingual web applications. Detailed information about trait methods is available in the documentation in the corresponding sections.

## SkyGate Overview

The visual utility saves gate configuration in a hash array in the **main/gate.php** file (which is part of the application code), and the controller file compiler, like the Jet template compiler, uses this information and supplements controller code with automatically generated gate code. This code is provided by the SkyGate utility "on the fly" during editing.

If you open a page in a SKY application for which no action exists, a 404 error will be shown. But if you create an empty action and try to open such a page, a SkyGate error will be shown with a suggestion to configure gates (only in DEV mode):

![Gate error](https://github.com/energy-coresky/air/blob/master/etc/img/gate2.png?raw=true)

For ***j*** actions, the HTTP method is fixed as POST and selected automatically by the utility; they cannot contain a semantic part in the request address.

For ***a*** actions, HTTP methods must be selected manually. If the semantic part of the request address contains two or more components, simply don't fill in keys in parameters or use the "address has semantic part" checkbox.

For external data variables, you need to use regular expressions. Such parameters (but not constants) are passed from gates to master actions via a PHP array. One parameter uses one variable, but they can be combined into an array or object if you define "key name / value name". For parts of the request that may be present but may also be absent in input data, you can use the NS (Not Strict) checkbox.

## SkyGate Advantages

1. Finding a router suitable for each HTTP request always consumes processor time. SKY-Gate lacks this disadvantage, except that similar resource usage may be necessary for implementing Coresky rewrites. However, often rewrites can be avoided, and their algorithm is faster.
2. Routers can define available HTTP methods and filter data in the address part of the request, but not for postfields. SKY-Gate can filter postfields and, conceptually, implement a full range of measures for preparing, filtering, etc., any input data. SKY-Gate code is generated once automatically during application controller compilation. Routine programming is replaced by visual configuration using a web interface, which is preferable.
3. Coresky rewrites, which are a logical continuation of SkyGate, solve accompanying addressing problems in web applications much more effectively (see below) than is done in systems with classic routers. It's good when algorithms and the processor "strain" in DEV, not in production.

## Red Label

This mechanism is completely ignored in production, and in DEV mode, there's the ability to disable part of the code and instead of its representation show `<DIV>` blocks with a red background and label name on the page. This is useful during development when js code that makes requests to external resources interferes: counters, informers, Google analytics code, or in other similar cases.

## Values Returned from Controllers

As mentioned above, the array returned from `head_y($action)`, `tail_y()` methods will be assigned to `MVC::$_y` (layout variables). If an array is returned from ***a***, ***j***, or ***x*** actions (subview actions), it will be added to `$mvc_instance->_v` (body variables).

Returning `null` will not perform any special actions.

A string returned from `$mvc_instance->tail_y()` will set a new `MVC::$layout`, and from other methods will set `$mvc_instance->body`.

A returned integer, for example `return 404;` activates a "soft" application error.

`return true;` will assign an empty string to both body and layout. `return false;` will assign an empty string only to layout, see the `MVC::set(..)` method code.

Before launching actions in controllers, output buffering to STDOUT is enabled using `ob_start()`, so if you need to output a large file, do it according to this scheme:

```php
function a_action() {
    // ...
    ob_end_clean();
    readfile("bigfile.zip");
    throw new Stop;
}
```

## Coresky Rewrites

The standard rewrite file can be generated by typing in the console: `sky rewrite`. This command uses the first three rewrites from the library.

To open the visual utility for editing and testing rewrites, click "**Show map**" in the SkyGate utility. After changing rewrites, you can "break" the dev-tools work, so be careful with R1 and R2:

![Rewrites](https://github.com/energy-coresky/air/blob/master/etc/img/rw_1.png?raw=true)

When saving rewrites, PHP code correctness is checked. Additionally, to actualize new rewrites, you need to press "Drop All Cache".

Configured rewrites are saved in an array in the **main/rewrite.php** file. This file, like **main/gate.php**, **main/wares.php**, is part of the application code, so it uses the **main.app** plan. During the generation of the **var/cache/sky_plan.php** file, the combined rewrite code is written to `SKY::$plans['main']['rewrite']`. This code executes for every non-console script flow, at the end of the HEAVEN constructor, before launching `MVC::top()`. To analyze the external requested address, you can use the variables:

```php
$cnt # number of semantic URI parts
$surl # array of semantic URI parts
$uri # full request URI, must be considered that $uri === URI (constant, read-only)
$sky->_0, $sky->_1, etc. # continuous stream of request parts (read-only)
$_GET # query string superglobal array
```

Instead of the URI constant, you must use the `$uri` variable, as the rewrite code runs many times (per click) with a virtually changed request address to obtain a map of external URIs on the "CORESKY REWRITES MAP" page. Virtual request address changes are also made during tests:

![Rewrite map](https://github.com/energy-coresky/air/blob/master/etc/img/rw_2.png?raw=true)

To make a rewrite, for writing, you need to use `$_GET` or `$surl` (passed by reference to $sky->surl). Also, if the rewrite changed the number of `$surl` parts, change `$cnt`, as analyzing this value may be needed in subsequent rewrites.

## Rewrite Types

Rewrites can be: **terminal**, **reversible**, **additive**, **subtractive**, and **blocking**.

**Terminal** rewrites don't perform a rewrite directly but stop processing so it doesn't occur in further rewrites. This allows simplifying (optimizing) other rewrite code. Example:

```php
if ('_' == $sky->_0[0]) # no rewrites for dev-tools
    return;
```

**Reversible** rewrites make such a rewrite that with their double use, we get the original URI. Examples:

```
example 1: /1/2/three => /1/three/2 => /1/2/three

example 2: /x/y/page.html => /x/y/page => /x/y/page.html

example 3: /dash-surl/x/y => /nodash/x/y => /dash-surl/x/y
```

PHP code for example 3:

```php
$rw = [
    'dash-surl' => 'nodash',
];
if ($cnt) {
    $rw += array_flip($rw);
    $p =& $surl[0];
    empty($rw[$p]) or $p = $rw[$p];
}
```

Such rewrites are preferable to use, as the addressing system's canonicity is preserved (action activation, as before the rewrite, is possible only through one URI). Moreover, obtaining the external URI on the "CORESKY REWRITES MAP" page is guaranteed to occur in only 2 steps and without using a test.

**Additive** rewrites allow activating a controller/action through more than one URI:

```php
if ($cnt && 'x' == $surl[0])
    $surl[0] = 'ctrl';
# can reach c_ctrl::... via two URI:
# /ctrl/... and /x/...
```

To obtain external URIs on the "CORESKY REWRITES MAP" page for such rewrites, you need to correctly specify a test hint. For variable URI parts, in tests, you need to specify `{digit}` (where "digit" is the variable parameter number) or write only the beginning of the URI (defining the controller), see examples in the library. The absence of the needed external URI on the "CORESKY REWRITES MAP" page doesn't affect application code functionality. But all external URIs that are shown undergo checking with real rewrites, with a virtually changed request address.

**Subtractive** rewrites mainly extract information from the URI not for addressing purposes. Such rewrites, like additive ones, increase the number of URI variants for action activation. PHP code examples can be viewed in the rewrite library in the SkyGate utility:

```
# take language from URI:
/en/ctrl/action => /ctrl/action

# take page number from URI:
/ctrl/page-2/action => /ctrl/action
```

All tests must start with the **"/"** symbol. If you specify an empty string, the test won't be used to search for external URIs. If there aren't enough tests, you can enter an empty string in the rewrite field but fill in the test. This won't reduce production performance in any way.

**Blocking** rewrites are usually used together with additive ones. They block action activation through a direct URI:

```php
if ($cnt && 'ctrl' == $surl[0])
    return $surl[0] = '404';
# cannot reach c_ctrl::... via /ctrl/... URI
```

## Rewrites for Production Wares and i18n

Rewrites are convenient to use for wares to resolve possible **URI collisions** and controller name conflicts. Imagine the situation: there's a Coresky application with many controllers. The developer wanted to attach a "Forum" production ware with another ten controllers. The **c_topic.php** controller exists in both the application and the forum. No problem: if the production ware can work with changeable addressing, rewrites can be made like this:

```
/variable-forum-key/topic/action => /topic/action
```

The **_HOOK_C_** trait has static properties `HOOK_C::$lg`, `HOOK_C::$page`, `HOOK_C::$ware`. In these variables, you need to enter additional information obtained by rewrites for page language, pagination page number, and ware respectively. Code for extracting language from semantic URL:

```php
common_c::langs_h();
if ($cnt && in_array($surl[0], $sky->langs)) {
    common_c::$lg = array_shift($surl);
    $cnt--;
}
```

## Pagination

The core function `pagination(..)` can help create pagination for any type of addressing. If the page number needs to be specified in the semantic part of the URL, then you need to apply approximately such a rewrite:

```php
if ($cnt > 2 && preg_match("/^page\-\d+$/", $surl[1])) {
    common_c::$page = (int)substr($surl[1], 5);
    array_splice($surl, 1, 1);
    $cnt--;
}
```

The code above modifies the `$surl` array and enters the page number in `common_c::$page`. If this is done for a page where pagination is not used, the backend code should give a 404 response. The same if pagination is used but a non-existent page number is specified. In the future, this functionality will be included in SkyGate, but now it can be done in different ways. For example, make a check like this:

```php
<?php

class common_c extends Controller
{
    function head_y($action) {
        // ... when pagination is not used for the action
        if (false !== self::$page && !$this->test_pagination($action))
            return 404;
    }
    // ...
    function tail_y() {
        // ...
        if (false !== self::$page) # when page doesn't exist
            return 404;
    }
}
```

Note that the code in `tail_y()` needs to be applied for any type of addressing, for example, when the page number is specified in the query string. Alternatively, such a check can be made directly in the action where the `pagination(..)` function is used.

## Assets Folders in DEV

In DEV mode, static files (\*.css and \*.js) may not actually be in the public folder. Static files of DEV-wares are never there, but the browser makes requests to the public folder. If the file is absent, the request is intercepted by index.php, and using rewrites, Coresky returns the contents of these files to the browser from `assets` folders.

At the very beginning of tracing, you can always see the URL of the real request and how it's interpreted by Coresky code after the rewrite.

When developing Coresky, one copy of code is connected to several applications. This also applies to **sky.js**, **dev.js** files, etc. Therefore, in DEV, it's convenient to use rewrites for static files. For similar reasons, it's convenient to do similar processing for static files of DEV-wares.
