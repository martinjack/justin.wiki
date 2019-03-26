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
* [orderNumber](https://github.com/martinjack/justin/wiki/Data#orderNumber)
* [orderDescr](https://github.com/martinjack/justin/wiki/Data#orderDescr)
* [date](https://github.com/martinjack/justin/wiki/Data#date)
* [time](https://github.com/martinjack/justin/wiki/Data#time)
* [dateAdded](https://github.com/martinjack/justin/wiki/Data#dateAdded)
* [status](https://github.com/martinjack/justin/wiki/Data#status)
* [deparNumber](https://github.com/martinjack/justin/wiki/Data#deparNumber)
* [deparAddress](https://github.com/martinjack/justin/wiki/Data#deparAddress)
* [address](https://github.com/martinjack/justin/wiki/Data#address)
* [getLocality](https://github.com/martinjack/justin/wiki/Data#getLocality)
* [format](https://github.com/martinjack/justin/wiki/Data#format)
* [scheduDescr](https://github.com/martinjack/justin/wiki/Data#scheduDescr)
* [distance](https://github.com/martinjack/justin/wiki/Data#distance)

### Считывание данных запроса
#### __construct
```php
function __construct($raw);
```
* return `object`
* `$raw`: Массив данных ответа API
### Получить сырье ответа данных API. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getraw)
#### getRaw
```php
function getRaw();
```
* return `array`
### Получить данные ответа API. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getdata)
#### getData
```php
function getData();
```
* return `array`
### Получить статус ответа. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getstatus)
#### getStatus
```php
function getStatus();
```
* return `boolean | null`
### Получить результат запроса. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getresult)
#### getResult
```php
function getResult();
```
* return `string | null`
### Получить код ошибки API. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#geterror)
#### getError
```php
function getError();
```
* return `integer | null`
### Получить список ошибок. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#geterrors)
#### getErrors
```php
function getErrors();
```
* return `array | null`
### Получить сообщение API. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getmessage)
#### getMessage
```php
function getMessage();
```
* return `string | null`
### Получить количество записей. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#totalrecords)
#### totalRecords
```php
function totalRecords();
```
* return `integer | null`
### Получить поля с данными. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#fields)
#### fields
```php
function fields();
```
* return `array`
### Вернуть первый элемент массива данных. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#first)
#### first
```php
function first();
```
* return `object`
### Вернуть последний элемент массива данных. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#last)
#### last
```php
function last();
```
* return `object`
### Получить описание компании-хозаина отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#owner)
#### owner
```php
function owner();
```
* return `object | null`
### Получить описание области отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#region)
#### region
```php
function region();
```
* return `object | null`
### Получить описание населенного пункта отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#city)
#### city
```php
function city();
```
* return `object | null`
### Получить описание района отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#locality)
#### locality
```php
function locality();
```
* return `object | null`
### Получить связь с отделением. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#knot)
#### knot
```php
function knot();
```
* return `object | null`
### Получить направление. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#direction)
#### direction
```php
function direction();
```
* return `object | null`
### Получить основные данные отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#depart)
#### depart
```php
function depart();
```
* return `object | null`
### Получить описание типа отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#typedepart)
#### typeDepart
```php
function typeDepart();
```
* return `object | null`
### Получить описание областного региона. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#arearegion)
#### areaRegion
```php
function areaRegion();
```
* return `object | null`
### Получить описание улиц отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#street)
#### street
```php
function street();
```
* return `object | null`
### Получить информацию про продавца. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#counterpart)
#### counterpart
```php
function counterpart();
```
* return `object | null`
### Получить внутренний номер заказа в системе. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#order)
#### order
```php
function order();
```
* return `object | null`
### Получить внутренний номер статуса заказа в системе. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#statusorder)
#### statusOrder
```php
function statusOrder();
```
* return `object | null`
### Получить информацию про отправителя. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#senderid)
#### senderID
```php
function senderID();
```
* return `object | null`
### Получить уникальный код. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getuuid)
#### getUUID
```php
function getUUID();
```
* return `string | array | null`
### Получить код. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getcode)
#### getCode
```php
function getCode();
```
* return `integer | array | null`
### Получить описание. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getdescr)
#### getDescr
```php
function getDescr();
```
* return `string | array | null`
### Получить КОАТУУ. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getscoatou)
#### getSCOATOU
```php
function getSCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ области. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getregionscoatou)
#### getRegionSCOATOU
```php
function getRegionSCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ города. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getcityscoatou)
#### getCitySCOATOU
```php
function getCitySCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ района. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getlocalityscoatou)
#### getLocalitySCOATOU
```php
function getLocalitySCOATOU();
```
* return `string | array | null`
### Получить КОАТУУ областного района. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getarearegionscoatou)
#### getAreaRegionSCOATOU
```php
function getAreaRegionSCOATOU();
```
* return `string | array | null`
### Получить тип. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#gettype)
#### getType
```php
function getType();
```
* return `string | array | null`
### Получить ИД филиала. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getbranchid)
#### getBranchID
```php
function getBranchID();
```
* return `integer | array | null`
### Получить адрес филиала. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getaddress)
#### getAddress
```php
function getAddress();
```
* return `string | null`
### Получить местоположение отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getposition)
#### getPosition
```php
function getPosition();
```
* return `array | null`
### Получить максимальный вес отправлений для отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getweightlimit)
#### getWeightLimit
```php
function getWeightLimit();
```
* return `integer | array | null`
### Получить порядковый номер обхода отделений курьером. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getquerevisit)
#### getQuereVisit
```php
function getQuereVisit();
```
* return `integer | array | null`
### Получить тип отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getagent)
#### getAgent
```php
function getAgent();
```
* return `boolean | array | null`
* true = Отделение Justin; false = Отделение агента
### Получить возможность оплаты картой на отделении. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getpaycard)
#### getPayCard
```php
function getPayCard();
```
* return `boolean | array | null`
### Получить возможность оплати при получении отправления. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getacceptpay)
#### getAcceptPay
```php
function getAcceptPay();
```
* return `boolean | array | null`
### Получить наявность почтамати на отделении. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getpostmat)
#### getPostmat
```php
function getPostmat();
```
* return `boolena | array | null`
### Получить номер отделения в качестве холдинга в системе организации. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getcodeholding)
#### getCodeHolding
```php
function getCodeHolding();
```
* return `string | array | null`
### Получить ИД расписания отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getshedulerid)
#### getShedulerID
```php
function getShedulerID();
```
* return `string | array | null`
### Получить идентификатор отделения в системе организации. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getid)
#### getID
```php
function getID();
```
* return `string | array | null`
### Получить тип точки обработки. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getenum)
#### getEnum
```php
function getEnum();
```
* return `string | array | null` 
### Получить значение. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getvalue)
#### getValue
```php
function getValue();
```
* return `integer | array | null`
* -1 - Не определен; 0 – «РЦ»; 1 – «Склад»; 2 - «Отделение»
### Получить номер отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getdepartnumber)
#### getDepartNumber
```php
function getDepartNumber();
```
* return `string | array | null`
### Получить номер дома, где находится отделение. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#gethousenumber)
#### getHouseNumber
```php
function getHouseNumber();
```
* return `string | array | null`
### Получить логин. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getlogin)
#### getLogin
```php
function getLogin();
```
* return `string`
### Получить дату и время текущего статуса заказа. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getstatusdate)
#### getStatusDate
```php
function getStatusDate();
```
* return `string | array | null`
### Получить номер заказа в системе. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getordernumber)
#### getOrderNumber
```php
function getOrderNumber();
```
* return `string | array | null`
### Получить номер клиента в системе. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getclientnumber)
#### getClientNumber
```php
function getClientNumber();
```
* return `string | array | null`
### Получить номер ТТН. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getttn)
#### getTTN
```php
function getTTN();
```
* return `string | array | null`
### Получить отделение доставки. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getddepartment)
#### getDDepartment
```php
function getDDepartment();
```
* return `string | array | null`
### Получить адрес отделения доставки. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getadepartment)
#### getADepartment
```php
function getADepartment();
```
* return `string | array | null`
### Получить номер нового ТТН. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#ttn)
#### ttn
```php
function ttn();
```
* return `string | null`
### Получить номер. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#number)
#### number
```php
function number();
```
* return `string | null`
### Получить номер заказа. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#orderNumber)
#### orderNumber
```php
function orderNumber();
```
* return `string | null`
### Получить описание заказа. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#orderDescr)
#### orderDescr
```php
function orderDescr();
```
* return `string | null`
### Получить дату добавления статус. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#date)
#### date
```php
function date();
```
* return `string | null`
### Получить время добавления статуса. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#time)
#### time
```php
function time();
```
* return `string | null`
### Получить дату и время добавления статуса. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#dateAdded)
#### dateAdded
```php
function dateAdded();
```
* return `string | null`
### Получить текущий статус. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#status)
#### status
```php
function status();
```
* return `string | null`
### Получить номер отделения. Если отправление находится на отделении. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#deparNumber)
#### deparNumber
```php
function deparNumber();
```
* return `string | null`
### Получить адрес отделения. Если отправление находится на отделении. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#deparAddress) 
#### deparAddress
```php
function deparAddress();
```
* return `string | null`
### Получить адрес. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#address)
#### address
```php
function address();
```
* return `string | null`
### Получить название города. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#getLicality)
#### getLicality
```php
function getLocality();
```
* return `string | null`
### Получить тип отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#format)
#### format
```php
function format();
```
* return `string | null`
### Получить описание графика отделения. [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#scheduDescr)
#### scheduDescription
```php
function scheduDescr();
```
* return `string | null`
### Получить расстояние до отделения на карте (км). [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#distance)
#### distance
```php
function distance();
```
* return `string | null`