![filter](https://github.com/martinjack/justin/blob/master/doc/filter.png "FILTER")

Wiki описывает все методы, аргументы для работы с Justin API. Класс **Filter**

Фильтр («filter») - это специальная структура, которая используется при запросах для выборки записей, соответствующих указанному шаблона.

## Методы

* [filter](https://github.com/martinjack/justin/wiki/Filter/#filter)
* [limit](https://github.com/martinjack/justin/wiki/Filter/#limit)
* [name](https://github.com/martinjack/justin/wiki/Filter/#name)
* [leftValue](https://github.com/martinjack/justin/wiki/Filter/#leftvalue)
* [rightValue](https://github.com/martinjack/justin/wiki/Filter/#rightvaluehttps://github.com/martinjack/justin/wiki/Filter/#equal)
* [equal](https://github.com/martinjack/justin/wiki/Filter/#not)
* [not](https://github.com/martinjack/justin/wiki/Filter/#not)
* [less](https://github.com/martinjack/justin/wiki/Filter/#less)
* [more](https://github.com/martinjack/justin/wiki/Filter/#more)
* [in](https://github.com/martinjack/justin/wiki/Filter/#in)
* [between](https://github.com/martinjack/justin/wiki/Filter/#between)
* [notIn](https://github.com/martinjack/justin/wiki/Filter/#notin)
* [lessEqual](https://github.com/martinjack/justin/wiki/Filter/#lessequal)
* [moreEqual](https://github.com/martinjack/justin/wiki/Filter/#moreequal)
* [like](https://github.com/martinjack/justin/wiki/Filter/#like)

### Указываем массив фильтра. [Перейти к примеру]()
#### filter
```php
function filter($data);
```
* return `object`
* `$data`:
### Указываем лимит ответа данных. [Перейти к примеру]()
#### limit
```php
function limit($limit = 15);
```
* return `object`
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 15 записей
### Указываем название поля. [Перейти к примеру]()
#### name
```php
function name($val);
```
* return `object`
* `$val`: Название поля. По умолчанию: пустое
### Указываем значение поля по левой границе фильтра. [Перейти к примеру]()
#### leftValue
```php
function leftValue($val);
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Указываем значение поля по правой границе фильтра. [Перейти к примеру]() 
#### rightValue
```php
function rightValue($val);
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значение, которое равняется значению поля по фильтру. [Перейти к примеру]()
#### equal
```php
function equal($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значения, которые не равняются значению поля по фильтру. [Перейти к примеру]()
#### not
```php
function not($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значения, которые меньше значения поля по фильтру. [Перейти к примеру]()
#### less
```php
function less($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значения, которые больше значения поля по фильтру. [Перейти к примеру]()
#### more
```php
function more($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значения, которые есть в составе списка полей по фильтру. [Перейти к примеру]()
#### in
```php
function in($vals = []);
```
* return `object`
* `$val`: Список значений полей. По умолчанию: пустое
### Вернуть значения, которые равняются границе значению полей. (leftValue до rightValue) по фильтру. [Перейти к примеру]()
#### between
```php
function between($vals = []);
```
* return `object`
* `$val`: Значения полей leftValue и rightValue. По умолчанию: пустое
### Вернуть значения, которых нет в составе списка значений полей по фильтру. [Перейти к примеру]()
#### notIn
```php
function notIn($vals = []);
```
* return `object`
* `$val`: Список значений полей. По умолчанию: пустое
### Вернуть значения, которые меньше или равняются значению поля по фильтру. [Перейти к примеру]()
#### lessEqual
```php
function lessEqual($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значения, которые больше или равняются значению поля по фильтру. [Перейти к примеру]()
#### moreEqual
```php
function moreEqual($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое
### Вернуть значения, которые похожи на значение поля по фильтру. [Перейти к примеру]()
#### like
```php
function like($val = '');
```
* return `object`
* `$val`: Значение поля. По умолчанию: пустое