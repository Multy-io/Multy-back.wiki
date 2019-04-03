Если проблема с курсами( неправильно отображаются или отстают):
1. Заходим на сервер 
2. смотрим логи для контейнера `multy_back` 
3. если видим там строчку ` [ERROR] chart (exchange-api.go:71): read message: websocket: close 1006 (abnormal closure): unexpected EOF api=gdax` тогда заходим в папку с докер компоузом и делаем `sudo docker-compose restart`
