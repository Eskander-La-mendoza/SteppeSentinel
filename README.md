# Steppe Sentinel: инструкция по установке и запуску

Здесь описано, из каких частей состоит проект, что записать в `.env`, как запустить базу данных и как подключить аккаунт Copernicus.

## Что делает проект

Steppe Sentinel помогает наблюдать за пастбищами по спутниковым снимкам Sentinel-2.

Обычный порядок работы:

1. Вы регистрируетесь или входите в систему.
2. Рисуете на карте границу пастбища.
3. Система ищет снимки Sentinel-2 за выбранный год.
4. Фоновый обработчик загружает спектральные каналы и считает NDVI и NDMI.
5. Результат сохраняется в PostgreSQL.
6. На карте появляются цветной растр, показатели и статистика.
7. ML-модуль группирует похожие спектральные пиксели и формирует объяснимое заключение.

NDVI показывает активность зелёной растительности. NDMI показывает относительную влажность растительного покрова. Эти индексы не являются прямой оценкой кормовой ценности или допустимой нагрузки скота.

## Структура проекта

```text
папка-проекта/
├── apps/
│   ├── frontend/       интерфейс сайта Steppe Sentinel
│   ├── backend/        REST API, регистрация, роли и работа с базой
│   └── worker/         фоновые задачи Copernicus, NDVI, NDMI и ML
├── packages/
│   ├── gis/            проверка полигонов и расчёт площади
│   ├── satellite/      запросы к Copernicus Data Space
│   ├── ml/             спектральные признаки и ML-кластеризация
│   └── shared/         общие типы и правила для всех частей проекта
├── database/
│   └── migrations/     таблицы PostgreSQL и изменения структуры базы
├── docker/             инструкции сборки Docker-образов
├── docker-compose.yml  запуск всех сервисов одной командой
├── .env.example        безопасный пример настроек
└── README.md           эта инструкция
```

### `frontend`

Всё, что вы видите в браузере: вход, карта, пастбища, NDVI/NDMI, ML-заключение, отчёты, настройки и управление пользователями. Интерфейс работает на русском, казахском и английском языках.

### `backend`

Принимает запросы от интерфейса, проверяет пользователя и роль, читает и записывает данные в PostgreSQL. Пароли сохраняются только в виде `scrypt`-хеша. Сессия передаётся через защищённую `HttpOnly` cookie.

### `worker`

Выполняет долгую работу в фоне: ищет снимки, загружает каналы Sentinel-2, создаёт месячные композиты, считает индексы и запускает ML-анализ. Очередь задач хранится в Redis.

### `postgres`

PostgreSQL с расширением PostGIS хранит пользователей, полигоны пастбищ, спутниковые сцены, статистику и растры. База лежит в отдельном томе `postgres_data`, поэтому обычный перезапуск контейнеров данные не удаляет.

### `redis`

Хранит очередь фоновых задач. Например, после нажатия «Найти Sentinel-2» backend добавляет задачу в Redis, а worker забирает и выполняет её.

## Что нужно установить

- Docker Desktop (Docker Compose уже входит в него);
- минимум 4 ГБ свободной оперативной памяти;
- свободные порты `3000` и `4000`.

Node.js, PostgreSQL, Redis и GDAL отдельно устанавливать не нужно: Docker поднимет всё сам.

## Как получить проект

Распакуйте скачанный архив или клонируйте репозиторий. Откройте терминал в корне проекта, то есть в папке, где лежит `docker-compose.yml`. Все команды ниже выполняются из неё.

## Создание файла `.env`

В корне проекта есть `.env.example`. Скопируйте его в `.env`.

PowerShell:

```powershell
Copy-Item .env.example .env
```

Linux или macOS:

```bash
cp .env.example .env
```

Файл `.env` содержит ваши пароли и секрет Copernicus. Он добавлен в `.gitignore`. Не отправляйте его в GitHub и не пересылайте посторонним.

## Готовый `.env` для первого демонстрационного запуска

С этим вариантом Copernicus пока не нужен: система создаст демонстрационные спутниковые данные.

```dotenv
NODE_ENV=development
DEMO_MODE=true

POSTGRES_DB=steppe_sentinel
POSTGRES_USER=sentinel
POSTGRES_PASSWORD=CHANGE_ME_DB_PASSWORD
DATABASE_URL=postgresql://sentinel:CHANGE_ME_DB_PASSWORD@postgres:5432/steppe_sentinel
REDIS_URL=redis://redis:6379

API_PORT=4000
FRONTEND_PORT=3000
CORS_ORIGIN=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:4000/api
NEXT_PUBLIC_DEMO_MODE=true

COPERNICUS_CLIENT_ID=
COPERNICUS_CLIENT_SECRET=
COPERNICUS_TIMEOUT_MS=30000

COOKIE_SECURE=false
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=CHANGE_ME_ADMIN_PASSWORD_1
ADMIN_NAME=Администратор

MAX_POLYGON_AREA_HA=250000
MAX_GEOMETRY_POINTS=5000
MAX_RASTER_BYTES=52428800
WORKER_CONCURRENCY=2
```

Обязательно замените:

- `CHANGE_ME_DB_PASSWORD` на свой пароль базы (в двух местах, одинаково);
- `admin@example.com` на свой email;
- `CHANGE_ME_ADMIN_PASSWORD_1` на свой пароль администратора.

Пароль администратора должен содержать минимум 10 символов, хотя бы одну букву и одну цифру.

Эти настройки рассчитаны на запуск на своём компьютере. Не используйте их без изменений на общедоступном сервере.

## Настройка базы PostgreSQL

Для обычного запуска отдельный сервер PostgreSQL не нужен. Docker создаст локальную базу из этих строк:

```dotenv
POSTGRES_DB=steppe_sentinel
POSTGRES_USER=sentinel
POSTGRES_PASSWORD=ВАШ_ПАРОЛЬ_БАЗЫ
DATABASE_URL=postgresql://sentinel:ВАШ_ПАРОЛЬ_БАЗЫ@postgres:5432/steppe_sentinel
```

Значения должны совпадать:

- после `postgresql://` указывается `POSTGRES_USER`;
- после двоеточия указывается `POSTGRES_PASSWORD`;
- после `:5432/` указывается `POSTGRES_DB`;
- `postgres` в адресе — это имя Docker-сервиса, его менять не нужно.

В пароле базы лучше использовать латинские буквы, цифры, дефис и подчёркивание. Символы `@`, `:`, `/`, `#` внутри `DATABASE_URL` необходимо кодировать.

Таблицы создаются автоматически при запуске backend. Миграции лежат в `database/migrations`.

### Если PostgreSQL установлен отдельно

Внешняя база должна поддерживать PostGIS и `pgcrypto`. Для PostgreSQL на том же Windows-компьютере, когда backend работает внутри Docker, адрес обычно выглядит так:

```dotenv
DATABASE_URL=postgresql://ПОЛЬЗОВАТЕЛЬ:ПАРОЛЬ@host.docker.internal:5432/steppe_sentinel
```

Заранее создайте базу и пользователя на внешнем сервере. Локальный контейнер `postgres` всё равно запустится из-за текущей схемы Docker Compose, но backend будет использовать адрес из `DATABASE_URL`.

## Подключение Copernicus

Зарегистрируйтесь в Copernicus Data Space Ecosystem. В личном кабинете создайте OAuth/API client типа Client Credentials. Сервис выдаст два значения: Client ID и Client Secret.

Запишите их только в `.env`:

```dotenv
DEMO_MODE=false
NEXT_PUBLIC_DEMO_MODE=false
COPERNICUS_CLIENT_ID=ВСТАВЬТЕ_СВОЙ_CLIENT_ID
COPERNICUS_CLIENT_SECRET=ВСТАВЬТЕ_СВОЙ_CLIENT_SECRET
COPERNICUS_TIMEOUT_MS=30000
```

После изменения этих значений пересоберите контейнеры:

```bash
docker compose up -d --build
```

Если `DEMO_MODE=true`, система работает на демонстрационных данных и не обращается к Copernicus. Если `DEMO_MODE=false`, пустые или неправильные Client ID/Secret приведут к ошибке поиска снимков.

Никогда не записывайте Client Secret в README, исходный код или `.env.example`. Если секрет где-то публиковался, отзовите его в Copernicus и создайте новый.

## Администратор и клиент

Первый администратор создаётся из этих строк:

```dotenv
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=ВАШ_НАДЁЖНЫЙ_ПАРОЛЬ
ADMIN_NAME=Администратор
```

При каждом запуске backend эта учётная запись получает роль `ADMIN` и пароль из `.env`.

Роли работают так:

- `CLIENT` использует карту, Sentinel-2, NDVI/NDMI, ML-заключения и отчёты;
- `ADMIN` имеет те же возможности и дополнительно видит раздел «Пользователи»;
- самостоятельная регистрация всегда создаёт `CLIENT`;
- администратор может назначать роли и блокировать пользователей;
- последнего активного администратора нельзя заблокировать или сделать клиентом.

## Запуск проекта

```bash
docker compose up -d --build
```

Первый запуск может занять несколько минут: Docker скачает образы, соберёт frontend/backend/worker, создаст базу и применит миграции.

Проверьте состояние:

```bash
docker compose ps
```

В колонке `STATUS` сервисы `postgres`, `redis`, `backend` и `frontend` должны стать `healthy`. Worker должен иметь состояние `Up`.

После запуска:

- сайт: http://localhost:3000
- API: http://localhost:4000/api
- документация API: http://localhost:4000/api/docs

Войдите с `ADMIN_EMAIL` и `ADMIN_PASSWORD` из вашего `.env`.

## Остановка и повторный запуск

Остановить контейнеры, сохранив данные:

```bash
docker compose down
```

Запустить снова:

```bash
docker compose up -d
```

Команда `docker compose down -v` удаляет тома вместе с базой PostgreSQL. Не используйте ключ `-v`, если данные нужно сохранить.

## Полезные команды

Логи backend:

```bash
docker compose logs -f backend
```

Логи worker:

```bash
docker compose logs -f worker
```

Пересобрать проект после изменения кода или `.env`:

```bash
docker compose up -d --build
```

Проверки исходного кода (нужны только разработчикам, требуется установленный Node.js):

```bash
npm install
npm run typecheck
npm test
npm run build
```

## Что происходит после нажатия «Найти Sentinel-2»

1. Backend проверяет пользователя, полигон и выбранный год.
2. Задача записывается в Redis.
3. Worker ищет сцены за май–сентябрь.
4. Сначала проверяется покрытие полигона, затем облачность внутри AOI по SCL.
5. Подходящие даты сохраняются в PostgreSQL.
6. Интерфейс показывает прогресс фоновой задачи.

После этого кнопка «Построить NDVI-композит» загружает отражение B02–B12, исключает воду, облака, тени, снег и невалидные пиксели, строит месячный медианный композит и считает NDVI/NDMI.

## Частые проблемы

### Сайт не открывается

```bash
docker compose ps
docker compose logs --tail 100 backend
docker compose logs --tail 100 frontend
```

### Backend не подключается к PostgreSQL

Проверьте, что `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` совпадают с данными внутри `DATABASE_URL`. Для Docker используйте хост `postgres`, а не `localhost`.

### Copernicus возвращает 401 или 403

Обычно неверны Client ID или Client Secret. Создайте новый OAuth client и пересоберите проект.

### Copernicus возвращает ошибку размера пикселя

Слишком большой полигон запрашивается с недостаточным размером выходного изображения. Worker должен автоматически подбирать допустимые размеры, но очень большой полигон лучше разделить на несколько территорий.

### После изменения `.env` ничего не изменилось

```bash
docker compose up -d --build
```

### Нужно полностью начать заново

Сначала сделайте резервную копию. Удаление Docker volume уничтожит пользователей, полигоны, статистику и растры без возможности восстановления.

## С чего начать

Для первого знакомства используйте `DEMO_MODE=true`. Когда карта, регистрация и обработка заработают, добавьте свои Client ID/Secret Copernicus, переключите `DEMO_MODE=false` и пересоберите проект. Так проще понять, связана ли ошибка с проектом или с внешним сервисом Copernicus.
