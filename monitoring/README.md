# Мониторинг учебной VM

Стек предназначен для выделенной Ubuntu VM с rootful Docker, каталогом `/var/lib/docker` и плагином Compose версии 2.15 или новее. cAdvisor работает с привилегиями и имеет доступ к Docker API. Режим ro у сокета не ограничивает методы API.

## Запуск

Скопируйте содержимое каталога в `~/monitoring` на VM. Убедитесь, что порты 3000, 9090, 9100 и 18080 свободны.

```bash
cd ~/monitoring
sudo docker compose config -q
sudo docker compose pull
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
curl -fsS http://127.0.0.1:9090/-/ready
```

На управляющем узле укажите свой ключ, пользователя и адрес VM. Оставьте SSH открытым.

```bash
ssh -N -o ExitOnForwardFailure=yes -i ~/.ssh/devops_vm \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.101
```

1. Через минуту проверьте три UP в [Prometheus](http://127.0.0.1:9090/targets). В запросе `up` должны быть три единицы.
2. При первом входе в [Grafana](http://127.0.0.1:3000) смените стандартный пароль администратора. Источник Prometheus с UID `prometheus-lab` создаётся автоматически.
3. В Dashboards → New → Import загрузите `dashboard.json`. Проверьте пять панелей за последние 15 минут. Для контейнера используется метка `name="monitoring-demo"`. CPU измеряется в процентах одного логического ядра, рабочий набор памяти в МиБ.

Для остановки выполните `sudo docker compose down` из каталога проекта и закройте туннель. При повторном запуске с тем же именем проекта подключатся прежние тома Prometheus и Grafana. Не удаляйте их. JSON сохраняет панели и запросы, история остаётся в Prometheus. Срок хранения до 7 суток, предел размера блоков 1 ГБ.
