# 03 — Технические меры на VPS

Что и как должно быть настроено на сервере, чтобы соответствовать требованиям ФЗ № 152, ПП РФ № 1119 и приказа ФСТЭК № 21 для уровня защищённости **УЗ-3** (типовой кейс для SaaS / маркетингового бота).

> [Назад к обзору](./README.md)

---

## 1. Сервер физически в РФ (ч. 5 ст. 18 152-ФЗ)

**Обязательно** для любых баз данных с ПД граждан РФ.

**Проверка:**
```bash
curl -s ipinfo.io/<IP>
# Должно быть: "country":"RU","city":"Moscow" (или другой РФ-город)
```

**Хорошие хостеры с РФ-датацентрами:**
- VDSina (`hosted-by-vdsina.ru`) — Москва, Санкт-Петербург
- Selectel (`selectel.ru`) — Москва, СПб
- Timeweb (`timeweb.cloud`) — РФ
- Рег.ру (`reg.ru`) — РФ
- Yandex.Cloud — РФ

**❌ Запрещены:** Hetzner, DigitalOcean, AWS, GCP, Vultr (даже их «франкфуртские» зоны — это не РФ). Любой хостер с серверами вне РФ.

**Доказательство для РКН:**
- Скриншот личного кабинета хостера с указанием локации
- Копия договора с хостером
- Распечатка ipinfo.io

## 2. HTTPS на всех endpoint

```bash
# Let's Encrypt + certbot
apt install certbot python3-certbot-nginx
certbot --nginx -d example.com -d www.example.com
# Автообновление через timer:
systemctl status certbot.timer
```

**Минимум в nginx:**
```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers HIGH:!aNULL:!MD5;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

## 3. SSH только по ключам

```bash
# /etc/ssh/sshd_config
PasswordAuthentication no
PermitRootLogin prohibit-password
PubkeyAuthentication yes
```

`systemctl restart ssh`. Перед этим — добавить свой ключ в `~/.ssh/authorized_keys`.

## 4. Межсетевой экран (UFW)

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status verbose
```

**Не открывать backend-порты (3002, 8000, 8011, etc.) на 0.0.0.0** — они должны слушать только на `127.0.0.1`. Nginx проксирует.

## 5. Резервное копирование БД (ежедневно, ротация 7 дней)

**Скрипт `/usr/local/bin/backup-databases.sh`** (универсальный, поддерживает PostgreSQL + SQLite):

```bash
#!/bin/bash
set -euo pipefail

DATE=$(date +%Y%m%d-%H%M)
PG_DIR=/var/backups/db/postgres
SQ_DIR=/var/backups/db/sqlite
RETAIN_DAYS=7

mkdir -p "$PG_DIR" "$SQ_DIR"

# PostgreSQL: dump every non-template DB plus globals
sudo -u postgres pg_dumpall --globals-only 2>/dev/null | gzip > "$PG_DIR/_globals-$DATE.sql.gz"
DBS=$(sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datistemplate = false AND datname <> 'postgres';")
for db in $DBS; do
    sudo -u postgres pg_dump "$db" 2>/dev/null | gzip > "$PG_DIR/$db-$DATE.sql.gz"
done

# SQLite: hot copy for every app DB (адаптировать пути под проект)
for src in /opt/<app>/data/*.sqlite; do
    [ -f "$src" ] || continue
    name=$(basename "$src" .sqlite)
    sqlite3 "$src" ".backup '$SQ_DIR/$name-$DATE.sqlite'" 2>/dev/null
    gzip -f "$SQ_DIR/$name-$DATE.sqlite"
done

# Retention
find "$PG_DIR" -name "*.gz" -mtime +$RETAIN_DAYS -delete
find "$SQ_DIR" -name "*.gz" -mtime +$RETAIN_DAYS -delete

logger -t db-backup "ok pg=$(ls $PG_DIR/*-$DATE.sql.gz 2>/dev/null | wc -l) sqlite=$(ls $SQ_DIR/*-$DATE.sqlite.gz 2>/dev/null | wc -l)"
```

**Установка:**
```bash
chmod +x /usr/local/bin/backup-databases.sh
ln -sf /usr/local/bin/backup-databases.sh /etc/cron.daily/backup-databases
```

cron.daily запускает раз в сутки автоматически (около 06:25 UTC). Файлы в `/var/backups/db/postgres/` и `/var/backups/db/sqlite/`.

**Тестовое восстановление** (раз в год для аудита):
```bash
gunzip < /var/backups/db/postgres/<dbname>-<date>.sql.gz | psql <dbname>_test
```

## 6. Антивирус (ClamAV + freshclam)

```bash
DEBIAN_FRONTEND=noninteractive apt-get install -y clamav clamav-daemon clamav-freshclam
systemctl stop clamav-freshclam
freshclam --quiet  # первое обновление БД сигнатур
systemctl enable --now clamav-freshclam
```

`clamav-daemon` обычно неактивен по умолчанию (требует много RAM, не нужен для compliance). Достаточно `clamav-freshclam` (active = ежедневное обновление БД).

**Ad-hoc сканирование** (можно запускать раз в неделю/месяц):
```bash
clamscan -ri /var/www /opt
```

Лог в `/var/log/clamav/`.

## 7. Логирование (нужно для аудита)

**Уже есть «из коробки»:**
- `nginx access/error logs` — `/var/log/nginx/`
- `journald` — `journalctl -u <service>` для всех systemd-сервисов
- `auth.log` — `/var/log/auth.log` (SSH, sudo)

**Ротация** настроена через `logrotate` (по умолчанию):
```bash
ls /etc/logrotate.d/
# nginx, rsyslog, ufw, ...
```

**Для compliance** в Положении достаточно сослаться на эти логи как «регистрацию событий безопасности». Отдельный SIEM не требуется для УЗ-3.

## 8. Автоматические обновления безопасности

```bash
apt install unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades
# Включит /etc/apt/apt.conf.d/20auto-upgrades с APT::Periodic::Unattended-Upgrade "1";
```

Проверка:
```bash
systemctl status apt-daily.timer
systemctl status apt-daily-upgrade.timer
```

## 9. Изоляция backend-сервисов

Все application-сервисы (Next.js, FastAPI, Telegram-боты) должны слушать **только на loopback** (`127.0.0.1`):

```python
# FastAPI / uvicorn
uvicorn.run(app, host="127.0.0.1", port=8011)
```

```javascript
// Next.js standalone server.js
process.env.HOSTNAME = '127.0.0.1';
```

Nginx проксирует с публичного :443 на loopback-порт. Это закрывает direct-attack surface.

## 10. Telegram-боты — прокси для API

Телеграм заблокирован в РФ — без прокси с РФ-сервера API недоступно. Решение:

```bash
# /etc/sing-box/config.json — outbound через allowed-cdn
# Запускается systemd-сервисом, слушает 127.0.0.1:2080 (HTTP+SOCKS5)
```

В коде бота:
```python
from aiogram import Bot
from aiogram.client.session.aiohttp import AiohttpSession
session = AiohttpSession(proxy="http://127.0.0.1:2080")
bot = Bot(token=TOKEN, session=session)
```

Зависимость: `pip install aiohttp-socks`.

## 11. Чек-лист ежегодного аудита (для Акта)

| Проверка | Команда |
|---|---|
| Сертификаты не истекли | `certbot certificates` |
| Бэкапы за последние 7 дней | `ls -la /var/backups/db/postgres/ /var/backups/db/sqlite/` |
| Антивирус активен | `systemctl is-active clamav-freshclam` |
| База сигнатур свежая | `freshclam --version && ls -la /var/lib/clamav/` |
| UFW настроен | `ufw status verbose` |
| Сервер в РФ | `curl -s ipinfo.io` |
| Тестовое восстановление БД | `gunzip < <dump> \| psql <dbname>_test` |
| Подозрительные логи SSH | `grep -i "Failed password\|Invalid user" /var/log/auth.log \| wc -l` |

---

## Связанные разделы

- [00 — Обзор и чек-листы](./README.md)
- [02 — Внутренние документы](./02-vnutrennie-dokumenty.md) — приказ № 03-ПД ссылается на эти меры
- [Рабочие шаблоны и сниппеты](./shablony-i-snippety.md) — готовые скрипты
