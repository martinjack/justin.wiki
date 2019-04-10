![utils](https://github.com/martinjack/justin/blob/master/doc/utilities.png?raw=true "UTILITIES")

Страница описывает все методы, аргументы для работы с Justin API. Класс **Utils**

## Методы
* [dateParse](https://github.com/martinjack/justin/wiki/Utilities#dateparse)

### Получаем нормальный формат даты и времени
#### dateParse
```php
function dateParse($date, $timestamp = true, $type = 0);
```
* return `string | array | exception`
* `$date`: Неотформатированная строка
* `$timestamp`: Вернуть время в формате timestamp. По умолчанию: true
* `$type`: Типы формата. По умолчанию: 0

    0 = Массив данных

    1 = 2019-04-05 00:00:00

    2 = 20190405 00:00:00

    3 = 05-04-2019 00:00:00

    4 = 05042019 00:00:00

    5 = 00:00:00