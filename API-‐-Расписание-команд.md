В этом модуле обрабатываются:
- блоки расписания команд ("Команда" / Имя команды / "Расписание")
- активности внутри блоков
- профили активностей
- дерево направленностей активностей
- схемы активностей

# Схема данных
![alt](https://github.com/National-Scouting-Association/docs/blob/main/images/team_schedule.svg)

# Блоки занятий

## Создание блока занятий
Блок занятий создаётся одним запросом, при этом одновременно создаются контейнер `Workout` и его содержимое - множество объектов упражнений `Activity`. 

**Запрос**
```javascript
POST /api/team/<team_id>/schedule/workout/
{
  "date": str, // dd.mm.YYYY, дата
  "time": str, // HH:MM:SS, время
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "activities": [ // упражнения
    {
      "order": int, // порядок в контейнере
      "name": str, maxlen=200 // Название, по умолчанию совпадает с названием профиля
      "duration_minutes": int, // продолжительность в минутах
      "activity_profile": int, // id профиля активности ActivityProfile
      "target": int // id направленности ActivityTarget
    },
    ...
  ]
}
```

**Ответ**
```javascript
HTTP 201 Created
{
  "id": int, 
  "saved": str, // ISO datetime
  "date": str, // YYYY-mm-dd, дата
  "time", // HH:MM:SS, время
  "duration_minutes": int, // продолжительность в минутах
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "activities": [ // упражнения
    {
      "id": int, 
      "saved": str, // ISO datetime
      "name": str, maxlen=200 // Название, по умолчанию совпадает с названием профиля
      "order": int, // порядок в контейнере
      "duration_minutes": int, // продолжительность в минутах
      "activity_profile": int, // id профиля активности ActivityProfile
      "target": int // id направленности ActivityTarget
    },
    ...
  ]
}
```

## Получение блоков занятий
Блоки занятий запрашиваются списком на `days` дней начиная с даты `date`. По умолчанию `date` - предыдущий понедельник, `days=7`. Лимит - `days=31`.

**Запрос**
```javascript
GET /api/team/<team_id>/schedule/workout/?date=YYYY-mm-dd&days=7
```

**Ответ**
```javascript
HTTP 200 OK
[
  {
    "id": int, 
    "saved": str, // ISO datetime
    "date": str, // dd.mm.YYYY, дата
    "time": str, // HH:MM:SS, время
    "duration_minutes": int, // продолжительность в минутах
    "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
    "activities": [ // упражнения
      {
        "id": int, 
        "saved": str, // ISO datetime
        "name": str, maxlen=200 // Название, по умолчанию совпадает с названием профиля
        "order": int, // порядок в контейнере
        "duration_minutes": int, // продолжительность в минутах
        "activity_profile": int, // id профиля активности ActivityProfile
        "target": int // id направленности ActivityTarget
      },
      ...
    ]
  },
  ...
]
```

## Изменение блока занятий

**Запрос**
```javascript
PATCH /api/team/<team_id>/schedule/workout/<workout_id>/
{
  "date": str, // dd.mm.YYYY, дата
  "time": str, // HH:MM:SS, время
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
}
```

**Ответ**
```javascript
HTTP 200 OK
{
  "id": int, 
  "saved": str, // ISO datetime
  "date": str, // YYYY-mm-dd, дата
  "time": str, // HH:MM:SS, время
  "duration_minutes": int, // продолжительность в минутах
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "activities": [ // упражнения
    {
      "id": int, 
      "name": str, maxlen=200 // Название, по умолчанию совпадает с названием профиля
      "saved": str, // ISO datetime
      "order": int, // порядок в контейнере
      "duration_minutes": int, // продолжительность в минутах
      "activity_profile": int, // id профиля активности ActivityProfile
      "target": int // id направленности ActivityTarget
    },
    ...
  ]
}
```

_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_

*Состав блока упражнений меняется не отсюда!* Для изменения состава блока упражнений `activities`:
- если нужно убрать упражнение - отправляем `DELETE /api/team/<team_id>/schedule/activity/<activity_id>/`
- если нужно добавить упражнение - отправляем `POST /api/team/<team_id>/schedule/activity/`


## Удаление блока упражнений
*Запрос*
```javascript
DELETE /api/team/<team_id>/schedule/workout/<workout_id>/
```

*Ответ*
```javascript
HTTP 204 No Content
```
_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_


## Изменение упражнений

```javascript
PATCH /api/team/<team_id>/schedule/activity/<activity_id>/
{
  "order": int, // порядок в контейнере
  "duration_minutes": int, // продолжительность в минутах
  "activity_profile": int, // id профиля активности ActivityProfile
  "target": int // id направленности ActivityTarget
}
```

**Ответ**
```javascript
HTTP 200 OK
{
  "id": int, 
  "saved": str, // ISO datetime
  "order": int, // порядок в контейнере
  "duration_minutes": int, // продолжительность в минутах
  "activity_profile": int, // id профиля активности ActivityProfile
  "target": int // id направленности ActivityTarget
}
```

_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_

## Удаление упражнений
*Запрос*
```javascript
DELETE /api/team/<team_id>/schedule/activity/<activity_id>/
```

*Ответ*
```javascript
HTTP 204 No Content
```
_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_

# Профили, направленности и схемы упражнений

## Создание профиля упражнения

**Запрос**
```javascript
POST /api/team/<team_id>/schedule/activity_profile/
{
  "name": str, maxlen=200 // Название
  "description": str, // Описание
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "duration_minutes": int, // продолжительность в минутах
  "primary_target": int, // id основной направленности ActivityTarget
  "secondary_targets": [int], // id дополнительных направленностей ActivityTarget
  "scheme": int|null // id схемы выполнения ActivityScheme
}
```

**Ответ**
```javascript
HTTP 201 Created
{
  "id": int, 
  "saved": str, // ISO datetime
  "name": str, maxlen=200 // Название
  "description": str, // Описание
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "duration_minutes": int, // продолжительность в минутах
  "primary_target": int, // id основной направленности ActivityTarget
  "secondary_targets": [int], // id дополнительных направленностей ActivityTarget
  "scheme": int|null, // id схемы выполнения ActivityScheme
  "author": int|null, // id пользователя-автора
  "organization": int|null // id организации автора
}
```

_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_

## Поиск профиля упражнения

- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

**Запрос**

Параметры запроса: 
- `q` - поисковый запрос по имени
- `activity_type` - тип активности, ОФП/Лёд

```javascript
GET /api/team/<team_id>/schedule/activity_profile/?q=&activity_type=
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
      "id": int, 
      "saved": str, // ISO datetime
      "name": str, maxlen=200 // Название
      "description": str, // Описание
      "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
      "duration_minutes": int, // продолжительность в минутах
      "primary_target": int, // id основной направленности ActivityTarget
      "secondary_targets": [int], // id дополнительных направленностей ActivityTarget
      "scheme": int|null, // id схемы выполнения ActivityScheme
      "author": int|null, // id пользователя-автора
      "organization": int|null // id организации автора
    },
    ...
  ]
```

_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_

## Изменение профиля упражнения

**Запрос**
```javascript
PATCH /api/team/<team_id>/schedule/activity_profile/<activity_profile_id>/
{
  "name": str, maxlen=200 // Название
  "description": str, // Описание
  "duration_minutes": int, // продолжительность в минутах
  "primary_target": int, // id основной направленности ActivityTarget
  "secondary_targets": [int], // id дополнительных направленностей ActivityTarget
  "scheme": int|null // id схемы выполнения ActivityScheme
}
```

**Ответ**
```javascript
HTTP 200 OK
{
  "id": int, 
  "saved": str, // ISO datetime
  "name": str, maxlen=200 // Название
  "description": str, // Описание
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "duration_minutes": int, // продолжительность в минутах
  "primary_target": int, // id основной направленности ActivityTarget
  "secondary_targets": [int], // id дополнительных направленностей ActivityTarget
  "scheme": int|null, // id схемы выполнения упражнения ActivityScheme - пока не реализовано
  "author": int|null, // id пользователя-автора
  "organization": int|null // id организации автора
}
```

_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_

## Получение списка направленностей 

Направленности обеспечивают классификацию упражнений и могут создаваться, изменяться и удаляться только через интерфейс администратора. Рекомендуется кэшировать список направленностей локально, т.к. они не будут часто обновляться.

```javascript
GET /api/team/<team_id>/schedule/activity_target/
```

**Ответ**
```javascript
HTTP 200 OK
[
  {
    "id": int, 
    "saved": str, // ISO datetime
    "name": str, maxlen=200 // Название
    "full_name": str, // Полное название, включая родителей
    "description": str, // Описание
    "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
    "organization": int|null // id организации автора
    "parent": int|null // id направленности-родителя
  },
  ...
]
```

_В url кодируется id команды team_id, но в этом запросе он игнорируется. Это сделано, чтобы все ссылки в пределах экрана имели общий префикс_
