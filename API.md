![api](https://github.com/martinjack/justin/blob/master/doc/api.png "API")

Wiki описывает все методы, аргументы для работы с Justin API. Класс **Justin**

## Методы
* [setSandbox](https://github.com/martinjack/justin/wiki/API/_edit#setsandbox)
* [setVersion](https://github.com/martinjack/justin/wiki/API/_edit#setversion)
* [setLanguage](https://github.com/martinjack/justin/wiki/API/_edit#setlanguage)
* [setAuthLogin](https://github.com/martinjack/justin/wiki/API/_edit#setauthlogin)
* [setAuthPassword](https://github.com/martinjack/justin/wiki/API/_edit#setauthpassword)
* [setKey](https://github.com/martinjack/justin/wiki/API/_edit#setkey)
* [setLogin](https://github.com/martinjack/justin/wiki/API/_edit#setlogin)
* [setPassword](https://github.com/martinjack/justin/wiki/API/_edit#setpassword)
* [listRegions](https://github.com/martinjack/justin/wiki/API/_edit#listregions)
* [listAreasRegions](https://github.com/martinjack/justin/wiki/API/_edit#listareasregions)
* [listCities](https://github.com/martinjack/justin/wiki/API/_edit#listcities)
* [listCityRegion](https://github.com/martinjack/justin/wiki/API/_edit#listcityregion)
* [listStreetsCity](https://github.com/martinjack/justin/wiki/API/_edit#liststreetscity)
* [listDepartments](https://github.com/martinjack/justin/wiki/API/_edit#listdepartments)
* [listDepeartmentsLang](https://github.com/martinjack/justin/wiki/API/_edit#listdepartmentslang)
* [listStatuses](https://github.com/martinjack/justin/wiki/API/_edit#liststatuses)
* [keySeller](https://github.com/martinjack/justin/wiki/API/_edit#keyseller)
* [getStatusHistory](https://github.com/martinjack/justin/wiki/API/_edit#getstatushistory)
* [getStatusHistoryF](https://github.com/martinjack/justin/wiki/API/_edit#getstatushistoryf)
* [createSticker](https://github.com/martinjack/justin/wiki/API/_edit#createsticker)

#### setSandbox
```php
function setSandbox($sandbox);
```
* return `object`
* `$sandbox`: Песочница. Рекомендуется включать для тестирования методов. По умолчанию: false
#### setVersion
```php
function setVersion($version = 'v2');
```
* return `object`
* `$version`: Версия API. По умолчанию: v2
#### setLanguage
```php
function setLanguage($lang = 'UA');
```
* return `object`
* `$lang`: Указываем язык ответа API. По умолчанию: UA - Украинский
#### setAuthLogin
```php
function setAuthLogin($login);
```
* return `object`
* `$login`: Логин для авторизации на сервере. По умолчанию: Exchange
#### setAuthPassword
```php
function setAuthPassword($password);
```
* return `object`
* `$password`: Пароль для авторизации на сервере. По умолчанию: Exchange
#### setKey
```php
function setKey($key);
```
* return `object`
* `$key`: Ключ API.
#### setLogin
```php
function setLogin($login);
```
* return `object`
* `$login`: Логин API.
#### setPassword
```php
function setPassword($password);
```
* return `object`
* `$password`: Пароль API.
#### listRegions
```php
function listRegions($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listAreasRegions
```php
function listAreasRegions($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listCities
```php
function listCities($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listCityRegion
```php
function listCityRegion($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listStreetsCity
```php
function listStreetsCity($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listDepartments
```php
function listDepartments($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listDepartmentsLang
```php
function listDepartmentsLang($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### listStatuses
```php
function listStatuses($limit = 0);
```
* return `object`
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
#### keySeller
```php
function keySeller($filter = []);
```
* return `object`
* `$filter`: Поиск senderID по login пользователя. По умолчанию: пустой
#### getStatusHistory
```php
function getStatusHistory($filter = []);
```
* return `object`
* `$filter`: Фильтр поиска по полю orderNumber историй заказа. По умолчанию: пустой
#### getStatusHistoryF
```php
function getStatusHistoryF($fitler = [], $senderID = '');
```
* return `object`
* `$filter`: Фильтр поиска по полю orderNumber историй заказа. По умолчанию: пустой
* `$senderID`: ID отправителя. По умолчанию: пустое
#### createSticker
```php
function createSticker($orderNumber, $path, $type = false, $version = 'v1');
```
* return `boolean`: Статус сохранения PDF
* `$orderNumber`: Номер заказа
* `$path`: Путь сохранения PDF файла
* `type`: true = Стикер имеет название или ФИО отправителя и получателя | false = Стикер имеет имена отправителя и получателя
* `version`: Версия API. По умолчанию: v1