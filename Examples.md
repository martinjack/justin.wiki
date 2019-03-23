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
