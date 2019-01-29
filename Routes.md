# Пути и вьюхи

- все картинки / скрипты и прочее в /static/

## Основное для пользователя

### Главная
* routes: /
* views: index.html
* vars:
* главная страница, вход и регистрация

### Регистрация
1. GET
* route: /signup
* view: signup
* vars: 
* форма отправляет email, сервер отрабатывает и отправляет id на почту

2. POST
* route: /signup
* view: -
* method: POST
* redirect: /guarantee/list

### Вход
1. GET
* route: /signin
* view: /signin.html
* форма с данными для авторизации отправляет POST запрос на /signin
* данные формы: login

2. POST
* route: /signin
* view: -
* создает аккаунт через web3, сохраняет адрес и ключ в бд, авторизует пользователя
* redirect: /guarantee/list


3. POST
* route: /signout
* view: -
* выход из аккаунта
* redirect: /

***
- дальше для всех путей для пользователя требуется проверка авторизации


### Список гарантий
* /guarantee/list
* /guarantee/list.html
* vars: guaranteeList
* получает адрес/ключ акаунта из бд, делает запрос через web3, в шаблон передается полный список гарантий и обрабатывается

### Информация о гарантии (товаре)
* /guarantee/info/:gid
* /guarantee/info.html
* vars: guarantee
* получает адрес/ключ акаунта из бд, делает запрос через web3, в шаблон передается информация о конкретной гарантии

### Список запросов
* /requests/list
* /requests/list.html
* vars: listOfRequests
* по аналогии с предыдущим)

### Подтверждение запроса
* /requests/apply/:reqId
* view: -
* method: POST
* redirect: /requests/list
* производит подтверждение запроса через web3


## Производители, продавцы, сервисы

### Основная
* /players/
* /players/index.html
* списки производителей, продавцов сервисов, если ткнуть на одного из них, то открывается его страница для управления аккаунтом

### Страница производителя
* /players/manufacturer/:id
* /players/manufacturer.html
* на этой странице форма для создания товара и список товаров производителя

### Добавление товара
* method: POST
* /players/manufacturer/:man_id/create
* redirect: /players/manufacturer/:man_id
* через веб3 добавляет гарантию

### Страница продавца
* /players/seller/:man_id
* /players/seller.html
* выдает список товаров для продажи в виде таблицы: информация о товаре, продать. В столбце продать находится форма где указывается логин пользователя, форма отправляет запрос на /players/seller/:man_id/sell/:item_id с логином пользователя




