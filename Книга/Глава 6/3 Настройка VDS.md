## 6.3. Настройка VDS

### О чем эта подглава
В этой части мы разберем с нуля, что такое **VDS** (виртуальный выделенный сервер), зачем он нужен бэкенду на FastAPI и Docker вместо обычного шаред-хостинга или запуска «на своем компе», приведем примеры провайдеров и шаги покупки сервера, а затем подготовим чистый VDS к запуску `TradePulse`: обновим систему, поставим **Docker Engine** и плагин **Docker Compose**, настроим файрвол **ufw** (`22`, `80`, `443`) и **fail2ban**, склонируем репозиторий в рабочую директорию и соберем боевой `.env` с надежными секретами.

* **Что сделаем:** разберем суть VDS, его плюсы для бэкенда и примеры популярных облачных провайдеров (например, **Timeweb Cloud** или **Beget**) и логику выбора и покупки тарифа; подключимся к VDS и обновим пакеты ОС; установим Docker Engine и Docker Compose plugin с работой без постоянного `sudo`; настроим правила `ufw` (`OpenSSH`, `80/tcp`, `443/tcp`) и `fail2ban`; создадим директорию `/opt/tradepulse`, склонируем `macalistervadim/tradepulse` и соберем боевой `.env` на базе `.env.example` с учетом требований `Settings` и `Bugsink` (`SECRET_KEY` от 50 символов).
* **Исходное состояние проекта:** зафиксирована структура проекта на начало главы 6 (`chapter-05-prometheus-grafana`), доступен удаленный репозиторий `https://github.com/macalistervadim/tradepulse`, а в `docker-compose.yml` уже настроены профили (`prod`, `observability`, `dev`, `test`, `tools`) и сеть `tradepulse-network`.
* **Ветка в репозитории:** `chapter-06-vds-nginx-ssl-prod` (итоговый срез боевого развертывания, Nginx/SSL и профиля `prod`).

> **Что почитать для углубления:**
> * Официальная документация Docker Engine (`docs.docker.com/engine/install/ubuntu`) — установка Docker и Compose plugin на Ubuntu и настройка прав доступа без `root`.
> * Документация Ubuntu по `ufw` (`help.ubuntu.com/community/UFW`) — управление правилами файрвола, профили приложений и безопасное включение правил на удаленном сервере.

---

### Что такое VDS, зачем он нужен и где его взять

**VDS** (*Virtual Dedicated Server*, часто рядом идет термин **VPS**) — это виртуальный сервер в дата-центре со своими выделенными ресурсами (ядра CPU, оперативная память RAM, диск NVMe, свой IP-адрес) и полной свободой внутри операционной системы (обычно Linux, например Ubuntu LTS).

Зачем он нужен для проекта вроде `TradePulse`:
* **Полный контроль над окружением:** на классическом виртуальном хостинге для сайтов нельзя нормально крутить свой Docker-стек с FastAPI, PostgreSQL, Nginx и контейнерами наблюдаемости (`bugsink`, `prometheus`, `grafana`). На VDS вы ставите любые пакеты, настраиваете сеть и сами управляете процессами.
* **Работа 24/7 без привязки к ноутбуку:** сервер крутится в дата-центре круглосуточно, не засыпает при закрытии крышки и не зависит от домашнего интернета или питания.
* **Белый IP и прозрачная сеть:** проще привязать домен (`A`-записью), выдать SSL-сертификаты Let's Encrypt, настроить Nginx и открыть только нужные порты.

#### Примеры провайдеров и как выбрать при покупке
В качестве примеров облачных площадок с виртуальными серверами можно посмотреть **Timeweb Cloud** (`timeweb.cloud`) или **Beget** (`beget.com`) (или любого другого привычного провайдера с Linux VDS/VPS). При оформлении заказа обычно обращают внимание на такие вещи:
1. **Локация дата-центра:** выбирайте регион ближе к вашей целевой аудитории или пользователям, чтобы снизить сетевые задержки.
2. **Ресурсы под задачи:** для старта учебного/боевого FastAPI-бэкенда с PostgreSQL хватает базовой конфигурации (например, 1–2 vCPU, 1–2 ГБ RAM и NVMe-диск), а если вдобавок запускать на том же сервере `bugsink`, `prometheus` и `grafana`, лучше сразу заложить запас по памяти, чтобы контейнеры не упирались в OOM.
3. **Операционная система и доступ:** при создании сервера выбираем свежий **Ubuntu LTS**, сразу добавляем свой **SSH-ключ** (либо забираем пароль/данные доступа из панели) и фиксируем полученный белый IP-адрес сервера.
4. **Биллинг:** у многих облачных провайдеров встречается почасовой или посуточный списание с баланса — на этапе тестов и экспериментов это удобно, потому что ненужный сервер можно остановить или удалить и не платить лишнего.

---

### Шаг 1. Подключение к VDS и обновление базовой системы

Свежий VDS после выдачи провайдером лучше сразу обновить и поставить минимальный набор утилит для работы с сертификатами, скачиванием и безопасностью.

Подключаемся по SSH (подставьте ваш IP или доменное имя и пользователя):

```bash
ssh root@your-vds-ip
```

Обновляем индексы пакетов, ставим обновления и базовые пакеты (`ca-certificates`, `curl`, `gnupg`, `git`, `ufw`, `fail2ban`):

```bash
apt update && apt upgrade -y
apt install -y ca-certificates curl gnupg git ufw fail2ban
```

Если вы планируете работать не из-под `root`, а от отдельного пользователя (например, `deploy`), создайте его и добавьте в `sudo`:

```bash
adduser deploy
usermod -aG sudo deploy
```

> **Важно:** перед тем как закрывать доступ по паролю или отключать вход под `root` в конфиге SSH, обязательно проверьте, что ваш SSH-ключ уже добавлен в `~/.ssh/authorized_keys` нужного пользователя и вход по ключу работает в отдельной сессии терминала.

---

### Шаг 2. Установка Docker Engine и Docker Compose plugin

На VDS нам понадобятся актуальные Docker Engine и `docker compose` (V2 plugin), чтобы поднимать контейнеры из нашего `docker-compose.yml` через профили.

Подключим официальный репозиторий Docker для Ubuntu и установим пакеты:

```bash
install -m 0755 -d /etc/apt/keyrings
curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Добавим рабочего пользователя (например, `deploy` или текущий `$USER`) в группу `docker`, чтобы запускать `docker compose` без `sudo`:

```bash
usermod -aG docker "${SUDO_USER:-$USER}"
```

Перезайдите в SSH-сессию (или выполните `newgrp docker`) и проверьте работу Docker и Compose:

```bash
docker version
docker compose version
```

---

### Шаг 3. Настройка файрвола `ufw` и `fail2ban`

На боевом сервере не стоит оставлять открытыми лишние порты. Для связки «SSH + Nginx (HTTP/HTTPS) + Docker с обратным проксированием» нам достаточно:
* `OpenSSH` (`22/tcp`, либо ваш кастомный SSH-порт, если вы его меняли) — чтобы не потерять доступ к серверу;
* `80/tcp` — для HTTP-проверок Let's Encrypt и редиректа на HTTPS в Nginx;
* `443/tcp` — для защищенного HTTPS-трафика к API.

Настроим и включим `ufw`:

```bash
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable
ufw status verbose
```

Обратите внимание: если вы публикуете порт `8000` на интерфейсе `127.0.0.1:8000` (локально для Nginx), он не торчит напрямую в интернет, а весь внешний трафик идет через `80` и `443` на Nginx.

Также убедимся, что `fail2ban` запущен и защищает SSH от перебора паролей:

```bash
systemctl enable --now fail2ban
systemctl status fail2ban --no-pager
```

---

### Шаг 4. Рабочая директория проекта и боевой `.env`

Выберем понятную единую директорию на сервере — например, `/opt/tradepulse` — и склонируем туда репозиторий `macalistervadim/tradepulse` (на нужную ветку главы 6 или актуальный коммит):

```bash
mkdir -p /opt/tradepulse
chown -R "${SUDO_USER:-$USER}:${SUDO_USER:-$USER}" /opt/tradepulse
git clone [https://github.com/macalistervadim/tradepulse.git](https://github.com/macalistervadim/tradepulse.git) /opt/tradepulse
cd /opt/tradepulse
git checkout chapter-06-vds-nginx-ssl-prod
```

Создадим боевой файл `.env` на основе `.env.example` и ограничим права доступа к нему (`600`), чтобы посторонние локальные пользователи не прочитали секреты:

```bash
cp .env.example .env
chmod 600 .env
```

Сгенерируем стойкие значения для критичных секретов прямо в терминале:

```bash
# Секрет для JWT (не короче 32 символов согласно Settings.jwt_secret_key)
python3 -c "import secrets; print('JWT_SECRET_KEY=' + secrets.token_urlsafe(48))"

# Секрет для Bugsink (строго от 50 символов из-за проверки Django security.W009)
python3 -c "import secrets; print('BUGSINK_SECRET_KEY=' + secrets.token_urlsafe(54))"
```

Заполним в `.env` ключевые боевые параметры:
* `ENVIRONMENT=production` и `DEBUG=false`;
* надежные `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` (и при запуске внутри сети Docker — корректный хост базы);
* сгенерированный `JWT_SECRET_KEY`;
* `CORS_ORIGINS` с реальными доменами фронтенда/клиентов (без `*` в продакшене, если используются credentials);
* при необходимости — `LOGFIRE_TOKEN`, `SENTRY_DSN`, `METRICS_ENABLED=true`, `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` и сгенерированный `BUGSINK_SECRET_KEY` (длиннее 50 символов).

> **Грабли: Частые ошибки при первичной настройке VDS**  
> 1. **Включили `ufw enable` и забыли открыть `OpenSSH` / свой порт SSH:** всегда сначала разрешайте SSH (`ufw allow OpenSSH` или ваш порт), и только потом включайте `ufw`.  
> 2. **Слабый или короткий `BUGSINK_SECRET_KEY` в боевом `.env`:** при запуске профиля `observability` Bugsink падает на `bugsink-manage check --deploy --fail-level WARNING` с ошибкой `security.W009`, если ключ короче 50 символов или содержит мало уникальных символов — генерируйте ключ длиной от 50+ символов.  
> 3. **Забыли `ENVIRONMENT=production` в `.env`:** если оставить `development` или `test`, поведение окружения и телеметрии на сервере будет отличаться от боевого.  
> 4. **Оставили открытыми лишние порты в файрволе (`8000`, `8001`, `9090`, `3001`) без нужды:** держите наружу только `22`, `80` и `443`, а внутренние сервисы либо не публикуйте наружу, либо закрывайте на уровне файрвола/прокси.

---

### Контрольная точка
К этому моменту VDS выбран, куплен и подготовлен к выпуску SSL-сертификатов и запуску `TradePulse`:
1. Разобрали, что такое VDS, зачем он нужен бэкенду, на что смотреть при выборе провайдера и тарифа, обновили ОС, установили Docker Engine и Docker Compose plugin, настроили доступ без постоянного `sudo`.
2. Включен файрвол `ufw` с разрешенными портами для SSH, `80/tcp` и `443/tcp`, запущен `fail2ban`.
3. Репозиторий `macalistervadim/tradepulse` склонирован в `/opt/tradepulse`, создан защищенный `.env` с боевыми настройками и стойкими ключами.
