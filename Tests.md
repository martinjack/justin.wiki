![tests](https://github.com/martinjack/justin/blob/master/doc/tests.png?raw=true "TESTS")

Страница описывает, пример тестирование библиотеки Justin API

# Проверка доступности сервера API , а также всех методов.
```ssh
composer install
key=Ваш ключ API login=Ваш логин password=Ваш пароль number=Ваш номер заказа period=Дата заказов(20190405) ./phpunit --testdox
```
* `key`: Ключ API.
* `login`: Логин API.
* `password`: Пароль API.
* `number`: Номер заказа.
* `period`: Период готовых заказов.

## Пример удачного прохождение тестов
![tests](https://github.com/martinjack/justin/blob/master/doc/test-1.5.1.png?raw=true)