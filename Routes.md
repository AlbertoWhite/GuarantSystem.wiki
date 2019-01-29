# Пути и вьюхи

***

- все картинки / скрипты и прочее в /static/

## Основное для пользователя

### Главная
* routes: /
* views: index.html
* vars:
* главная страница, вход и регистрация

### Регистрация
* route: /signup
* view: signup
* vars: 
* форма отправляет email, сервер отрабатывает и отправляет id на почту

### Вход
* /signin
* signin
* авторизация

### Список гарантий
* /guarantee/list
* /guarantee/list.html
* vars: guaranteeList
* в шаблон передается полный список гарантий и обрабатывается

### Информация о гарантии
* /guarantee/info?gid=gid
* /guarantee/info.html
* vars: guarantee

### Список запросов
* /requests/list
* /requests/list.html
* vars: listOfRequests
*

### Подтверждение запроса
* /requests/apply/:reqId
* view: -
* method: POST

## Магазины




