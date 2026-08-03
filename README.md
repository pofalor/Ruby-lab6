# Ruby Lab 6 — Модель пользователя

Учебное веб-приложение на Ruby on Rails (лабораторная работа №6 по мотивам главы 6 «Rails Tutorial» М. Хартла). В приложении реализованы статические страницы, страница регистрации и модель `User` с валидациями и безопасным хранением пароля.

## Стек

- **Ruby** 3.4.6
- **Rails** ~> 8.0.3
- **База данных:** SQLite 3
- **Фронтенд:** Bootstrap 5.3 (sassc-rails), Hotwire (Turbo + Stimulus), Propshaft, Import Maps
- **Сервер:** Puma (+ Thruster)
- **Пароли:** bcrypt (`has_secure_password`)

## Возможности

- Статические страницы: главная (`/`), справка (`/help`), «О сайте» (`/about`), контакты (`/contact`)
- Страница регистрации: `/signup`
- Модель `User` ([app/models/user.rb](app/models/user.rb)):
  - валидация имени: обязательное, не длиннее 50 символов;
  - валидация email: обязательный, не длиннее 255 символов, проверка формата по регулярному выражению, уникальность без учёта регистра (плюс уникальный индекс в БД);
  - приведение email к нижнему регистру перед сохранением (`before_save`);
  - безопасный пароль через `has_secure_password`: минимум 6 символов, в БД хранится только `password_digest`.

В корне проекта также лежит [example_user.rb](example_user.rb) — простой класс `User` на чистом Ruby из ранних упражнений (не используется приложением).

## Установка и запуск

```bash
# установить зависимости
bundle install

# подготовить базу данных
bin/rails db:migrate

# запустить сервер
bin/rails server
```

Приложение будет доступно по адресу <http://localhost:3000>.

Либо одной командой (установка зависимостей + подготовка БД):

```bash
bin/setup
```

## Тесты

```bash
bin/rails test
```

Тесты находятся в каталоге [test/](test/): модель `User` (`test/models/user_test.rb`), контроллеры статических страниц и пользователей, интеграционные тесты.

## Проверка кода

```bash
bin/rubocop    # стиль кода (rubocop-rails-omakase)
bin/brakeman   # статический анализ безопасности
```

## Запуск в Docker

В проекте есть production-`Dockerfile`:

```bash
docker build -t ruby_lab6 .
docker run -d -p 80:80 -e RAILS_MASTER_KEY=<значение из config/master.key> --name ruby_lab6 ruby_lab6
```

## Структура проекта

```
app/
  controllers/   # StaticPagesController, UsersController
  models/        # User
  views/         # static_pages, users, layouts (шапка и подвал сайта)
  assets/        # стили (SCSS + Bootstrap)
config/
  routes.rb      # маршруты приложения
db/
  migrate/       # миграции: создание users, индекс email, password_digest
  schema.rb      # текущая схема БД
test/            # тесты (Minitest)
```
