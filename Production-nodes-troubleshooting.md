BTC и ETH ноды запущены как systemd-сервисы, расположение нод:
* BTC main - plazmatron.multy.io / btcd.service
* ETH main - 148.251.42.107 / eth_main.service

Просмотреть статус всех сервисов (в т.ч. и Docker-контейнеров)
`systemctl status`

Посмотреть статус одного сервиса:
`systemctl status btcd`

Посмотреть логи сервиса
`journalctl -ef  _SYSTEMD_UNIT=btcd.service #-e to show only latest, -f to follow logs live`

Отредактировать конфигурированиям сервиса:
`sudo nano /etc/systemd/system/btcd.service`

Перезапустить сервис:
`systemctl restart btcd`

Для корректного запуска сервиса после перезапуска машины, нужно его явно пометить:
`systemctl restart enable`
