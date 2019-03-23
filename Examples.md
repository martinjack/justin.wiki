![examples](https://github.com/martinjack/justin/blob/master/doc/examples.png "EXAMPLES")

Страница описывает примеры использование библиотеки **Justin API**

# Data

# Filter

### filter
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->filter(

        [

            'name'       => 'descr',

            'comparison' => 'equal',

            'leftValue'  => 'Одесская',

        ]

    )->listRegions()->getRaw()

);
```
### limit
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->limit(1)->listRegions()->getRaw()

);
```
### name
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('descr')->leftValue('Одесская')->equal()->listRegions()->getRaw()

);

```
### equal
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('descr')->equal('Одесская')->listRegions()->getRaw()

);

```
### not
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('descr')->not('Одесская')->listRegions()->getRaw()

);

```
### less
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->less('000000008')->listRegions()->getRaw()

);

```
### more
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->more('000000008')->listRegions()->getRaw()

);

```
### in
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->in(['000000008', '000000009'])->listRegions()->getRaw()

);

```
### between
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->between(['000000008', '000000010'])->listRegions()->getRaw()

);
```
### notIn
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->notIn(['000000008', '000000010'])->listRegions()->getRaw()

);

```
### lessEqual
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->lessEqual('000000010')->listRegions()->getRaw()

);

```
### moreEqual
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('code')->moreEqual('000000010')->listRegions()->getRaw()

);

```
### like
```php
include_once 'vendor/autoload.php';

use Justin\Justin;

$justin = new Justin('RU', true);

$justin->setLogin('Exchange')->setPassword('Exchange');

print_r(

    $justin->name('descr')->like('Одес')->listRegions()->getRaw()

);

```

# Order 

#### Пример 1

```php
include_once 'vendor/autoload.php';

use Justin\Order;

$order = new Order('RU', true);

$order->setKey('e315ffa3-94bd-11e8-80c1-525400fb7782');

$newOrder = $order
    ->setNumber('52525')
    ->setDate()
    ->senderCityID(

        '32b69b95-9018-11e8-80c1-525400fb7782'

    )
    ->sender('ТОП ПРОДАЦЕЦ')
    ->senderContact('Иванов Иван')
    ->senderPhone('380524152299')
    ->addressReceipt('ул. Груша. 7')
    ->requirePickup(true)
    ->senderBranchID(

        '2100102032'

    )
    ->receiver('ТОВ Укрпочта')
    ->receiverContact('Петр 1')
    ->receiverPhone('380425831259')
    ->countPlace(1)
    ->receiverBranchID(

        '2100108028'

    )
    ->volume('0.02')
    ->weight('100')
    ->costDeclared(1500)
    ->deliveryAmount(0)
    ->redeliveryAmount(1500)
    ->orderAmount(1500)
    ->redeliveryPay(true)
    ->redeliveryPayer(1)
    ->deliveryPay(true)
    ->deliveryPayer(1)
    ->requireDelivery(false)
    ->orderPay(true)
    ->comment('Тест заказ')
    ->create();

print_r(

    $newOrder->fields()->number()
    // $newOrder->fields()->ttn()
    // $newOrder->getData()
    // $newOrder->getResult()
    // $newOrder->getRaw()

);

```

#### Пример 2

```php
include_once 'vendor/autoload.php';

use Justin\Order;

$order = new Order('RU', true);

$order->setKey('e315ffa3-94bd-11e8-80c1-525400fb7782');

$newOrder = $order->create(

    [
        'number'                         => '123456',

        'date'                           => '20171221',

        'sender_city_id'                 => '32b69b95-9018-11e8-80c1-525400fb7782',

        'sender_company'                 => 'УА ТОВ',

        'sender_contact'                 => 'Петрова Ирина',

        'sender_phone'                   => '+380991112233',

        'sender_pick_up_address'         => 'Степана Бандери, No 6',

        'pick_up_is_required'            => true,

        'sender_branch'                  => '2100102032',

        'receiver'                       => 'Петров Сергей',

        'receiver_contact'               => '',

        'receiver_phone'                 => 'Петров Сергей',

        'count_cargo_places'             => 2,

        'branch'                         => '2100108028',

        'weight'                         => 0.1,

        'volume'                         => 0.02,

        'declared_cost'                  => 1500,

        'delivery_amount'                => 0,

        'redelivery_amount'              => 1500,

        'order_amount'                   => 1500,

        'redelivery_payment_is_required' => true,

        'redelivery_payment_payer'       => 1,

        'delivery_payment_is_required'   => true,

        'delivery_payment_payer'         => 1,

        'delivery_is_required'           => false,

        'order_payment_is_required'      => true,

        'add_description'                => 'Тест API'
    ]

);

print_r(

    $newOrder->fields()->number()
    // $newOrder->fields()->ttn()
    // $newOrder->getData()
    // $newOrder->getResult()
    // $newOrder->getRaw()

);
```
