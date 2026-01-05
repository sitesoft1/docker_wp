# WordPress Docker Stack

Цей репозиторій містить готову Docker-конфігурацію для швидкого розгортання WordPress разом з базою даних MariaDB та phpMyAdmin. Проєкт підходить для локальної розробки або тестового розгортання сайту.

## Попередні вимоги
- [Docker](https://docs.docker.com/get-docker/) та [Docker Compose](https://docs.docker.com/compose/install/) встановлені на хості

## Швидкий старт
1. Скопіюйте приклад змінних оточення та відредагуйте під себе:
   ```bash
   cp .env.example .env
   ```
2. За потреби відредагуйте порти, логіни та паролі у файлі `.env`.
3. Запустіть стек:
   ```bash
   docker compose up -d
   ```
4. Відкрийте WordPress у браузері: [http://localhost:8080](http://localhost:8080) (або інший порт, якщо змінювали).
5. phpMyAdmin буде доступний за адресою: [http://localhost:8081](http://localhost:8081).

## Налаштування
- **WORDPRESS_DEBUG** у `.env` вмикає режим налагодження WordPress.
- Дані WordPress і MariaDB зберігаються у Docker volumes `wp_data` та `db_data`, щоб зберігати сайти між перезапусками контейнерів.
- За потреби можна створити окремі пари томів і файлів `.env` для різних сайтів, копіюючи `docker-compose.yml` у підкаталоги.

## Базові команди
- Переглянути статус сервісів:
  ```bash
  docker compose ps
  ```
- Зупинити контейнери:
  ```bash
  docker compose down
  ```
- Перезапустити після зміни конфігурації:
  ```bash
  docker compose up -d --force-recreate
  ```

## Структура
- `docker-compose.yml` – описує сервіси WordPress, MariaDB та phpMyAdmin.
- `.env.example` – зразок конфігурації портів і облікових даних. Скопіюйте його в `.env` перед запуском.

## Безпека
Не використовуйте паролі за замовчуванням у бойових середовищах. Генеруйте унікальні значення для користувача бази, пароля та `MARIADB_ROOT_PASSWORD`.
