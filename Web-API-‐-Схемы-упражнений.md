# Общая информация

- Хост https://hockeyscout.pro
- Поддерживается 2 типа аутентификации, Token Auth и Session Auth. Первый планируется использовать для проверки работы, второй - для использования на проде.

### Token Auth

Детали [здесь](https://www.django-rest-framework.org/api-guide/authentication/#tokenauthentication).

При авторизации с помощью токена  при запросе нужно предоставить заголовок `Authentication` со значением `Token {token}`. Токен однозначно связан с юзером, CSRF не требуется.

### Session Auth

Детали [здесь](https://www.django-rest-framework.org/api-guide/authentication/#sessionauthentication).

При передаче запроса нужно предоставить куки. POST-запросы требуют так же CSRF токена в заголовке `X-csrftoken`. Подробнее с примерами кода [здесь](https://docs.djangoproject.com/en/5.2/howto/csrf/#acquiring-the-token-if-csrf-use-sessions-and-csrf-cookie-httponly-are-false). 

Конфиг CSRF на всякий случай:
```python
CSRF_COOKIE_SECURE = False
CSRF_TRUSTED_ORIGINS = [
    'http://localhost', 
    'https://scouting.avermakov.ru',
    'https://hockeyscout.pro',
    'https://hockeyscout.ru',
    'http://91.184.245.205:8080'
    ]
CSRF_HEADER_NAME = "HTTP_X_CSRFTOKEN"
```

### CORS

Включил CORS через django-cors-headers, надеюсь, правильно.
Конфиг на всякий случай:
```python
CORS_ALLOWED_ORIGINS = [
    'http://localhost', 
    'https://scouting.avermakov.ru',
    'https://hockeyscout.pro',
    'https://hockeyscout.ru',
    'http://91.184.245.205:8080'
]
CORS_ALLOWED_ORIGIN_REGEXES = ["/api/"]
CORS_ALLOW_CREDENTIALS = True
```


# Создание схемы упражнений


- Веб-страница редактора при открытии из клиента будет иметь параметр запроса `?activity_profile=`, который нужно передать в запросе на сохранение схемы
- Параметр `team_id` можно взять из ссылки, по которой открыта страница. Позже по нему можно будет получить информацию о команде, в т.ч. лого. Пока он нужен только для ссылки и контроля доступа (нельзя делать контент для команды, в которой пользователь не назначен хотя бы тренером)

**Запрос**

```javascript
POST /api/team/<team_id>/schedule/activity_scheme/
{
    "name": String, // Название схемы
    "description": String, // Описание схемы
    "data": JSON, // Изображение, JSON
    "activity_profile": Number|null // Активность, к которой нужно прикрепить схему
}
```

**Ответ**
```javascript
HTTP 200 OK
{
  "id": Number,
  "saved": String, //ISO datetime, e.g. 2025-09-03T17:27:43.668253+03:00,
  "name": String,
  "description": String,
  "data": JSON,
  "thumbnail": URL, 
  "author": Number, // id автора
  "organization": Number, // id организации автора
  "read_only": Bool, // изменения запрещены этому пользователю, да/нет
}
```

# Просмотр списка схем

- Используется пагинация [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)


**Запрос**

```javascript
GET /api/team/<team_id>/schedule/activity_scheme/
```


**Ответ**
```javascript
HTTP 200 OK
{
    "count": 1023,
    "next": "https://api.example.org/accounts/?limit=100&offset=500",
    "previous": "https://api.example.org/accounts/?limit=100&offset=300",
    "results": [
        {
            "id": Number,
            "saved": String, //ISO datetime, e.g. 2025-09-03T17:27:43.668253+03:00,
            "name": String,
            "description": String,
            "data": JSON,
            "thumbnail": URL, 
            "author": Number, // id автора
            "organization": Number, // id организации автора
            "read_only": Bool, // изменения запрещены этому пользователю, да/нет
        },
        ...
    ]
}
```

# Получение одной схемы

**Запрос**

```javascript
GET /api/team/<team_id>/schedule/activity_scheme/<id>/
```

**Ответ**
```javascript
HTTP 200 OK
{
  "id": Number,
  "saved": String, //ISO datetime, e.g. 2025-09-03T17:27:43.668253+03:00,
  "name": String,
  "description": String,
  "data": JSON,
  "thumbnail": URL, 
  "author": Number, // id автора
  "organization": Number, // id организации автора
  "read_only": Bool, // изменения запрещены этому пользователю, да/нет
}
```

# Изменение схемы

- Все параметры опциональны

**Запрос**

```javascript
PATCH /api/team/<team_id>/schedule/activity_scheme/<id>/
{
    "name": String, // Название схемы
    "description": String, // Описание схемы
    "data": JSON, // Изображение, JSON
    "activity_profile": Number|null // Активность, к которой нужно прикрепить схему
}
```

**Ответ**
```javascript
HTTP 200 OK
{
  "id": Number,
  "saved": String, //ISO datetime, e.g. 2025-09-03T17:27:43.668253+03:00,
  "name": String,
  "description": String,
  "data": JSON,
  "thumbnail": URL, 
  "author": Number, // id автора
  "organization": Number, // id организации автора
  "read_only": Bool, // изменения запрещены этому пользователю, да/нет
}
```

# Удаление схемы 

**Запрос**

```javascript
DELETE /api/team/<team_id>/schedule/activity_scheme/<id>/
```

**Ответ**
```javascript
HTTP 204 No Content
```