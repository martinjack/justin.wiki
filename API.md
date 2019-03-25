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
* [getBranch](https://github.com/martinjack/justin/wiki/API#getBranch)
* [listDepartments](https://github.com/martinjack/justin/wiki/API#listdepartments)
* [listDepeartmentsLang](https://github.com/martinjack/justin/wiki/API#listdepartmentslang)
* [getNeartDepartment](https://github.com/martinjack/justin/wiki/API#getNeartDepartment)
* [listStatuses](https://github.com/martinjack/justin/wiki/API#liststatuses)
* [keySeller](https://github.com/martinjack/justin/wiki/API#keyseller)
* [currentStatus](https://github.com/martinjack/justin/wiki/API#currentStatus)
* [trackingHistory](https://github.com/martinjack/justin/wiki/API#currentStatus)
* [getStatusHistory](https://github.com/martinjack/justin/wiki/API#getstatushistory)
* [getStatusHistoryF](https://github.com/martinjack/justin/wiki/API#getstatushistoryf)
* [createSticker](https://github.com/martinjack/justin/wiki/API#createsticker)

### Настройка подключения.
#### __construct
```php
function __construct($language = 'UA', $sandbox = false, $version = 'v2', $timeout = 60, $connect_timeout = 60, $timezone = 'UTC');
```
* return `object`
* `$sandbox`: Песочница. По умолчанию: false
* `$version`: Версия API. По умолчанию: v2
* `$timeout`: Тайм-аут, на возврат ответа от сервера. По умолчанию: 60 секунд
* `$connect_timeout`: Тайм-аут, на подключение к серверу. По умолчанию: 60 секунд
* `$timezone`: Часовой пояс. По умолчанию: UTC
### Включить песочницу для тестирования.
#### setSandbox
```php
function setSandbox($sandbox);
```
* return `object`
* `$sandbox`: Песочница. Рекомендуется включать для тестирования методов. По умолчанию: false
### Передать версию API.
#### setVersion
```php
function setVersion($version = 'v2');
```
* return `object`
* `$version`: Версия API. По умолчанию: v2
### Передать язык ответа сервера.
#### setLanguage
```php
function setLanguage($lang = 'UA');
```
* return `object`
* `$lang`: Указываем язык ответа API. По умолчанию: UA - Украинский
### Передать логин для авторизации.
#### setAuthLogin
```php
function setAuthLogin($login);
```
* return `object`
* `$login`: Логин для авторизации на сервере. По умолчанию: Exchange
### Передать пароль для авторизации.
#### setAuthPassword
```php
function setAuthPassword($password);
```
* return `object`
* `$password`: Пароль для авторизации на сервере. По умолчанию: Exchange
### Передать ключ API.
#### setKey
```php
function setKey($key);
```
* return `object`
* `$key`: Ключ API.
### Передать логин API.
#### setLogin
```php
function setLogin($login);
```
* return `object`
* `$login`: Логин API.
### Передать пароль API.
#### setPassword
```php
function setPassword($password);
```
* return `object`
* `$password`: Пароль API.
### Получить список областей.
#### listRegions
```php
function listRegions($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить список областных районов.
#### listAreasRegions
```php
function listAreasRegions($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить список населенных пунктов.
#### listCities
```php
function listCities($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить список районов населенных пунктов.
#### listCityRegion
```php
function listCityRegion($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить список улиц города.
#### listStreetsCity
```php
function listStreetsCity($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить информацию про отделение.
#### getBranch
```php
function getBranch($id)
```
* return `object`
* `$id`: ИД отделения
### Получить список отделений. Старый метод
#### listDepartments
```php
function listDepartments($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить список отделений.
#### listDepartmentsLang
```php
function listDepartmentsLang($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
###  Получить ближайшее отделение по адресу.
#### getNeartDepartment
```php
function getNeartDepartment($address);
```
* return `object`
* `$address`:
### Получить список статусов.
#### listStatuses
```php
function listStatuses($limit = 0);
```
* return `object`
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить ключ продавца.
#### keySeller
```php
function keySeller($filter = []);
```
* return `object`
* `$filter`: Поиск senderID по login пользователя. По умолчанию: пустой
### Получить текущий статус заказа.
#### currentStatus
```php
function currentStatus($number);
```
* return `OBJECT`
* `$number`: Номер заказа
### Получить историю движения отправления. 
#### trackingHistory
```php
function trackingHistory($number);
```
* return `object`
* `$number`: Номер заказа
### Получить список статусов заказа. Старый метод.
#### getStatusHistory
```php
function getStatusHistory($filter = []);
```
* return `object`
* `$filter`: Фильтр поиска по полю orderNumber историй заказа. По умолчанию: пустой
### Получить список статусов заказа.
#### getStatusHistoryF
```php
function getStatusHistoryF($fitler = [], $senderID = '');
```
* return `object`
* `$filter`: Фильтр поиска по полю orderNumber историй заказа. По умолчанию: пустой
* `$senderID`: ID отправителя. По умолчанию: пустое
### Создать новый стикер в формате PDF.
#### createSticker
```php
function createSticker($orderNumber, $path, $type = false, $version = 'v1');
```
* return `boolean`: Статус сохранения PDF
* `$orderNumber`: Номер заказа
* `$path`: Путь сохранения PDF файла
* `type`: true = Стикер имеет название или ФИО отправителя и получателя | false = Стикер имеет имена отправителя и получателя
* `version`: Версия API. По умолчанию: v1