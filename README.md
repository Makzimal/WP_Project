WP_Project — развёртывание и запуск
WordPress-сайт с локальным окружением на DDEV. Репозиторий содержит ядро
WordPress, конфигурацию DDEV и набор плагинов интернет-магазина:

WooCommerce — магазин;
WP All Import и WooCommerce XML/CSV Product Import — импорт товаров из XML/CSV;
Visa Acceptance Solutions — платёжный шлюз;
Akismet, Hello Dolly — стандартные плагины;
темы: Twenty Twenty-Three, Twenty Twenty-Four, Twenty Twenty-Five.
Окружение (файл .ddev/config.yaml):

Параметр	Значение
Тип проекта	wordpress
Имя проекта	Wordpress
PHP	8.4 (nginx-fpm)
База данных	MariaDB 11.8
Composer	2
Node.js	24
Адрес сайта	https://wordpress.ddev.site
Важно: в репозитории нет дампа базы данных. После первого запуска база
пустая — WordPress устанавливается штатным мастером установки (занимает
пару минут), либо импортируется готовый дамп (см. раздел «Импорт дампа БД»).

Требования
Нужны только Docker и DDEV — PHP, веб-сервер и база данных работают
в контейнерах, на хост-машину их ставить не надо.

1. Docker
ОС	Что ставить
Windows 10/11	Docker Desktop с включённым WSL2 (рекомендуется работать внутри WSL2, см. ниже)
macOS	Docker Desktop или Colima
Linux	docker-ce + docker-compose plugin
Проверка: команда docker ps выполняется без ошибок.

2. DDEV
Windows (внутри WSL2, дистрибутив Ubuntu):

Bash

# однократно, в Windows PowerShell:
Set-ExecutionPolicy Bypass -Scope Process -Force
wsl --install   # если WSL ещё нет

# внутри WSL2 (Ubuntu):
sudo apt-get update && sudo apt-get install -y curl
curl -fsSL https://ddev.com/install.sh | bash
macOS:

Bash

brew install ddev/ddev/ddev
Linux (Debian/Ubuntu):

Bash

curl -fsSL https://ddev.com/install.sh | bash
После установки (любая ОС) установите локальный корневой сертификат,
чтобы браузер доверял https://*.ddev.site:

Bash

mkcert -install
ddev --version
Полная инструкция: https://docs.ddev.com/en/stable/users/install/ddev-installation/

Быстрый старт
Bash

# 1. Клонировать репозиторий
git clone https://github.com/Makzimal/WP_Project.git
cd WP_Project

# 2. Запустить окружение (при первом старте DDEV скачает образы — несколько минут)
ddev start

# 3. Открыть сайт в браузере
ddev launch
Команда ddev start поднимает контейнеры (веб-сервер + MariaDB),
автоматически связывает wp-config.php с wp-config-ddev.php и выводит
адреса проекта. Дальше возможны два сценария: чистая установка или
импорт существующего дампа.

Первый запуск: чистая установка WordPress
Так как дампа БД в репозитории нет, при первом открытии
https://wordpress.ddev.site WordPress покажет мастер установки:

Выберите язык.
Шаг с данными базы пропускается — подключение к MariaDB уже настроено
в wp-config-ddev.php (база db, пользователь db, пароль db, хост db).
Задайте название сайта, логин и пароль администратора, e-mail.
Войдите в админку: https://wordpress.ddev.site/wp-admin/
То же самое через WP-CLI (уже встроен в DDEV) вместо мастера:

Bash

ddev wp core install \
  --url="https://wordpress.ddev.site" \
  --title="WP Project" \
  --admin_user="admin" \
  --admin_password="смените-пароль" \
  --admin_email="admin@example.com"
Активация темы и плагинов
Файлы плагинов уже лежат в wp-content/plugins, но в чистой базе они
не активированы. Через админку: «Плагины» → «Активировать». Через WP-CLI:

Bash

# При необходимости довести ядро и языковые пакеты до актуальных версий
ddev wp core update
ddev wp core update-db

# Активировать тему (например, Twenty Twenty-Five)
ddev wp theme activate twentytwentyfive

# Активировать плагины магазина
ddev wp plugin activate akismet
ddev wp plugin activate woocommerce
ddev wp plugin activate wp-all-import
ddev wp plugin activate woocommerce-xml-csv-product-import
ddev wp plugin activate visa-acceptance-solutions
После активации WooCommerce при первом входе на его страницы запустится
мастер первичной настройки магазина (валюта, страна, страницы магазина).
Плагины WP All Import и Visa Acceptance Solutions могут запросить
лицензионные ключи — они вводятся в админке в настройках соответствующих
плагинов и в репозитории не хранятся.

Проверить состояние:

Bash

ddev wp plugin list
ddev wp theme list
ddev wp core version
Импорт дампа БД (если есть готовая база)
Если у вас есть дамп рабочей базы (например, с уже настроенным магазином),
чистая установка не нужна:

Bash

ddev start
ddev import-db --file=/путь/к/dump.sql        # поддерживаются также .sql.gz
Если дамп сделан с другого домена, поменяйте URL в базе:

Bash

ddev wp search-replace 'https://старый-домен' 'https://wordpress.ddev.site'
Проверьте URL:

Bash

ddev wp option get home
ddev wp option get siteurl
Экспорт текущей базы в файл:

Bash

ddev export-db --file=backup.sql.gz
Адреса и доступы
Что	Адрес / данные
Сайт	https://wordpress.ddev.site
Админка	https://wordpress.ddev.site/wp-admin/
Mailpit (перехват почты)	https://wordpress.ddev.site:8026 или ddev launch -m
phpMyAdmin	ddev launch -p
База изнутри контейнера	хост db, база db, пользователь db, пароль db
База с хост-машины	смотрите вывод ddev describe (динамический порт)
Логин/пароль администратора — те, что заданы при установке (или взяты
из импортированного дампа). Сброс пароля админа:

Bash

ddev wp user update admin --user_pass="новый-пароль"
Письма, отправляемые WordPress (восстановление пароля, уведомления
заказов), никуда не уходят — их перехватывает Mailpit.

Ежедневная работа
Bash

ddev start          # запустить проект
ddev stop           # остановить (данные сохраняются)
ddev restart        # перезапустить
ddev describe       # адреса, порты, статус контейнеров
ddev ssh            # shell внутри веб-контейнера
ddev wp <команда>   # любая команда WP-CLI
ddev logs           # логи веб-сервера
ddev import-db --file=dump.sql     # импорт базы
ddev export-db --file=backup.sql.gz # экспорт базы
ddev delete --omit-snapshot        # удалить проект и его базу (файлы останутся)
Включение Xdebug для отладки (замедляет сайт, выключайте после работы):

Bash

ddev xdebug on
ddev xdebug off
Особенности для Windows
Клонируйте репозиторий внутрь файловой системы WSL2 (например,
~/projects/WP_Project в Ubuntu), а не в C:\Users... — работа с файлами
из Windows-диска через Docker в разы медленнее.
DDEV ставится и запускается внутри WSL2-дистрибутива, а не в PowerShell.
mkcert -install выполняется один раз в WSL2 для доверенных
сертификатов; браузер в Windows будет доверять сайту автоматически,
так как хранилище сертификатов общее. Если браузер всё же ругается,
откройте https://wordpress.ddev.site и примите исключение или
переустановите сертификат: ddev stop && mkcert -install && ddev start.
Troubleshooting
Порты 80/443 заняты (Skype, IIS, другой веб-сервер, второй DDEV-проект):

Bash

# остановите мешающее приложение или поменяйте порты:
ddev config --router-http-port=8080 --router-https-port=8443
ddev start
wordpress.ddev.site не открывается: проверьте docker ps, затем
ddev describe — там будут фактические адреса. При отсутствии DNS
добавьте запись в hosts (ddev start обычно делает это сам и просит
права администратора; при отказе добавьте вручную:
127.0.0.1 wordpress.ddev.site).

Ошибка подключения к базе после клонирования: убедитесь, что проект
запущен (ddev start), а wp-config-ddev.php на месте. wp-config.php
подключает этот файл, только когда запущен под DDEV; вне DDEV
(обычный хостинг) потребуется отдельный wp-config.php с реальными
данными БД — см. раздел ниже.

Изменили .ddev/config.yaml — примените: ddev restart.

Конфликт имени проекта (уже есть другой проект с name: Wordpress):
переименуйте через ddev config --project-name=wp-project && ddev restart,
адрес изменится на https://wp-project.ddev.site.

Развёртывание на обычном хостинге (без DDEV)
Репозиторий изначально рассчитан на локальную разработку через DDEV.
Для боевого сервера:

Скопируйте файлы репозитория в корень сайта (любым способом: git,
rsync, FTP).
Создайте базу MySQL/MariaDB на хостинге.
Удалите строку подключения wp-config-ddev.php или обеспечьте свой
wp-config.php: впишите DB_NAME, DB_USER, DB_PASSWORD, DB_HOST
от хостинга (образец — wp-config-sample.php).
Импортируйте дамп базы и выполните замену домена:
wp search-replace 'https://wordpress.ddev.site' 'https://ваш-домен'.
Проверьте права на wp-content/uploads (запись для веб-сервера).
Для повседневной разработки проще продолжать использовать DDEV,
а на хостинг переносить изменённые файлы и дамп базы.

Структура репозитория
text

WP_Project/
├── .ddev/                # конфигурация локального окружения DDEV
├── wp-admin/             # ядро WordPress (админка)
├── wp-includes/          # ядро WordPress (библиотеки)
├── wp-content/
│   ├── plugins/          # woocommerce, wp-all-import,
│   │                     # woocommerce-xml-csv-product-import,
│   │                     # visa-acceptance-solutions, akismet, hello.php
│   ├── themes/           # twentytwentythree / twentytwentyfour / twentytwentyfive
│   ├── uploads/          # загруженные файлы (медиа, импорты, логи WooCommerce)
│   └── languages/        # языковые пакеты
├── wp-config.php         # сгенерирован DDEV, подключает wp-config-ddev.php
├── wp-config-ddev.php    # доступы к контейнерной БД (db/db/db)
└── index.php + остальные файлы ядра
