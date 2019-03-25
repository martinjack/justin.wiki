![api](https://github.com/martinjack/justin/blob/master/doc/api.png "API")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Justin**

## Методы
* [__construct](https://github.com/martinjack/justin/wiki/API#__construct)
* [setSandbox](https://github.com/martinjack/justin/wiki/API#setsandbox)
* [setVersion](https://github.com/martinjack/justin/wiki/API#setversion)
* [setLanguage](https://github.com/martinjack/justin/wiki/API#setlanguage)
* [setAuthLogin](https://github.com/martinjack/justin/wiki/API#setauthlogin)
* [setAuthPassword](https://github.com/martinjack/justin/wiki/API#setauthpassword)
* [setKey](https://github.com/martinjack/justin/wiki/API#setkey)
* [setLogin](https://github.com/martinjack/justin/wiki/API#setlogin)
* [setPassword](https://github.com/martinjack/justin/wiki/API#setpassword)
* [listRegions](https://github.com/martinjack/justin/wiki/API#listregions)
* [listAreasRegions](https://github.com/martinjack/justin/wiki/API#listareasregions)
* [listCities](https://github.com/martinjack/justin/wiki/API#listcities)
* [listCityRegion](https://github.com/martinjack/justin/wiki/API#listcityregion)
* [listStreetsCity](https://github.com/martinjack/justin/wiki/API#liststreetscity)
* [listDepartments](https://github.com/martinjack/justin/wiki/API#listdepartments)
* [listDepeartmentsLang](https://github.com/martinjack/justin/wiki/API#listdepartmentslang)
* [listStatuses](https://github.com/martinjack/justin/wiki/API#liststatuses)
* [keySeller](https://github.com/martinjack/justin/wiki/API#keyseller)
* [getStatusHistory](https://github.com/martinjack/justin/wiki/API#getstatushistory)
* [getStatusHistoryF](https://github.com/martinjack/justin/wiki/API#getstatushistoryf)
* [createSticker](https://github.com/martinjack/justin/wiki/API#createsticker)

### __construct
```php
function __construct($language = 'UA', $sandbox = false, $version = 'v2', $timeout = 60, $connect_timeout = 60, $timezone = 'UTC');
```
* return `object`
* `$sandbox`: Песочница. По умолчанию: false
* `$version`: Версия API. По умолчанию: v2
* `$timeout`: Тайм-аут, на возврат ответа от сервера. По умолчанию: 60 секунд
* `$connect_timeout`: Тайм-аут, на подключение к серверу. По умолчанию: 60 секунд
* `$timezone`: Часовой пояс. По умолчанию: UTC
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