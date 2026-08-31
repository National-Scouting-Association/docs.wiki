# Дата модель
<img src="https://raw.githubusercontent.com/National-Scouting-Association/docs/refs/heads/main/images/Events.drawio.svg">

# Ролевая модель

## Событие, матч 
Модель `Event`
| Метод | Админ | Владелец | Руководитель<br>отдела | Руководитель<br>группы | Тренер | Помощник<br>тренера | Подчинённый |
|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LIST   | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| CREATE | ✔️ | ✔️ | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| UPDATE | ✔️ | ✔️ | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| DELETE | ✔️ | ✔️ | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| Выборка | Всe | Всe | Всe | Всe | Всe | Всe | Всe |

## Шаблоны и риски 
Модели: 
- `ChecklistTemplate`
- `ChecklistItemTemplate`
- `IncidentTemplate`
- `Risk`

| Метод | Админ | Владелец | Руководитель<br>отдела | Руководитель<br>группы | Тренер | Помощник<br>тренера | Подчинённый |
|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LIST   | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| CREATE | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| UPDATE | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| DELETE | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| Выборка | Всe | Всe | Всe | Всe | Всe | Всe | Всe |

## Задачи 
Модель `ChecklistItem` 
| Метод | Админ | Владелец | Руководитель<br>отдела | Руководитель<br>группы | Тренер | Помощник<br>тренера | Подчинённый |
|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LIST   | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| CREATE | ✔️ | ✔️ | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| UPDATE | ✔️ | ✔️ | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| DELETE | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| Выборка | Всe | Всe | Отдел | Свои,<br>подчинённых | Свои | Свои | Свои |

## Инциденты 
Модель `Incident` 
| Метод | Админ | Владелец | Руководитель<br>отдела | Руководитель<br>группы | Тренер | Помощник<br>тренера | Подчинённый |
|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LIST   | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| CREATE | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| UPDATE | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| DELETE | ✔️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| Выборка | Всe | Всe | Отдел | Свои,<br>подчинённых | Свои | Свои | Свои |

## Действия пользователей (изменения статусов, комментирование, приложение медиа) 
Модель `UserAction` 
| Метод | Админ | Владелец | Руководитель<br>отдела | Руководитель<br>группы | Тренер | Помощник<br>тренера | Подчинённый |
|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LIST   | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| CREATE | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| UPDATE | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| DELETE | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
| Выборка | Всe | Всe | Всe* | Всe* | Всe* | Всe* | Всe* |

`*` В пределах доступных задач

# Работа с API

## Enumeration

В API используются следующие енамы:
```python
from enum import IntEnum

class ItemStatus(IntEnum): # Текущий статус задачи или инцидента 
    Failed = -1
    Default = 0
    Resolved = 1
    Approved = 2


class EventStage(IntEnum): # Указание на этап события, либо текущая стадия события
    BeforeEvent = 0 
    DuringEvent = 1
    AfterEvent = 2


class IncidentSeverity(IntEnum): # Серьёзность инцидента
    Minor = 1
    Critical = 2
    Major = 3
```


## События (Event)

### MatchDetail

Основной способ перехода на экран события - из экрана игрового листа, через календарь. Для этого в существующий API по ссылкам `/api/mobile/matches/` и `/api/mobile/matches/<int:pk>/` добавлен read-only параметр `events`. Важно отметить, что модель организаций предусматривает возможность участия пользователя в более чем одной организации, поэтому `events` возвращает список событий по данному матчу. Интерфейс этого не предусматривает, и вероятность, что это понадобится, близка к нулю. Но в API такая возможность есть.

**Запрос**
```javascript
GET /api/mobile/matches/<match_id>/
```

**Ответ**
```javascript
HTTP 200 OK
{
  ...
  "events": [event_id],
  ...
}
```

### EventDetail

По id события можно получить детали:

**Запрос**
```javascript
GET /api/events/<event_id>/
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "organization": int, // fk на организацию
      "match": int|null, // fk на игру
      "name": str, // Название события
      "name_en": str, // Название на английском
      "location": str, // Место проведения
      "location_en": str,
      "utc_datetime": str, // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str, // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
      "read_only": bool, 
      "allow_delete": bool,
      "stage": int, // Текущий этап, см. enum EventStage
      "host_team_name": str, // Название команды хозяев (отображаются первыми/слева)
      "host_team_name_en": str,
      "host_team_logo": url,
      "guest_team_name": str, // Название команды хозяев (отображаются вторыми/справа)
      "guest_team_name_en": str,
      "guest_team_logo": str
}
```

### EventList

Предусмотрен ListView событий - на случай, если мы решим делать отдельный календарь. 

**Запрос**
- Доступен параметр запроса `?stage=past|current|future`, фильтрующий события по текущему этапу
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

```javascript
GET /api/events/<event_id>/
```

**Ответ**
```javascript
HTTP 200 OK
{
  "count": int,
  "next": url,
  "previous": url,
  "results": [
    {
      "id": int,
      "organization": int, // fk на организацию
      "match": int|null, // fk на игру
      "name": str, // Название события
      "name_en": str, // Название на английском
      "location": str, // Место проведения
      "location_en": str,
      "utc_datetime": str, // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str, // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
      "read_only": bool, // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool, // Разрешение на удаление события
      "stage": int, // Текущий этап, см. enum EventStage
      "host_team_name": str, // Название команды хозяев (отображаются первыми/слева)
      "host_team_name_en": str,
      "host_team_logo": url,
      "guest_team_name": str, // Название команды хозяев (отображаются вторыми/справа)
      "guest_team_name_en": str,
      "guest_team_logo": str
    },
    ...
  ]
}
```

### EventUpdate

Можно обновлять существующие события, если `read_only == false`. Все параметры опциональны.

***Запрос***
```javascript
PATCH /api/events/<event_id>/
    {
      "match": int|null, // fk на игру
      "name": str, // Название события
      "name_en": str, // Название на английском
      "location": str, // Место проведения
      "location_en": str,
      "utc_datetime": str, // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str, // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
    }
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "organization": int, // fk на организацию
      "match": int|null, // fk на игру
      "name": str, // Название события
      "name_en": str, // Название на английском
      "location": str, // Место проведения
      "location_en": str,
      "utc_datetime": str, // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str, // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
      "read_only": bool, 
      "allow_delete": bool,
      "stage": int, // Текущий этап, см. enum EventStage
      "host_team_name": str, // Название команды хозяев (отображаются первыми/слева)
      "host_team_name_en": str,
      "host_team_logo": url,
      "guest_team_name": str, // Название команды хозяев (отображаются вторыми/справа)
      "guest_team_name_en": str,
      "guest_team_logo": str
}
```

### EventDestroy

Можно удалять существующие события, если `allow_delete == true`. 

***Запрос***
```
DELETE /api/events/<event_id>/
```

***Ответ***
```
HTTP 204 NO CONTENT
```
