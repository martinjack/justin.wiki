![api](https://github.com/martinjack/justin/blob/master/doc/api.png "API")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Justin**

## Методы
* [__construct](https://github.com/martinjack/justin/wiki/API#__construct)
* [setSandbox](https://github.com/martinjack/justin/wiki/API#setSandbox)
* [setLanguage](https://github.com/martinjack/justin/wiki/API#setlanguage)
* [setAuthLogin](https://github.com/martinjack/justin/wiki/API#setauthlogin)
* [setAuthPassword](https://github.com/martinjack/justin/wiki/API#setauthpassword)
* [setKey](https://github.com/martinjack/justin/wiki/API#setkey)
* [setLogin](https://github.com/martinjack/justin/wiki/API#setlogin)
* [setPassword](https://github.com/martinjack/justin/wiki/API#setpassword)
* [setAddressApi](https://github.com/martinjack/justin/wiki/API#setaddressapi)
* [listRegions](https://github.com/martinjack/justin/wiki/API#listregions)
* [listAreasRegion](https://github.com/martinjack/justin/wiki/API#listareasregions)
* [listCities](https://github.com/martinjack/justin/wiki/API#listcities)
* [listCityRegion](https://github.com/martinjack/justin/wiki/API#listcityregion)
* [listStreetsCity](https://github.com/martinjack/justin/wiki/API#liststreetscity)
* [branchTypes](https://github.com/martinjack/justin/wiki/API#branchtypes)
* [getBranch](https://github.com/martinjack/justin/wiki/API#getBranch)
* [listDepartments](https://github.com/martinjack/justin/wiki/API#listdepartments)
* [listDepartmentsLang](https://github.com/martinjack/justin/wiki/API#listdepartmentslang)
* [branchSchedule](https://github.com/martinjack/justin/wiki/API#branchschedule)
* [getNeartDepartment](https://github.com/martinjack/justin/wiki/API#getNeartDepartment)
* [createOrder](https://github.com/martinjack/justin/wiki/API#createorder)
* [cancelOrder](https://github.com/martinjack/justin/wiki/API#cancelOrder)
* [listStatuses](https://github.com/martinjack/justin/wiki/API#liststatuses)
* [keySeller](https://github.com/martinjack/justin/wiki/API#keyseller)
* [trackingHistory](https://github.com/martinjack/justin/wiki/API#currentStatus)
* [localities](https://github.com/martinjack/justin/wiki/API#localities)
* [services](https://github.com/martinjack/justin/wiki/API#services)
* [getStatusHistory](https://github.com/martinjack/justin/wiki/API#getstatushistory)
* [getStatusHistoryF](https://github.com/martinjack/justin/wiki/API#getstatushistoryf)
* [listOrders](https://github.com/martinjack/justin/wiki/API#listorders)
* [orderInfo](https://github.com/martinjack/justin/wiki/API#orderinfo)
* [createSticker](https://github.com/martinjack/justin/wiki/API#createsticker)

### Настройка подключения.
#### __construct
```php
function __construct($language = 'UA', $sandbox = false, $version = 'v2', $timeout = 60, $connect_timeout = 60, $timezone = 'Europe/Kiev');
```
* return `object`
* `$sandbox`: Песочница. По умолчанию: false
* `$version`: Версия API. По умолчанию: v2
* `$timeout`: Тайм-аут, на возврат ответа от сервера. По умолчанию: 60 секунд
* `$connect_timeout`: Тайм-аут, на подключение к серверу. По умолчанию: 60 секунд
* `$timezone`: Часовой пояс. По умолчанию: Europe/Kiev
### Режим песочницы
#### setSandbox
```php
function setSandbox($sandbox, $type = 'justin_pms');
```
* return `object`
* `$sandbox`: Включить песочницу. 
* `$type`: Тип. По умолчанию: justin_pms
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
### Передать новый адрес сервера API.
#### setAddressApi
```php
function setAddressApi($address_api);
```
* return `object`
* `$address_api`: Адрес сервера API.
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
### Получить список типов отделений.
#### branchTypes
```php
function branchTypes($limit = 0);
```
* return `object`
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить информацию про отделение.
#### getBranch
```php
function getBranch($id)
```
* return `object`
* `$id`: ИД отделения
### Получить список отделений. Старый метод.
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
### Получить расписание работы отделения.
#### branchSchedule
```php
function branchSchedule($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пусто 
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
###  Получить ближайшее отделение по адресу.
#### getNeartDepartment
```php
function getNeartDepartment($address);
```
* return `object`
* `$address`: Адрес
### Создать новый заказ на доставку.
#### createOrder
```php
function createOrder($data = [], $version = 'v1');
```
* return `object`
* `$data`: Массив данных заказа. По умолчанию: пустой
* `$version`: Версия API order. По умолчанию: v1
### Отмена заказа.
#### cancelOrder
```php
function cancelOrder($number, $version = 'v1');
```
* return `object`
* `$number`: Номер заказа. По умолчанию: v1
* `$version`: Версия API
### Получить список статусов.
#### listStatuses
```php
function listStatuses($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр для более точного поиска. По умолчанию: пустой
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
### Получить населенные пункты
#### localities
```php
function localities($action = '');
```
* return `object`
* `$action`: all - получить весь список, activity - получить список активных
### Получить информацию о доступных сервисах
#### services
```php
function services();
```
* return `object`
### Получить список статусов заказа. Старый метод.
#### getStatusHistory
```php
function getStatusHistory($filter = [], $limit = 0);
```
* return `object`
* `$filter`: Фильтр поиска по полю orderNumber историй заказа. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
### Получить список статусов заказа.
#### getStatusHistoryF
```php
function getStatusHistoryF($fitler = [], $limit = 0, $senderID = '');
```
* return `object`
* `$filter`: Фильтр поиска по полю orderNumber историй заказа. По умолчанию: пустой
* `$limit`: Количество первых записей, что будет показано. По умолчанию: 0 записей
* `$senderID`: ID отправителя. По умолчанию: пустое
### Получить список заказов за указанный период.
#### listOrders
```php
function listOrders($date, $version = 'v1');
```
* return `object`
* `$date`: Дата периода заказов
* `$version`: Версия API. По умолчанию: v1
### Получить информацию о заказе.
#### orderInfo
```php
function orderInfo($number, $version = 'v1');
```
* return `object`
* `$number`: Номер заказа
* `$version`: Версия API. По умолчанию: v1
### Создать новый стикер в формате PDF.
#### createSticker
```php
function createSticker($orderNumber, $show = false, $path = null, $type = 0, $version = 'v1');
```
* return `boolean`: Статус сохранения PDF
* `$orderNumber`: Номер заказа
* `$show`: Вывод PDF содержимого на страницу
* `$path`: Путь сохранения PDF файла
* `$type`: Тип стикера

  0 = Стикер имеет название или ФИО отправителя и получателя.

  1 = Стикер имеет имена отправителя и получателя.

  2 = Стикер имеет адрес получателя, если была оформлена доставка за адресом.

* `version`: Версия API. По умолчанию: v1