![data](https://github.com/martinjack/justin/blob/master/doc/data.png?raw=true "DATA")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Data**

## Методы
* [__construct](https://github.com/martinjack/justin/wiki/Data#__construct)
* [getRaw](https://github.com/martinjack/justin/wiki/Data#getraw)
* [getData](https://github.com/martinjack/justin/wiki/Data#getdata)
* [getStatus](https://github.com/martinjack/justin/wiki/Data#getstatus)
* [getResult](https://github.com/martinjack/justin/wiki/Data#getresult)
* [getError](https://github.com/martinjack/justin/wiki/Data#geterror)
* [getErrors](https://github.com/martinjack/justin/wiki/Data#geterrors)
* [getMessage](https://github.com/martinjack/justin/wiki/Data#getmessage)
* [totalRecords](https://github.com/martinjack/justin/wiki/Data#totalrecords)
* [fields](https://github.com/martinjack/justin/wiki/Data#fields)
* [first](https://github.com/martinjack/justin/wiki/Data#first)
* [last](https://github.com/martinjack/justin/wiki/Data#last)
* [owner](https://github.com/martinjack/justin/wiki/Data#owner)
* [region](https://github.com/martinjack/justin/wiki/Data#region)
* [city](https://github.com/martinjack/justin/wiki/Data#city)
* [locality](https://github.com/martinjack/justin/wiki/Data#locality)
* [knot](https://github.com/martinjack/justin/wiki/Data#knot)
* [direction](https://github.com/martinjack/justin/wiki/Data#direction  )
* [depart](https://github.com/martinjack/justin/wiki/Data#depart)
* [typeDepart](https://github.com/martinjack/justin/wiki/Data#typedepart)
* [areaRegion](https://github.com/martinjack/justin/wiki/Data#arearegion)
* [street](https://github.com/martinjack/justin/wiki/Data#street)
* [counterpart](https://github.com/martinjack/justin/wiki/Data#counterpart)
* [order](https://github.com/martinjack/justin/wiki/Data#order)
* [statusOrder](https://github.com/martinjack/justin/wiki/Data#statusorder)
* [senderID](https://github.com/martinjack/justin/wiki/Data#senderid)
* [getUUID](https://github.com/martinjack/justin/wiki/Data#getuuid)
* [getCode](https://github.com/martinjack/justin/wiki/Data#getcode)
* [getDescr](https://github.com/martinjack/justin/wiki/Data#getdescr)
* [getSCOATOU](https://github.com/martinjack/justin/wiki/Data#getscoatou)
* [getRegionSCOATOU](https://github.com/martinjack/justin/wiki/Data#getregionscoatou)
* [getCitySCOATOU](https://github.com/martinjack/justin/wiki/Data#getcityscoatou)
* [getLocalitySCOATOU](https://github.com/martinjack/justin/wiki/Data#getlocalityscoatou)
* [getAreaRegionSCOATOU](https://github.com/martinjack/justin/wiki/Data#getarearegionscoatou)
* [getType](https://github.com/martinjack/justin/wiki/Data#gettype)
* [getBranchID](https://github.com/martinjack/justin/wiki/Data#getbranchid)
* [getAddress](https://github.com/martinjack/justin/wiki/Data#getaddress)
* [getPosition](https://github.com/martinjack/justin/wiki/Data#getposition)
* [getWeightLimit](https://github.com/martinjack/justin/wiki/Data#getweightlimit)
* [getQuereVisit](https://github.com/martinjack/justin/wiki/Data#getquerevisit)
* [getAgent](https://github.com/martinjack/justin/wiki/Data#getagent)
* [getPayCard](https://github.com/martinjack/justin/wiki/Data#getpaycard)
* [getAcceptPay](https://github.com/martinjack/justin/wiki/Data#getacceptpay)
* [getPostmat](https://github.com/martinjack/justin/wiki/Data#getpostmat)
* [getCodeHolding](https://github.com/martinjack/justin/wiki/Data#getcodeholding)
* [getShedulerID](https://github.com/martinjack/justin/wiki/Data#getshedulerid)
* [getID](https://github.com/martinjack/justin/wiki/Data#getid)
* [getEnum](https://github.com/martinjack/justin/wiki/Data#getEnum)
* [getValue](https://github.com/martinjack/justin/wiki/Data#getValue)
* [getDepartNumber](https://github.com/martinjack/justin/wiki/Data#getdepartnumber)
* [getHouseNumber](https://github.com/martinjack/justin/wiki/Data#gethousenumber)
* [getLogin](https://github.com/martinjack/justin/wiki/Data#getlogin)
* [getStatusDate](https://github.com/martinjack/justin/wiki/Data#getstatusdate)
* [getOrderNumber](https://github.com/martinjack/justin/wiki/Data#getordernumber)
* [getClientNumber](https://github.com/martinjack/justin/wiki/Data#getclientnumber)
* [getTTN](https://github.com/martinjack/justin/wiki/Data#getttn)
* [getDDepartment](https://github.com/martinjack/justin/wiki/Data#getddepartment)
* [getADepartment](https://github.com/martinjack/justin/wiki/Data#getadepartment)
* [ttn](https://github.com/martinjack/justin/wiki/Data#ttn)
* [number](https://github.com/martinjack/justin/wiki/Data#number)

### Считывание данных запроса
#### __construct
```php
function __construct($raw);
```
* return `object`
* `$raw`: Массив данных ответа API
### Получить сырье ответа данных API
#### getRaw
```php
function getRaw();
```
* return `array`
### Получить данные ответа API
#### getData
```php
function getData()
```
* return `array`
### Получить статус ответа
#### getStatus
```php
function getStatus();
```
* return `boolean | null`
### Получить результат запроса
#### getResult
```php
function getResult();
```
* return `string | null`
### Получить код ошибки API
#### getError
```php
function getError();
```
* return `integer | null`
### Получить список ошибок
#### getErrors
```php
function getErrors();
```
* return `array | null`
### Получить сообщение API
#### getMessage
```php
function getMessage();
```
* return `string | null`
### Получить количество записей
#### totalRecords
```php
function totalRecords();
```
* return `integer | null`
### Получить поля с данными
#### fields
```php
function fields();
```
* return `array`
### Вернуть первый элемент массива данных
#### first
```php
function first();
```
* return `object`
### Вернуть последний элемент массива данных
#### last
```php
function last();
```
* return `object`
### Получить описание компании-хозаина отделения
#### owner
```php
function owner();
```
* return `object | null`
### Получить описание области отделения
#### region
```php
function region();
```
* return `object | null`
### Получить описание населенного пункта отделения
#### city
```php
function city();
```
* return `object | null`
### Получить описание района отделения
#### locality
```php
function locality();
```
* return `object | null`
### Получить связь с отделением
#### knot
```php
function knot();
```
* return `object | null`
### Получить направление
#### direction
```php
function direction();
```
* return `object | null`
### Получить основные данные отделения
#### depart
```php
function depart();
```
* return `object | null`
### Получить описание типа отделения
#### typeDepart
```php
function typeDepart();
```
* return `object | null`
### Получить описание областного региона
#### areaRegion
```php
function areaRegion();
```
* return `object | null`
### Получить описание улиц отделения
#### street
```php
function street();
```
* return `object | null`
### Получить информацию про продавца
#### counterpart
```php
function counterpart();
```
* return `object | null`
### Получить внутренний номер заказа в системе
#### order
```php
function order();
```
* return `object | null`
### Получить внутренний номер статуса заказа в системе
#### statusOrder
```php
function statusOrder();
```
* return `object | null`
### Получить информацию про отправителя
#### senderID
```php
function senderID();
```
* return `object | null`
### Получить уникальный код
#### getUUID
```php
function getUUID();
```
* return `string | array | null`
### Получить код
#### getCode
```php
function getCode();
```
* return `integer | array | null`
### Получить описание
#### getDescr
```php
function getDescr();
```
* return `string | array | null`
### Получить КОАТУУ
#### getSCOATOU
```php
function getSCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ области
#### getRegionSCOATOU
```php
function getRegionSCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ города
#### getCitySCOATOU
```php
function getCitySCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ района
#### getLocalitySCOATOU
```php
function getLocalitySCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ областного района
#### getAreaRegionSCOATOU
```php
function getAreaRegionSCOATOU();
```
* return `string | array | null`
### Получить тип
#### getType
```php
function getType();
```
* return `string | array | null`
### Получить ИД филиала
#### getBranchID
```php
function getBranchID();
```
* return `integer | array | null`
### Получить адрес филиала
#### getAddress
```php
function getAddress();
```
* return `string | null`
### Получить местоположение отделения
#### getPosition
```php
function getPosition();
```
* return `array | null`
### Получить максимальный вес отправлений для отделения
#### getWeightLimit
```php
function getWeightLimit();
```
* return `integer | array | null`
### Получить порядковый номер обхода отделений курьером
#### getQuereVisit
```php
function getQuereVisit();
```
* return `integer | array | null`
### Получить тип отделения
#### getAgent
```php
function getAgent();
```
* return `boolean | array | null`
* true = Отделение Justin; false = Отделение агента
### Получить возможность оплаты картой на отделении
#### getPayCard
```php
function getPayCard();
```
* return `boolean | array | null`
### Получить возможность оплати при получении отправленния
#### getAcceptPay
```php
function getAcceptPay();
```
* return `boolean | array | null`
### Получить наявность почтамати на отделении
#### getPostmat
```php
function getPostmat();
```
* return `boolena | array | null`
### Получить номер отделения в качестве холдинга в системе организации
#### getCodeHolding
```php
function getCodeHolding();
```
* return `string | array | null`
### Получить ИД расписания отделения
#### getShedulerID
```php
function getShedulerID();
```
* return `string | array | null`
### Получить идентификатор отделения в системе организации
#### getID
```php
function getID();
```
* return `string | array | null`
### Получить тип точки обработки
#### getEnum
```php
function getEnum();
```
* return `string | array | null`
### Получить значение
#### getValue
```php
function getValue();
```
* return `integer | array | null`
### Получить номер отделения
#### getDepartNumber
```php
function getDepartNumber();
```
* return `string | array | null`
### Получить номер дома, где находится отделение
#### getHouseNumber
```php
function getHouseNumber();
```
* return `string | array | null`
### Получить логин
#### getLogin
```php
function getLogin();
```
* return `string`
### Получить дату и время текущего статуса заказа
#### getStatusDate
```php
function getStatusDate();
```
* return `string | array | null`
### Получить номер заказа в системе
#### getOrderNumber
```php
function getOrderNumber();
```
* return `string | array | null`
### Получить номер клиента в системе
#### getClientNumber
```php
function getClientNumber();
```
* return `string | array | null`
### Получить номер ТТН
#### getTTN
```php
function getTTN();
```
* return `string | array | null`
### Получить отделение доставки
#### getDDepartment
```php
function getDDepartment();
```
* return `string | array | null`
### Получить адрес отделения доставки
#### getADepartment
```php
function getADepartment();
```
* return `string | array | null`
### Получить номер нового ТТН
#### ttn
```php
function ttn();
```
* return `string`
### Получить номер нового заказа
#### number
```php
function number();
```
* return `string`