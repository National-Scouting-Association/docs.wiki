# Чат

## Создание чата
Для создания нового чата нужно направить запрос, содержащий `id` пользователей, которых нужно добавить в беседу. `id` текущего пользователя добавляется в беседу автоматически.

**Запрос**
```javascript
POST /api/communications/chat/
{
  "users": [] // id пользователей, которых нужно добавить в беседу
}
```

**Ответ**
```javascript
{
    "users": [
        1
    ]
}
```

[Пример](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-4784e832-5e60-464d-9151-235a8260c805?action=share&source=copy-link&creator=36242720)


## Просмотр списка чатов

**Запрос**
```javascript
GET /api/communications/chat/
```

**Ответ**
```javascript
[
    {
        "id": int,
        "users": [
            int,
            int
        ],
        "cursor": str, // указатель на последнее прочитанное сообщение
        "new_messages": bool, // есть новые сообщения, да/нет
        "last_read": str // Дата-время последнего прочтения, ISO, GMT+3
        "last_activity": str // Дата-время последней активности (последнего сообщения), ISO, GMT+3
        "last_text": str // Текст последнего сообщения в формате "Автор: Текст...", truncated до 50 символов с ... в конце
    },
    ...
]
```

[Пример](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-1e4697f3-361f-49aa-a3da-9673d0698573?action=share&source=copy-link&creator=36242720)

## Просмотр чата

**Запрос**
```javascript
GET /api/communications/chat/<id>/?cursor=<cursor>
```

**Ответ**
```javascript
{
  "next": url|null,
  "previous": url|null,
  "results": [
    {
      "id": int,
      "created": str, // Дата-время создания, ISO, GMT+3  
      "text": str, // Текст сообщения
      "received": bool, // Было ли сообщение прочитано (кем-либо кроме автора)
      "user": 1, // id автора сообщения
    },
    ...
  ]
}
```

[Пример](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-4e85bcdc-ab9a-4287-aca7-cdf9d50517f2?action=share&source=copy-link&creator=36242720)


### Пагинация
Просмотр чата использует [Cursor Pagination](https://www.django-rest-framework.org/api-guide/pagination/#cursorpagination). Порядок вывода сообщений - обратный по датевремени создания. Первый запрос `GET /api/communications/chat/<id>/` выдаст страницу с последними сообщениями, для пролистывания по чату нужно использовать указатель `cursor`. Готовая ссылка с указателем для более старых сообщений лежит в параметре `next` пагинации, для более новых - в параметре `previous`, т.е. задом наперёд. Относимся к этому как к листанию книги, в начало которой постоянно добавляют страницы.

## Прочтение чата пользователем

Чтение сообщений клиентом через `GET /api/communications/chat/<chat_id>/` и прочтение сообщений пользователем - раздельные операции. Клиент может запросить сообщения, но не отобразить их на экране, либо пользователь может их не увидеть. Клиент сообщает серверу о том, что сообщения прочитаны, отправляя запрос c `id` последнего сообщения, которое было показано пользователю:

**Запрос**
```javascript
POST /api/communications/chat/<chat_id>/read/<message_id>/
```

**Ответ**
```javascript
HTTP 204 No Content
```

При этом бэкенд сохраняет указатель на последнее прочитанное сообщение. Его можно увидеть в параметре `cursor` в списке чатов. С помощью него при повторном открытии чата можно сразу же запросить свежие сообщения. Если пользователь прочитал сообщение `A`, а после прочтения появились сообщения `B` и `C`, использование этого курсора в запросе вернёт сообщения `B` и `C`, по ссылке `next` будет лежать сообщение `A` и более ранние, ссылка `previous` будет `null`. 

## Отправка сообщения

**Запрос**
```javascript
POST /api/communications/chat/<chat_id>/
{
    "text": str // Текст сообщения
}
```

**Ответ**
```javascript
HTTP 201 Created
{
  "id": int,
  "created": str, // Дата-время создания, ISO, GMT+3
  "text": str, // Текст сообщения
  "received": bool, // Было ли сообщение прочитано (кем-либо кроме автора)
  "user": 1, // id автора сообщения
}
```

[Пример](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-2c1f5563-34b6-40ae-802d-b41c010b2ae0?action=share&source=copy-link&creator=36242720)