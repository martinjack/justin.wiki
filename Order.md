![order](https://github.com/martinjack/justin/blob/master/doc/order.png "ORDER")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Order**

## Методы
* [orderVersion](https://github.com/martinjack/justin/wiki/Order#orderversion)
* [create](https://github.com/martinjack/justin/wiki/Order#create)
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
* [addressReceipt](https://github.com/martinjack/justin/wiki/Order#addressreceipt)
* [requirePickup](https://github.com/martinjack/justin/wiki/Order#requirePickup)
* [countPlace](https://github.com/martinjack/justin/wiki/Order#countplace)
* [weight](https://github.com/martinjack/justin/wiki/Order#weight)
* [volume](https://github.com/martinjack/justin/wiki/Order#volume)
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

### Указываем версию API. [Перейти к примеру]()
#### orderVersion
```php
function orderVersion($version = 'v1');
```
* return `object`
* `$version`: Версия API. По умолчанию: v1
### Создание заказа на доставку. [Перейти к примеру]()
#### create
```php
function create($data = []);
```
* return `object`
* `$data`: Массив данных
### Указываем уникальный номер заказа. [Перейти к примеру]()
#### setNumber
```php
function setNumber($number);
```
* return `object`
* `$number`: Уникальный номер
### Указываем дату оформления заказа. [Перейти к примеру]()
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
### Указываем название или ФИО отправителя. [Перейти к примеру]()
#### sender
```php
function sender($val);
```
* return `object`
* `$val`: Название или ФИО
### Указываем ФИО отправителя. [Перейти к примеру]()
#### senderContact
```php
function senderContact($contact);
```
* return `object`
* `$contact`: ФИО 
### Указываем телефон отправителя. [Перейти к примеру]()
#### senderPhone
```php
function senderPhone($phone);
```
* return `object`
* `$phone`: Номер телефона
### Указываем номер отделения отправителя. [Перейти к примеру]()
#### senderBranchID
```php
function senderBranchID($id);
```
* return `object`
* `$id`: Номер отделения
### Указываем название или ФИО получателя. [Перейти к примеру]()
#### receiver
```php
function receiver($val);
```
* return `object`
* `$val`: Название или ФИО
### Указываем ФИО контакта получателя. [Перейти к примеру]()
#### receiverContact
```php
function receiverContact($val);
```
* return `object`
* `$val`: ФИО
### Указываем телефон получателя. [Перейти к примеру]()
#### receiverPhone
```php
function receiverPhone($phone);
```
* return `object`
* `$phone`: Номер телефона
### Указываем номер отделения получателя. [Перейти к примеру]()
#### receiverBranchID
```php
function receiverBranchID($id)
```
* return `object`
* `$id`: Номер отделения
### Указываем адрес получателя заказа. [Перейти к примеру]()
#### addressReceipt
```php
function addressReceipt($address);
```
* return `object`
* `$address`: Адрес получателя
### Указываем, необходимость забрать заказ у отправителя. [Перейти к примеру]()
#### requirePickup
```php
function requirePickup($pickup = false);
```
* return `object`
* `$pickup`: Забрать заказ. По умолчанию: false
### Указываем количество грузовых мест. [Перейти к примеру]()
#### countPlace
```php
function countPlace($count);
```
* return `object`
* `$count`: Количество мест
### Указываем вес груза. [Перейти к примеру]()
#### weight
```php
function weight($weight);
```
* return `object`
* `$weight`: Вес
### Указываем объем груза. [Перейти к примеру]()
#### volume
```php
function volume($volume);
```
* return `object`
* `$volume`: Объем
### Указываем стоимость заказа, что декларируется. [Перейти к примеру]()
#### costDeclared
```php
function costDeclared($cost);
```
* return `object`
* `$cost`: Стоимость заказа
### Указываем сумму за доставку заказа (грн). [Перейти к примеру]()
#### deliveryAmount
##### deliveryPay(true) - Расчет будет производится по тарифам
```php
function deliveryAmount($amount = 0);
```
* return `object`
* `$amount`: Сумма за доставку заказа. По умолчанию: 0
### Указываем, будет ли оплата за доставку заказа. [Перейти к примеру]()
#### deliveryPay
```php
function deliveryPay($pay = false);
```
* return `object`
* `$pay`: Оплата доставки. По умолчанию: 0
### Указываем, кто плательщик за доставку заказа. [Перейти к примеру]()
#### deliveryPayer
```php
function deliveryPayer($payer = 0);
```
* return `object`
* `$payer`: Плательщик. 0 - Отправитель, 1 - Получатель. По умолчанию: 0
### Указываем, необходимость доставки заказа. [Перейти к примеру]()
#### requireDelivery
```php
function requireDelivery($delivery = false);
```
* return `object`
* `$delivery`: Доставка заказа. По умолчанию: false
### Указываем, будет ли оплата комиссии за заказ. [Перейти к примеру]()
#### redeliveryPay
```php
function redeliveryPay($pay = false);
```
* return `object`
* `$pay`: Оплата комиссии. По умолчанию: false
### Указываем сумму комиссии за доставка заказа (грн). [Перейти к примеру]()
#### redeliveryAmount
##### redeliveryPay(true) - Расчет будет производится по тарифам
```php
function redeliveryAmount($amount);
```
* return `object`
* `$amount`: Сумма комисиии. 
### Указываем, кто плательщик комиссии. [Перейти к примеру]()
#### redeliveryPayer
```php
function redeliveryPayer($payer = 0);
```
* return `object`
* `$payer`: Плательщик. 0 - Отправитель, 1 - Получатель. По умолчанию: 0
### Указываем сумму платежа за заказ (грн). [Перейти к примеру]()
#### orderAmount
```php
function orderAmount($amount);
```
* return `object`
* `$amount`: Сумма платежа
### Указываем, что необходимо оплатить за заказ (грн). [Перейти к примеру]()
#### orderPay
```php
function orderPay($pay = false);
```
* return `object`
* `$pay`: Оплата заказа. По умолчанию: false
### Указываем описание заказа. [Перейти к примеру]()
#### comment
```php
function comment($val);
```
* return `object`
* `$val`: Комментарий