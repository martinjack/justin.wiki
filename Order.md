![order](https://github.com/martinjack/justin/blob/master/doc/order.png "ORDER")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Order**

## Методы
* [orderVersion]()
* [create]()
* [setNumber]()
* [setDate]()
* [senderCityID]()
* [sender]()
* [senderContact]()
* [senderPhone]()
* [senderBranchID]()
* [receiver]()
* [receiverContact]()
* [receiverPhone]()
* [receiverBranchID]()
* [addressReceipt]()
* [requirePickup]()
* [countPlace]()
* [weight]()
* [volume]()
* [costDeclared]()
* [develiryAmount]()
* [deliveryPay]()
* [deliveryPayer]()
* [requireDelivery]()
* [redeliveryAmount]()
* [redeliveryPay]()
* [redeliveryPayer]()
* [orderAmount]()
* [orderPay]()
* [comment]()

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
### Указываем уникальный номер заказа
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
### Указываем адрес получателя заказа
#### addressReceipt
```php
function addressReceipt($address);
```
* return `object`
* `$address`: Адрес получателя
###
#### Указываем, необходимость забрать заказ у отправителя. [Перейти к примеру]()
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
```php
function deliveryAmount($amount = 0);
```
* return `object`
* `$amount`: Сумма за доставку заказа. По умолчанию: 0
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