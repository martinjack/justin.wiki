![order](https://github.com/martinjack/justin/blob/master/doc/order.png "ORDER")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Order**

## [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#order-1)

## Методы
* [orderVersion](https://github.com/martinjack/justin/wiki/Order#orderversion)
* [setNumber](https://github.com/martinjack/justin/wiki/Order#setnumber)
* [setDate](https://github.com/martinjack/justin/wiki/Order#setdate)
* [senderCityID](https://github.com/martinjack/justin/wiki/Order#sendercityid)
* [sender](https://github.com/martinjack/justin/wiki/Order#sender)
* [senderContact](https://github.com/martinjack/justin/wiki/Order#sendercontact)
* [senderPhone](https://github.com/martinjack/justin/wiki/Order#senderphone)
* [senderBranchID](https://github.com/martinjack/justin/wiki/Order#senderbranchid)
* [receiver](https://github.com/martinjack/justin/wiki/Order#receiver)
* [receiverContact](https://github.com/martinjack/justin/wiki/Order#receivercontact)
* [receiverPhone](https://github.com/martinjack/justin/wiki/Order#receiverphone)
* [receiverBranchID](https://github.com/martinjack/justin/wiki/Order#receiverbranchid)
* [addressPickup](https://github.com/martinjack/justin/wiki/Order#addressPickup)
* [requirePickup](https://github.com/martinjack/justin/wiki/Order#requirePickup)
* [countPlace](https://github.com/martinjack/justin/wiki/Order#countplace)
* [weight](https://github.com/martinjack/justin/wiki/Order#weight)
* [volume](https://github.com/martinjack/justin/wiki/Order#volume)
* [deliveryType](https://github.com/martinjack/justin/wiki/Order#deliveryType)
* [codType](https://github.com/martinjack/justin/wiki/Order#codType)
* [cardNumber](https://github.com/martinjack/justin/wiki/Order#cardNumber)
* [cargoList](https://github.com/martinjack/justin/wiki/Order#cargoList)
* [cargoMarking](https://github.com/martinjack/justin/wiki/Order#cargoMarking)
* [cargoWeight](https://github.com/martinjack/justin/wiki/Order#cargoWeight)
* [cargoWidth](https://github.com/martinjack/justin/wiki/Order#cargoWidth)
* [cargoHeigth](https://github.com/martinjack/justin/wiki/Order#cargoHeigth)
* [cargoDepth](https://github.com/martinjack/justin/wiki/Order#cargoDepth)
* [addCargo](https://github.com/martinjack/justin/wiki/Order#addCargo)
* [costDeclared](https://github.com/martinjack/justin/wiki/Order#costdeclared)
* [develiryAmount](https://github.com/martinjack/justin/wiki/Order#deliveryamount)
* [deliveryPay](https://github.com/martinjack/justin/wiki/Order#deliveryPay)
* [deliveryPayer](https://github.com/martinjack/justin/wiki/Order#deliverypayer)
* [requireDelivery](https://github.com/martinjack/justin/wiki/Order#requiredelivery)
* [redeliveryAmount](https://github.com/martinjack/justin/wiki/Order#redeliveryAmount)
* [redeliveryPay](https://github.com/martinjack/justin/wiki/Order#redeliverypay)
* [redeliveryPayer](https://github.com/martinjack/justin/wiki/Order#redeliverypayer)
* [orderAmount](https://github.com/martinjack/justin/wiki/Order#orderamount)
* [orderPay](https://github.com/martinjack/justin/wiki/Order#orderpay)
* [comment](https://github.com/martinjack/justin/wiki/Order#comment)

### Указываем версию API.
#### orderVersion
```php
function orderVersion($version = 'v1');
```
* return `object`
* `$version`: Версия API. По умолчанию: v1
### Указываем уникальный номер заказа.
#### setNumber
```php
function setNumber($number);
```
* return `object`
* `$number`: Уникальный номер
### Указываем дату оформления заказа.
#### setDate
```php
function setDate($format = false);
```
* return `object`
* `$format`: Дата создания. Форматы: true - 2019-03-21, false - 20190321
### Указываем ИД города отправителя
#### senderCityID
```php
function senderCityID($cityID)
```
* return `object`
* `$cityID`: ИД города
### Указываем название или ФИО отправителя.
#### sender
```php
function sender($val);
```
* return `object`
* `$val`: Название или ФИО
### Указываем ФИО отправителя.
#### senderContact
```php
function senderContact($contact);
```
* return `object`
* `$contact`: ФИО 
### Указываем телефон отправителя.
#### senderPhone
```php
function senderPhone($phone);
```
* return `object`
* `$phone`: Номер телефона
### Указываем номер отделения отправителя.
#### senderBranchID
```php
function senderBranchID($id);
```
* return `object`
* `$id`: Номер отделения
### Указываем название или ФИО получателя.
#### receiver
```php
function receiver($val);
```
* return `object`
* `$val`: Название или ФИО
### Указываем ФИО контакта получателя.
#### receiverContact
```php
function receiverContact($val);
```
* return `object`
* `$val`: ФИО
### Указываем телефон получателя.
#### receiverPhone
```php
function receiverPhone($phone);
```
* return `object`
* `$phone`: Номер телефона
### Указываем номер отделения получателя.
#### receiverBranchID
```php
function receiverBranchID($id)
```
* return `object`
* `$id`: Номер отделения
### Указываем адрес получения (забора) заказа.
#### addressReceipt
```php
function addressPickup($address);
```
* return `object`
* `$address`: Адрес получателя
### Указываем, необходимость забрать заказ у отправителя.
#### requirePickup
```php
function requirePickup($pickup = false);
```
* return `object`
* `$pickup`: Забрать заказ. По умолчанию: false
### Указываем количество грузовых мест.
#### countPlace
```php
function countPlace($count);
```
* return `object`
* `$count`: Количество мест
### Указываем вес груза.
#### weight
```php
function weight($weight);
```
* return `object`
* `$weight`: Вес
### Указываем объем груза.
#### volume
```php
function volume($volume);
```
* return `object`
* `$volume`: Объем
### Тип заказа.
#### delivetyType
```php
function deliveryType($type = 0);
```
* return `object`
* `$type`: Заказ. По умолчанию: 0
    
    0 - B2C
    
    1 - C2C
    
    2 - B2B
    
    3 - C2B

### Форма выдачи COD.
#### codType
```php
function codeType($type);
```
* return `object`
* `$type`: Тип расчета
    
    0 - наличных расчет

    1 - безналичный расчет

### Номер банковской карты.
#### cardNumber
```php
function cardNumber($number);
```
* return `object`
* `$number`: Номер карты
### Массив данных грузовых мест. Содержит маркировки и ВГХ каждого ВМ.
#### cargoList
```php
function cargoList($list = []);
```
* return `object`
* `$list`: Массив данных. По умолчанию: пустой
### Код маркировки ВМ.
#### cargoMarking
```php
function cargoMarking($marking);
```
* return `object`
* `$marking`: Код
### Вес ВМ, кг.
#### cargoWeight
```php
function cargoWeight($weight);
```
* return `object`
* `$weight`: Вес
### Ширина ВМ, см.
#### cargoWidth
```php
function cargoWidth($width);
```
* return `object`
* `$width`: Ширина в см
### Высота ВМ, см. 
#### cargoHeight
```php
function cargoHeight($height);
```
* return `object`
* `$height`: Высота в см
### Глубина ВМ, см.
#### cargoDepth
```php
function cargoDepth($depth);
```
* return `object`
* `$depth`: Глубина в см
### Добавить груз в список
#### addCargo
```php
function addCargo();
```
* return `object`
### Указываем стоимость заказа, что декларируется.
#### costDeclared
```php
function costDeclared($cost);
```
* return `object`
* `$cost`: Стоимость заказа
### Указываем сумму за доставку заказа (грн).
#### deliveryAmount
##### deliveryPay(true) - Расчет будет производится по тарифам
```php
function deliveryAmount($amount = 0);
```
* return `object`
* `$amount`: Сумма за доставку заказа. По умолчанию: 0
### Указываем, будет ли оплата за доставку заказа.
#### deliveryPay
```php
function deliveryPay($pay = false);
```
* return `object`
* `$pay`: Оплата доставки. По умолчанию: 0
### Указываем, кто плательщик за доставку заказа.
#### deliveryPayer
```php
function deliveryPayer($payer = 0);
```
* return `object`
* `$payer`: Плательщик. 0 - Отправитель, 1 - Получатель. По умолчанию: 0
### Указываем, необходимость доставки заказа.
#### requireDelivery
```php
function requireDelivery($delivery = false);
```
* return `object`
* `$delivery`: Доставка заказа. По умолчанию: false
### Указываем, будет ли оплата комиссии за заказ.
#### redeliveryPay
```php
function redeliveryPay($pay = false);
```
* return `object`
* `$pay`: Оплата комиссии. По умолчанию: false
### Указываем сумму комиссии за доставка заказа (грн).
#### redeliveryAmount
##### redeliveryPay(true) - Расчет будет производится по тарифам
```php
function redeliveryAmount($amount);
```
* return `object`
* `$amount`: Сумма комисиии. 
### Указываем, кто плательщик комиссии.
#### redeliveryPayer
```php
function redeliveryPayer($payer = 0);
```
* return `object`
* `$payer`: Плательщик. 0 - Отправитель, 1 - Получатель. По умолчанию: 0
### Указываем сумму платежа за заказ (грн).
#### orderAmount
```php
function orderAmount($amount);
```
* return `object`
* `$amount`: Сумма платежа
### Указываем, что необходимо оплатить за заказ (грн).
#### orderPay
```php
function orderPay($pay = false);
```
* return `object`
* `$pay`: Оплата заказа. По умолчанию: false
### Указываем описание заказа.
#### comment
```php
function comment($val);
```
* return `object`
* `$val`: Комментарий