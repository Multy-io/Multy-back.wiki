BTC и ETH ноды запущены как systemd-сервисы, расположение нод:
* BTC main - plazmatron.multy.io / btcd.service
* ETH main - 148.251.42.107 / eth_main.service

#### Просмотреть статус всех сервисов (в т.ч. и Docker-контейнеров)

`sudo systemctl status`

#### Посмотреть статус одного сервиса:

`sudo systemctl status btcd`

#### Посмотреть логи сервиса:

`sudo journalctl -ef  _SYSTEMD_UNIT=btcd.service #-e to show only latest, -f to follow logs live`

#### Отредактировать конфигурацию сервиса:

`sudo nano /etc/systemd/system/btcd.service`

После редактирования сервиса надо заставить systemd перезагрузить конфиги
`sudo systemctl daemon-reload`

#### Запустить сервис:

`sudo systemctl start btcd`

#### Перезапустить сервис:

`sudo systemctl restart btcd`

#### Для корректного запуска сервиса после перезапуска машины, нужно его явно пометить:

`sudo systemctl restart enable`