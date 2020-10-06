![exceptions](https://github.com/martinjack/justin/blob/master/doc/exceptions.png?raw=true "EXCEPTIONS")

Страница описывает все классы исключения для работы с Justin API.

## [Перейти к примеру](https://github.com/martinjack/justin/wiki/Examples#exceptions)

### Основной класс исключения
##### JustinResponseException
* return `exception`
### Проблемы c API
##### JustinApiException
* return `exception`
### Проблемы с авторизацией на сервере
##### JustinAuthException
* return `exception`
### Проблемы с обработкой полученных данных
##### JustinDataException
* return `exception`
### Проблемы с сохранением PDF стикера
##### JustinFileException
* return `exception`
### Проблемы с подключением к серверу
##### JustinHttpException
* return `exception`
### Проблемы с созданием нового заказа
#### JustinOrderException
* return `exception`
### Проблемы с утилитой
#### JustinUtilsException
* return `exception`
## Методы

### Вернуть запрос к серверу API
#### getRequest
```php
function getRequest();
```
### Вернуть ответ от сервера API
#### getResponse
```php
function getResponse();
```