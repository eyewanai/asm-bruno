# asm-bruno

Bruno collection for the ASM backend API.

Коллекция синхронизирована с маршрутами из `internal/api/router.go` backend-проекта и разложена по папкам, чтобы ею было проще пользоваться в Bruno.

## Структура

```text
asm-backend/
├── 01 health.yml
├── Auth/
│   ├── 02 register.yml
│   ├── 03 login.yml
│   └── 04 me.yml
├── Users/
│   ├── 11 create user.yml
│   ├── 12 list users.yml
│   ├── 13 get user.yml
│   ├── 14 update user.yml
│   └── 15 delete user.yml
├── Brands/
│   ├── 21 create brand.yml
│   ├── 22 list brands.yml
│   ├── 23 get brand.yml
│   ├── 24 update brand.yml
│   ├── 25 delete brand.yml
│   └── 26 refresh brand subdomains.yml
├── Assets/
│   ├── 31 create asset.yml
│   ├── 32 list assets.yml
│   ├── 33 get asset.yml
│   ├── 34 delete asset.yml
│   ├── 35 trigger asset scan.yml
│   └── 36 get asset dns links.yml
├── Scans/
│   ├── 41 list recent scans.yml
│   ├── 42 get scan result.yml
│   └── 43 get scan results batch.yml
└── opencollection.yml
```

## Быстрый старт

1. Открой папку `/Users/ivasilyev/Code/Varity/Bruno/asm-backend` в Bruno.
2. Проверь переменную `baseUrl`. По умолчанию используется `http://localhost:8081`.
3. Выполни `Auth/02 register.yml` или `Auth/03 login.yml`.
4. Скопируй JWT из ответа в переменную `token` у защищённых запросов.
5. При необходимости подставь `userId`, `brandId`, `assetId`, `scannerId`, `limit`.

## Общие соглашения

- Базовый URL: `{{baseUrl}}`
- Авторизация для защищённых ручек: `Bearer {{token}}`
- Формат API: JSON
- Версия API: `/api/v1`
- В коллекции нет захардкоженных реальных JWT

## Ручки

### Health

#### 01 health.yml

- Bruno file: `01 health.yml`
- Method: `GET`
- Path: `/health`
- Auth: не требуется
- Назначение: проверка доступности backend-сервиса
- Успешный ответ: `200 OK` с телом `OK`

### Auth

#### 02 register.yml

- Bruno file: `Auth/02 register.yml`
- Method: `POST`
- Path: `/api/v1/auth/register`
- Auth: не требуется
- Body:

```json
{
  "email": "owner@example.com",
  "password": "ChangeMe123!",
  "name": "Owner User"
}
```

- Назначение: регистрация первого пользователя клиента и автоматическое создание клиента
- Успешный ответ: `201 Created`
- В ответе приходят `user_id`, `client_id`, `name`, `email`, `role`, `token`

#### 03 login.yml

- Bruno file: `Auth/03 login.yml`
- Method: `POST`
- Path: `/api/v1/auth/login`
- Auth: не требуется
- Body:

```json
{
  "email": "owner@example.com",
  "password": "ChangeMe123!"
}
```

- Назначение: получение JWT по email/password
- Успешный ответ: `200 OK`
- В ответе приходят `user_id`, `client_id`, `name`, `email`, `role`, `token`

#### 04 me.yml

- Bruno file: `Auth/04 me.yml`
- Method: `GET`
- Path: `/api/v1/auth/me`
- Auth: требуется `Bearer {{token}}`
- Назначение: получить данные текущего пользователя из JWT
- Успешный ответ: `200 OK`
- В ответе приходят `user_id`, `client_id`, `name`, `email`, `role`

### Users

Для всех ручек `Users/*` нужна роль `owner` или `admin`.

#### 11 create user.yml

- Bruno file: `Users/11 create user.yml`
- Method: `POST`
- Path: `/api/v1/users`
- Auth: требуется `Bearer {{token}}`
- Body:

```json
{
  "email": "analyst@example.com",
  "password": "ChangeMe123!",
  "name": "Analyst User",
  "role": "analyst"
}
```

- Назначение: создать пользователя в рамках текущего клиента
- Успешный ответ: `201 Created`
- В ответе приходят `id`, `client_id`, `email`, `name`, `role`, `is_active`, `created_at`

#### 12 list users.yml

- Bruno file: `Users/12 list users.yml`
- Method: `GET`
- Path: `/api/v1/users`
- Auth: требуется `Bearer {{token}}`
- Назначение: получить список пользователей текущего клиента
- Успешный ответ: `200 OK`

#### 13 get user.yml

- Bruno file: `Users/13 get user.yml`
- Method: `GET`
- Path: `/api/v1/users/{{userId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `userId`
- Назначение: получить конкретного пользователя по ID
- Успешный ответ: `200 OK`

#### 14 update user.yml

- Bruno file: `Users/14 update user.yml`
- Method: `PUT`
- Path: `/api/v1/users/{{userId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `userId`
- Body:

```json
{
  "name": "Updated Name",
  "role": "admin",
  "is_active": true,
  "password": "NewPassword123!"
}
```

- Назначение: обновить имя, роль, активность и/или пароль пользователя
- Успешный ответ: `204 No Content`

#### 15 delete user.yml

- Bruno file: `Users/15 delete user.yml`
- Method: `DELETE`
- Path: `/api/v1/users/{{userId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `userId`
- Назначение: удалить пользователя
- Успешный ответ: `204 No Content`

### Brands

#### 21 create brand.yml

- Bruno file: `Brands/21 create brand.yml`
- Method: `POST`
- Path: `/api/v1/brands`
- Auth: требуется `Bearer {{token}}`
- Body:

```json
{
  "name": "Acme",
  "description": "Primary brand"
}
```

- Назначение: создать бренд для текущего клиента
- Успешный ответ: `201 Created`
- В ответе приходят `id`, `client_id`, `name`, `description`, `created_at`, `updated_at`

#### 22 list brands.yml

- Bruno file: `Brands/22 list brands.yml`
- Method: `GET`
- Path: `/api/v1/brands`
- Auth: требуется `Bearer {{token}}`
- Назначение: получить список брендов текущего клиента
- Успешный ответ: `200 OK`

#### 23 get brand.yml

- Bruno file: `Brands/23 get brand.yml`
- Method: `GET`
- Path: `/api/v1/brands/{{brandId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Назначение: получить бренд по ID
- Успешный ответ: `200 OK`

#### 24 update brand.yml

- Bruno file: `Brands/24 update brand.yml`
- Method: `PUT`
- Path: `/api/v1/brands/{{brandId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Body:

```json
{
  "name": "Acme Corporation",
  "description": "Updated description"
}
```

- Назначение: обновить имя и описание бренда
- Успешный ответ: `200 OK`

#### 25 delete brand.yml

- Bruno file: `Brands/25 delete brand.yml`
- Method: `DELETE`
- Path: `/api/v1/brands/{{brandId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Назначение: удалить бренд
- Успешный ответ: `204 No Content`

#### 26 refresh brand subdomains.yml

- Bruno file: `Brands/26 refresh brand subdomains.yml`
- Method: `POST`
- Path: `/api/v1/brands/{{brandId}}/subdomains`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Назначение: инициировать поиск субдоменов бренда и создание новых asset-записей
- Успешный ответ: `200 OK`
- В ответе приходят `domains_processed`, `created`, `skipped`, `failed_domains`

### Assets

#### 31 create asset.yml

- Bruno file: `Assets/31 create asset.yml`
- Method: `POST`
- Path: `/api/v1/assets`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Body:

```json
{
  "value": "app.acme.com",
  "brand_id": {{brandId}}
}
```

- Назначение: создать asset для бренда
- Успешный ответ: `201 Created`

#### 32 list assets.yml

- Bruno file: `Assets/32 list assets.yml`
- Method: `GET`
- Path: `/api/v1/assets?brand_id={{brandId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Назначение: получить список asset-ов по бренду
- Успешный ответ: `200 OK`

#### 33 get asset.yml

- Bruno file: `Assets/33 get asset.yml`
- Method: `GET`
- Path: `/api/v1/assets/{{assetId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `assetId`
- Назначение: получить asset по ID
- Успешный ответ: `200 OK`

#### 34 delete asset.yml

- Bruno file: `Assets/34 delete asset.yml`
- Method: `DELETE`
- Path: `/api/v1/assets/{{assetId}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `assetId`
- Назначение: удалить asset
- Успешный ответ: `204 No Content`

#### 35 trigger asset scan.yml

- Bruno file: `Assets/35 trigger asset scan.yml`
- Method: `POST`
- Path: `/api/v1/assets/{{assetId}}/scan`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `assetId`
- Назначение: поставить scan конкретного asset в очередь
- Успешный ответ: `202 Accepted`

#### 36 get asset dns links.yml

- Bruno file: `Assets/36 get asset dns links.yml`
- Method: `POST`
- Path: `/api/v1/assets/dns-links`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `brandId`
- Body:

```json
{
  "brand_id": {{brandId}},
  "ips": [
    "1.1.1.1",
    "8.8.8.8"
  ]
}
```

- Назначение: получить asset-ы бренда, связанные с переданными IP через DNS-данные
- Успешный ответ: `200 OK`
- В ответе возвращается массив `results`, где для каждого IP перечислены найденные asset-ы

### Scans

#### 41 list recent scans.yml

- Bruno file: `Scans/41 list recent scans.yml`
- Method: `GET`
- Path: `/api/v1/scans?brand_id={{brandId}}&limit={{limit}}`
- Auth: требуется `Bearer {{token}}`
- Runtime variables: `brandId`, `limit`
- Назначение: получить последние scan-записи по клиенту или бренду
- Параметры:
  - `brand_id` опционален в backend, но в Bruno-шаблоне задан по умолчанию
  - `limit` ограничивает размер выборки
- Успешный ответ: `200 OK`

#### 42 get scan result.yml

- Bruno file: `Scans/42 get scan result.yml`
- Method: `GET`
- Path: `/api/v1/scans/{{scannerId}}/results`
- Auth: требуется `Bearer {{token}}`
- Runtime variable: `scannerId`
- Назначение: получить результат одного scan по `scanner_id`
- Успешный ответ: `200 OK`
- В ответе содержатся поля scan и блоки `masscan`, `nmap`, `zgrab`

#### 43 get scan results batch.yml

- Bruno file: `Scans/43 get scan results batch.yml`
- Method: `POST`
- Path: `/api/v1/scans/results`
- Auth: требуется `Bearer {{token}}`
- Body:

```json
{
  "scanner_ids": [
    "00000000-0000-0000-0000-000000000000"
  ]
}
```

- Назначение: получить результаты сразу по нескольким `scanner_id`
- Успешный ответ: `200 OK`
- В ответе приходит `results`, где по каждому ID есть либо `result`, либо `error`

## Что можно улучшить дальше

- добавить Bruno environments (`local`, `dev`, `prod`)
- автоматизировать перенос `token` из `login`/`register` в переменные коллекции
- добавить smoke-check сценарий с рекомендуемым порядком запуска запросов
