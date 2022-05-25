Класс Form позволяет строить сложные формы, на базе иерархических свойств массивов PHP. Используя этот подход, легко организовать сложные манипуляции с формами, валидацию полей форм на javascript и PHP, визуализацию объектов из базы данных – прототипов полей форм (страницы типа show, browse).

### Быстрый старт

Подразумевается, что первоначально поля форм визуализируются сверху вниз, по отношению друг к другу. Формы описываются в гибридных массивах PHP, содержащих числовые и строковые ключи. Если ключ строковый, то он является прототипом аттрибута “name” для элемента формы и дополнительно, может содержать правило валидации. Остальные элементы поля формы, описываются в значении к этому ключу, в числовом массиве. Если ключ числовой, а значение – строка, то эта строка, используется без преобразований, во время визуализации формы. Если ключ числовой, а значение – массив, то это поле формы, в котором отсутствует аттрибут “name”:
```php
# определение формы
$form = [
    '<fieldset><legend>Simple form</legend>',
        '+fio' => ['Your name'], # input-type=text by default
        'sex' => ['Your sex', 'select', ['male', 'female']],
        ['Go', 'button', 'onclick="return sky.f.ajax(box)"'],
    '</fieldset>',
];
# визуализация
echo (new Form($form))->def();
```
![Form](/energy-coresky/air/blob/master/etc/img/form.png?raw=true)

```html
<div id="f1-message"></div>
<script>
  $(function() { // для валидации формы на javascript
    sky.f.set('#f1', {
      'fio':'+',
      '+':['this field cannot be empty', '']
    }, []);
  });
</script>
<form method="post" enctype="multipart/form-data" id="f1">
  <fieldset><legend>Simple form</legend>
  <dl>
    <dt>Your name</dt>
    <dd><input type="text" value="" name="fio">
    <span class="red"></span></dd>
  </dl>
  <dl>
    <dt>Your sex</dt>
    <dd><select name="sex">
      <option value="0" selected>male</option>
      <option value="1">female</option>
    </select></dd>
  </dl>
  <dl>
    <dt></dt><dd>
      <input type="button" value="Go" onclick="return sky.f.ajax(box)">
    </dd>
  </dl>
  </fieldset>
  <input type="hidden" value="WmXsftK" name="_csrf">
</form>
```

Валидация на PHP
```php
(new Form($form))->validate(); # Ok or Exception
echo '$_POST: <pre>' . html(var_export($_POST, true)) . '</pre>';
```

### Продолжение синтаксиса определения форм

Возможно, вы обратили внимание, что при стиле определения полей форм, представленном выше, нельзя задекларировать два поля формы с одинаковым аттрибутом “name”, например, name=”fname[]”, так как ключи массивов всегда уникальны. Проблема решается с помощью метода Form::X(..), который всегда возвращает объект xForm и даже позволяет вставлять несколько элементов формы (подформу):
```php
$subform = [
    'fname[]' => ['First name'], # input type=”text”
    'lname[]' => ['Last name'],
];
$form = [
    Form::X($subform), # числовой ключ массива
    Form::X($subform),
];
```

В примере выше определено 4 элемента формы.

Для изменения порядка визуализации элементов формы (вертикально-горизонтально и обратно), используется массив в массиве:
```php
$form = [
    ['Phone', [ # здесь "'Phone'," – может отсутствовать
        'type' => ['', 'select', ['mobile', 'stationary']],
        'num' => ['', '', 'placeholder="Enter 10 digits"'],
    ]],
    ['Go', 'submit'],
];
```

### Конфигурации форм

В определении форм, в массиве с фиксированным индексом -1, можно определить пользовательские правила валидации и переопределить существующие в классе по умолчанию. Также, можно указать префикс аттрибутов “name”, для всех элементов подформы:



