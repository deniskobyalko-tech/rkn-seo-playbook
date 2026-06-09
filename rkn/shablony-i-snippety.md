# Рабочие шаблоны и сниппеты

Готовые блоки кода / текста для копирования при запуске нового проекта.

> [Назад к обзору](./README.md)

---

## 1. Чекбокс согласия в форме (HTML)

```html
<label class="form__consent">
  <input type="checkbox" name="consent" required checked>
  <span>Соглашаюсь с
    <a href="/privacy/" target="_blank" rel="noopener">Политикой конфиденциальности</a>
    и
    <a href="/terms/" target="_blank" rel="noopener">Пользовательским соглашением</a>
  </span>
</label>
```

CSS-минимум:
```css
.form__consent { display:flex; gap:8px; align-items:flex-start; font-size:13px; line-height:1.4; }
.form__consent input { margin-top:3px; }
.form__consent a { text-decoration: underline; }
```

## 2. Cookie/consent banner (статика, vanilla JS)

```html
<div id="consent-banner" role="dialog" aria-labelledby="consent-title" style="display:none">
  <div class="consent__inner">
    <div class="consent__text">
      <strong id="consent-title">Обработка персональных данных</strong>
      <p>Используя сайт, вы соглашаетесь с обработкой файлов cookies и персональных данных согласно
         <a href="/privacy/" target="_blank">Политике конфиденциальности</a>
         и <a href="/terms/" target="_blank">Пользовательскому соглашению</a>.
         Это требование 152-ФЗ.</p>
    </div>
    <div class="consent__actions">
      <button id="consent-accept" class="consent__btn--primary">Принимаю</button>
      <button id="consent-decline" class="consent__btn--ghost">Закрыть</button>
    </div>
  </div>
</div>

<script>
(function () {
  var KEY = '<brand>_consent_v1';
  var banner = document.getElementById('consent-banner');
  if (!localStorage.getItem(KEY)) banner.style.display = 'block';
  function dismiss(accepted) {
    localStorage.setItem(KEY, accepted ? 'accepted' : 'closed');
    banner.style.display = 'none';
    if (accepted && window.ym) ym(<COUNTER_ID>, 'reachGoal', 'consent_accepted');
  }
  document.getElementById('consent-accept').addEventListener('click', function() { dismiss(true); });
  document.getElementById('consent-decline').addEventListener('click', function() { dismiss(false); });
})();
</script>
```

## 3. Cookie-banner для Next.js (client component, мультилокаль)

Подключается в `app/[locale]/layout.tsx`:

```tsx
import { ConsentBanner } from '@/components/chrome/ConsentBanner';
// ...
<NextIntlClientProvider>
  <Header />
  {children}
  <Footer locale={locale} />
  <ConsentBanner locale={locale as Locale} />
</NextIntlClientProvider>
```

⚠️ **Важно для мобильной вёрстки:** в column flex-direction `flex: 1 1 480px` для `.consent-banner__text` интерпретируется как **высота 480px** — баннер растягивается на полэкрана. На мобиле обязательно сбрасывать: `.consent-banner__text { flex: none }` и `.consent-banner__actions { flex: none }`.

CSS-фрагмент с фиксом:
```css
@media (max-width: 720px) {
  .consent-banner__inner { flex-direction: column; align-items: stretch; justify-content: flex-start; gap: 10px; padding: 12px 14px; }
  .consent-banner__text { flex: 0 0 auto; }
  .consent-banner__actions { flex: 0 0 auto; justify-content: stretch; gap: 8px; }
  .consent-banner__btn { flex: 1 1 0; padding: 10px 14px; font-size: 13px; min-height: 38px; }
}
```

## 4. Footer-ссылки на легалку

```html
<div class="footer__bottom">
  <span>© 2026 <Brand></span>
  <span>
    <a href="/privacy/">Политика конфиденциальности</a> ·
    <a href="/terms/">Пользовательское соглашение</a>
  </span>
</div>
```

## 5. Скрипт ежедневного бэкапа БД

Полный скрипт см. [03 — Технические меры на VPS](./03-tehnicheskie-mery-vps.md) раздел 5. Установка:

```bash
# На VPS
chmod +x /usr/local/bin/backup-databases.sh
ln -sf /usr/local/bin/backup-databases.sh /etc/cron.daily/backup-databases
# Проверить
/usr/local/bin/backup-databases.sh
ls -la /var/backups/db/postgres /var/backups/db/sqlite
```

## 6. ClamAV в одну команду

```bash
DEBIAN_FRONTEND=noninteractive apt-get install -y clamav clamav-daemon clamav-freshclam && \
systemctl stop clamav-freshclam && \
freshclam --quiet && \
systemctl enable --now clamav-freshclam && \
systemctl is-active clamav-freshclam
```

## 7. nginx security headers (snippet)

```nginx
# /etc/nginx/snippets/security-headers.conf
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header X-XSS-Protection "1; mode=block" always;
```

Подключить в каждом `server { ... }`:
```nginx
include /etc/nginx/snippets/security-headers.conf;
```

## 8. UFW в одну команду

```bash
ufw default deny incoming && \
ufw default allow outgoing && \
ufw allow 22/tcp && \
ufw allow 80/tcp && \
ufw allow 443/tcp && \
ufw enable && \
ufw status verbose
```

## 9. SSH only by keys

```bash
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
systemctl restart ssh
# Проверить, что свой ключ в ~/.ssh/authorized_keys ДО рестарта!
```

## 10. Telegram-бот через прокси

```python
# requirements.txt
aiogram>=3.0
aiohttp-socks

# bot.py
from aiogram import Bot
from aiogram.client.session.aiohttp import AiohttpSession

session = AiohttpSession(proxy="http://127.0.0.1:2080")
bot = Bot(token=os.environ["BOT_TOKEN"], session=session)
```

## 11. Проверка реестра РКН по ИНН (с РФ-IP)

```bash
curl -sL --max-time 25 "https://pd.rkn.gov.ru/operators-registry/operators-list/?inn=<ИНН>" \
  | grep -oE '77-[0-9]{2}-[0-9]{6}' | head -5
```

Если возвращает регистрационный номер формата `77-XX-XXXXXX` — оператор есть в реестре. Пусто = подавать первичное уведомление.

## 12. Проверка локации хостера

```bash
curl -s ipinfo.io/<IP> | python3 -m json.tool
# Ищем: "country":"RU"
```

## 13. Тестовое восстановление БД (для ежегодного аудита)

```bash
# PostgreSQL
sudo -u postgres createdb <dbname>_audit_test
gunzip < /var/backups/db/postgres/<dbname>-<date>.sql.gz | sudo -u postgres psql <dbname>_audit_test
sudo -u postgres psql -d <dbname>_audit_test -c "SELECT count(*) FROM <main_table>;"
sudo -u postgres dropdb <dbname>_audit_test

# SQLite
gunzip -k /var/backups/db/sqlite/<name>-<date>.sqlite.gz
sqlite3 /var/backups/db/sqlite/<name>-<date>.sqlite ".tables"
rm /var/backups/db/sqlite/<name>-<date>.sqlite
```

---

## Стандартные тексты для Политики обработки ПД (RU)

### Раздел «Меры защиты»

> Оператор применяет необходимые правовые, организационные и технические меры для защиты персональных данных от неправомерного или случайного доступа, уничтожения, изменения, блокирования, копирования, распространения и иных неправомерных действий, в том числе:
>
> - Шифрование данных при передаче (HTTPS/TLS)
> - Идентификация и аутентификация субъектов и объектов доступа к информационным системам персональных данных
> - Управление доступом сотрудников к данным по принципу минимально необходимых полномочий
> - Антивирусная защита и обновление программного обеспечения
> - Регистрация событий безопасности и контроль защищённости данных
> - Резервное копирование баз данных
> - Внутренние регламенты работы с персональными данными и обучение сотрудников
> - Назначение ответственного за организацию обработки персональных данных

### Раздел «Трансграничная передача»

> Оператор не осуществляет целенаправленной трансграничной передачи персональных данных. Все базы данных, содержащие персональные данные граждан Российской Федерации, размещены на серверах, расположенных на территории Российской Федерации, в соответствии с ч. 5 ст. 18 Закона.
>
> В случае возникновения необходимости трансграничной передачи Оператор предварительно уведомит Роскомнадзор в порядке, установленном ст. 12 Закона.

### Раздел «Telegram-бот»

> При использовании Telegram-бота Оператора передача отдельных данных Пользователя (имя, username, Telegram ID, текст сообщений) осуществляется через серверы Telegram Messenger LLP. Пользователь, направляя сообщение боту, добровольно использует функциональность сервиса Telegram и соглашается с политикой конфиденциальности Telegram.

### Раздел «Ответственный за организацию обработки ПД»

> В соответствии со ст. 22.1 Закона Оператор назначил ответственного за организацию обработки персональных данных. Контакты для обращений по вопросам обработки персональных данных:
>
> - Email: `<email>`
> - Телефон: `<phone>`

### Универсальный «Перечень действий с ПД»

> Сбор, запись, систематизация, накопление, хранение, уточнение (обновление, изменение), извлечение, использование, передача (предоставление), обезличивание, блокирование, удаление, уничтожение персональных данных, в том числе с помощью средств вычислительной техники.

### Универсальные «Способы обработки»

> Обработка персональных данных осуществляется смешанным способом — с помощью средств вычислительной техники с передачей полученной информации по внутренней сети Оператора, с передачей информации через сеть Интернет (HTTPS/TLS), с ведением документов на бумажных носителях.

---

## Связанные разделы

- [00 — Обзор и чек-листы](./README.md)
- [01 — Требования к сайту](./01-trebovaniya-k-saytu.md)
- [02 — Внутренние документы](./02-vnutrennie-dokumenty.md)
- [03 — Технические меры на VPS](./03-tehnicheskie-mery-vps.md)
- [04 — Подача уведомления в РКН](./04-podacha-uvedomleniya-rkn.md)
- [05 — Реагирование на инциденты](./05-reagirovanie-na-incidenty.md)
