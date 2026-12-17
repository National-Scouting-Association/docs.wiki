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

Фича чеклистов - подключаемая опция, на данный момент будет доступна только пользователям одной организации. Отрисовывать интерфейс чеклистов нужно только есть в перечне подключенных опций есть опция id4 "Модуль "Чеклисты". Как посмотреть список доступных опций описано [здесь](https://github.com/National-Scouting-Association/docs/wiki/API-%E2%80%90-1-%D0%9E%D0%B1%D1%89%D0%B0%D1%8F-%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F#%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B0%D0%B5%D0%BC%D1%8B%D0%B5-%D0%BE%D0%BF%D1%86%D0%B8%D0%B8)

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


class EventSubstage(BaseEnum): # Подэтап события
    PreliminaryPreps = 1 
    Preps = 2
    Show = 3


class EventStatus(IntEnum):
    Default = 1 # Показывать главную
    BriefReport = 2 # Показывать краткий отчёт
    DetailReport = 3 # Показывать детальный отчёт


class IncidentSeverity(IntEnum): # Серьёзность инцидента
    Minor = 1
    Major = 2
    Critical = 3


class UserRole(IntEnum):
    Demo = 0             # Служебная роль - демо-пользователь, используется только в демо-организациях. 
    Admin = 1            # * Администратор с максимальным набором прав
    Owner = 2            # * Владелец организации 

    HeadScout = 10       # ** Начальник отдела. Изначально это начальник скаутской службы, легаси нэйминг тянется оттуда
    LeadScout = 11       # ** Начальник группы внутри отдела
    Scout = 12           # Рядовой сотрудник

    Client = 20          # Клиент - не используется

    Coach = 30           # Тренер
    CoachAssistant = 31  # Помощник тренера

    Methodist = 40       # Методист

    # * Показываем интерфейс "Руководитель"
    # ** Показываем интерфейс "Ответственный за отдел"
    # Остальным пользователям показываем интерфейс "Исполнитель" 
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
      "organization": int,        // fk на организацию
      "match": int|null,          // fk на игру
      "name": str,                // Название события
      "name_en": str,             // Название на английском
      "location": str,            // Место проведения
      "location_en": str,
      "utc_datetime": str,        // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str,          // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
      "read_only": bool,          // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool,       // Разрешение на удаление
      "stage": EventStage,        // Текущий этап
      "status": EventStatus,      // Статус события (главная / краткий отчёт / детальный отчёт)
      "host_team_name": str,      // Название команды хозяев (отображаются первыми/слева)
      "host_team_name_en": str,
      "host_team_logo": url,
      "host_team_location": str,
      "host_team_location_en": str,
      "guest_team_name": str,     // Название команды хозяев (отображаются вторыми/справа)
      "guest_team_name_en": str,
      "guest_team_logo": str,
      "guest_team_location": str,
      "guest_team_location_en": str,
      "risk_costs": decimal,       // Сумма рисков
      "stages_status": {          // Общий статус по этапам
        "before": {                        // До матча
          "progress_percent": int,                 // Готовность
          "checklist_items_not_resolved": int,     // Не готовы
          "checklist_items_total": int             // Всего
        },
        "during": {                        // Во время
          "progress_percent": int,                 // Готовность
          "checklist_items_not_resolved": int,     // Не готовы
          "checklist_items_total": int             // Всего
        },
        "after": {                         // После
          "progress_percent": int,                 // Готовность
          "checklist_items_not_resolved": int,     // Не готовы
          "checklist_items_total": int             // Всего
        }
      },
      "incidents_active": int,    // Сколько инцидентов сейчас активно
      "incidents_critical": int,  // Из них критических
      "incidents_major": int,     // Из них серьёзных
      "incidents_minor": int,     // Из них незначительных
      "top_incidents": [          // до 3 важнейших инцидентов
        {
          "id": int,
          "name": str,            // Название
          "created": str          // ISO datetime,
          "severity": IncidentSeverity,
          "department_name": str  // Название отдела
        },
        ...
      ],
      "top_departments": [        // до 3 отделов с худшим статусом
        {
          "id": 3,
          "name": str, 
          "before_percent": int,  // % готовности до
          "during_percent": int,  // % готовности во время
          "after_percent": int,   // % готовности после
          "incidents_active": int // активных инцидентов
        },
        ...
      ]
      "match_stats": {
          "goals_p1": [int, int]|null,      // Голы в 1 периоде
          "goals_p2": [int, int]|null,      // Голы в 2 периоде
          "goals_p3": [int, int]|null,      // Голы в 3 периоде
          "goals_ot": [int, int]|null,      // Голы в овертайме
          "shots_on_goal": [int, int]|null, // Броски
          "penalty": [int, int]|null        // Штрафные
      },
      "fin_data": {
          "tickets_sold": int|null,
          "tickets_quota": int|null,
          "tickets_used": int|null,
          "ticket_revenue": decimal|null,
          "merch_revenue": decimal|null,
          "total_revenue": decimal|null
      }
}
```


### OrganizationConfigList
- Возвращает конфиги организаций, в которых состоит пользователь.

**Запрос**
```javascript
GET /api/events/config/
```

**Ответ**
```javascript
[
  {
    "id": 1,
    "organization": int,                 // id организации
    "default_incident_responsible": int, // id ответственного за инциденты 
    "teams": [                           // команды, для которых в организации будут генериться события
      {
        "id": int,
        "name": str,
        "name_en": str,
        ...
      }
    ]
  },
  ...
]
```


### Event Departments
- Возвращает текущее состояние задач, агрегированное по отделам
- Предназначено для отрисовки начального экрана руководителя и дашборда отдела
- В отличии от других API, агрегация не учитывает ролевую модель - суммируются результаты по всем задачам, даже если юзер не имеет права на их чтение
- Можно получить общее состояние, или состояние по конкретному этапу, передав в параметре `stage` число из енама EventStage. 

**Запрос**
```
GET /api/events/<event_id>/departments/?stage=
```

**Ответ**
```javascript
[
  {
    "id": int,                       // id отдела
    "name": str,                     // Название отдела
    "department_head": {             // Данные начальника
      "id": int,                       // id пользователя
      "first_name": str,               // Имя
      "last_name": str,                // Фамилия
      "avatar": url,                   // Аватар
      "user_role": UserRole            // Должность
    },
    "incidents_active": int,         // Сколько инцидентов сейчас активно
    "risk_costs": decimal,           // Сумма рисков
    "progress_percent": int,         // Прогресс выполнения в процентах
    "checklist_items_resolved": int, // Задач выполнено 
    "checklist_items_approved": int, // Задач принято
    "checklist_items_total": int,    // Задач всего
    "checklist_approved": bool       // Принят ли этап (или все этапы, если stage не указан)
  },
  ...
]

```

### EventOrganization
- Возвращает структуру организации по событию
- Показываются все отделы, начальники, и т.д., даже если они не имеют задач
- Доступен для чтения всем сотрудникам организации (не сотрудникам вернётся HTTP404)

**Запрос**
```
GET /api/events/<event_id>/organization/
```

**Ответ**
```javascript
{
  "id": int,
  "name": str,              // Название организации
  "location": str,          // Локация организации (пока не используется)
  "logo": url,              // Логотип организации (пока не используется)
  "description": str,       // Описание (пока не используется)
  "admins": [               // Данные начальников (UserRole 1, 2, 10)
    {
      "id": int,                       // id пользователя
      "first_name": str,               // Имя
      "last_name": str,                // Фамилия
      "avatar": url,                   // Аватар
      "user_role": UserRole            // Должность
    },
    ...
  ],
  "departments": [          // Отделы
    {
      "id": int,
      "name": str,          // Название отдела
      "all_users": [        // Данные всех сотрудников, сортированные по должности
        {
          "id": int,                       // id пользователя
          "first_name": str,               // Имя
          "last_name": str,                // Фамилия
          "avatar": url,                   // Аватар
          "user_role": UserRole            // Должность
        },
        ...
      ],
    },
    ...
  ]
}
```

### Event - MyStatus
- Возвращает статус текущего пользователя в рамках события:
  - Агрегацию по рискам, задачам, процессу выполнения для текущего пользователя
  - Членство и роли текущего пользователя в организации и её отделах
  - Списки подчинённых по отделам (люди, которым можно через POST UserAction назначать задачи и инциденты). 
  - Первым в списке подчинённых всегда стоит сам пользователь

**Запрос**
```
GET /api/events/3/my_status/
```

**Ответ**
```javascript
HTTP200 OK
{
  "incidents_active": int,         // Сколько инцидентов сейчас активно
  "risk_costs": decimal,           // Сумма рисков
  "progress_percent": int,         // Прогресс выполнения в процентах
  "checklist_items_resolved": int, // Задач выполнено 
  "checklist_items_approved": int, // Задач принято
  "checklist_items_total": int,    // Задач всего
  "checklist_approved": bool       // Приняты ли все задачи
  "organization": {                // Данные организации
    "id": int,
    "name": str,                   // Название организации
    "user_role": UserRole,         // Глобальная роль текущего пользователя в организации 
  },
  "departments": [
    {
      "id": int,
      "name": str,                 // Название отдела
      "user_role": UserRole,       // Роль текущего пользователя в отделе (может оверрайдиться более высокой глобальной)
      "subordinates": [            // Список подчинённых. Первый элемент - всегда сам юзер
        {
          "id": int,
          "first_name": str,
          "last_name": str,
          "avatar": url,
          "user_role": UserRole
        },
        ...
      ]
    }
  ]
}
```

### EventList

Предусмотрен ListView событий - на случай, если мы решим делать отдельный календарь. 

**Запрос**
- Доступны параметры запроса:
  - `team` - показывать только события команды с этим id
  - `rolling_window` - показывать события для главной страницы (просходящие в окне +- 2 дней)
  - `q` - строка для поиска по параметру `name`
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
      "organization": int,           // fk на организацию
      "match": int|null,             // fk на игру
      "name": str,                   // Название события
      "name_en": str,                // Название на английском
      "location": str,               // Место проведения
      "location_en": str,
      "utc_datetime": str,           // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str,             // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
      "read_only": bool,             // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool,          // Разрешение на удаление
      "stage": EventStage,           // Текущий этап
      "status": EventStatus,      // Статус события (главная / краткий отчёт / детальный отчёт)
      "host_team_name": str,         // Название команды хозяев (отображаются первыми/слева)
      "host_team_name_en": str,
      "host_team_logo": url,
      "guest_team_name": str,        // Название команды хозяев (отображаются вторыми/справа)
      "guest_team_name_en": str,
      "guest_team_logo": str,
      "incidents_active": int,       // Сколько инцидентов сейчас активно
      "risk_costs": decimal,         // Сумма рисков
      "stages_status": {          // Общий статус по этапам
        "before": {                        // До матча
          "progress_percent": int,                 // Готовность
          "checklist_items_not_resolved": int,     // Не готовы
          "checklist_items_total": int             // Всего
        },
        "during": {                        // Во время
          "progress_percent": int,                 // Готовность
          "checklist_items_not_resolved": int,     // Не готовы
          "checklist_items_total": int             // Всего
        },
        "after": {                         // После
          "progress_percent": int,                 // Готовность
          "checklist_items_not_resolved": int,     // Не готовы
          "checklist_items_total": int             // Всего
        }
      },
      "incidents_active": int,    // Сколько инцидентов сейчас активно
      "incidents_critical": int,  // Из них критических
      "incidents_major": int,     // Из них серьёзных
      "incidents_minor": int,     // Из них незначительных
      "top_incidents": [          // до 3 важнейших инцидентов
        {
          "id": int,
          "name": str,            // Название
          "created": str          // ISO datetime,
          "severity": IncidentSeverity,
          "department_name": str  // Название отдела
        },
        ...
      ],
      "top_departments": [        // до 3 отделов с худшим статусом
        {
          "id": 3,
          "name": str, 
          "before_percent": int,  // % готовности до
          "during_percent": int,  // % готовности во время
          "after_percent": int,   // % готовности после
          "incidents_active": int // активных инцидентов
        },
        ...
      ],
    },
    ...
  ]
}
```

### EventUpdate

Можно обновлять существующие события, если `read_only == false`. Все параметры опциональны.

**Запрос**
```javascript
PATCH /api/events/<event_id>/
    {
      "match": int|null,        // fk на игру
      "name": str,              // Название события
      "name_en": str,           // Название на английском
      "location": str,          // Место проведения
      "location_en": str,
      "utc_datetime": str,      // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str,        // HH:MM:SS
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
      "organization": int,           // fk на организацию
      "match": int|null,             // fk на игру
      "name": str,                   // Название события
      "name_en": str,                // Название на английском
      "location": str,               // Место проведения
      "location_en": str,
      "utc_datetime": str,           // ISO datetime, например, "2026-08-19T13:15:00+03:00"
      "utc_offset": str,             // HH:MM:SS
      "description": str,
      "attendance": int|null,
      "revenue": decimal|null,
      "read_only": bool,             // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool,          // Разрешение на удаление
      "stage": EventStage,           // Текущий этап
      "status": EventStatus,      // Статус события (главная / краткий отчёт / детальный отчёт)
      "host_team_name": str,         // Название команды хозяев (отображаются первыми/слева)
      "host_team_name_en": str,
      "host_team_logo": url,
      "guest_team_name": str,        // Название команды хозяев (отображаются вторыми/справа)
      "guest_team_name_en": str,
      "guest_team_logo": str,
      "incidents_active": int,       // Сколько инцидентов сейчас активно
      "risk_costs": decimal          // Сумма рисков
}
```

### EventDestroy

Можно удалять существующие события, если `allow_delete == true`. 

**Запрос**
```
DELETE /api/events/<event_id>/
```

**Ответ**
```
HTTP 204 NO CONTENT
```



### Финансовые показатели (EventFinancialData)
- Позволяет получить финансовые показатели по id события, не перезагружая событие целиком
- Позволяет задать финансовые показатели по id события

**Запрос**
```javascript
GET /api/events/<event_id>/financial_data/
```
```javascript
PATCH /api/events/<event_id>/financial_data/
{ // Все параметры опциональны
  "tickets_sold": int|null,
  "tickets_quota": int|null,
  "tickets_used": int|null,
  "ticket_revenue": decimal|int|null,
  "merch_revenue": decimal|int|null,
  "total_revenue": decimal|int|null
}
```

**Ответ**
```javascript
{
  "tickets_sold": int|null,
  "tickets_quota": int|null,
  "tickets_used": int|null,
  "ticket_revenue": decimal|null,
  "merch_revenue": decimal|null,
  "total_revenue": decimal|null
}
```



## Задачи (ChecklistItem)

### ChecklistItemList

- Используется для получения списка задач
- По умолчанию API возвращает вообще все задачи, доступные для чтения текущему пользователю. Это не очень полезно, поэтому добавлена возможность фильтрации результата через параметры запроса: 
  - `event` - id события, самый нужный нам параметр
  - `q` - строка для поиска по параметру `name`
  - `stage` - этап события (int)
  - `substage` - подэтап события (int)
  - `status` - статус задачи (int)
  - `department` - id отдела 
  - `user` - id пользователя
- Основной сценарий использования - запросить задачи по текущему событию `GET /api/events/tasks/?event=<event_id>` и заполнить ими интерфейс. 
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

**Запрос**
```javascript
GET /api/events/tasks/?event=<event_id>
```

**Ответ**
```javascript
HTTP 200 OK
{
  "count": int,
  "next": url|null,
  "previous": url|null,
  "results": [
    {
      "id": int,
      "organization": int,                    // fk на организацию
      "checklist_item_template": int|null,    // fk на шаблон задачи
      "event": int,                           // fk на событие
      "stage": EventStage,
      "substage": EventSubstage,
      "position": int,                        // порядок в пределах события
      "status": ItemStatus,
      "previously_declined": bool,            // Была ранее отклонена при приёмке или нет
      "name": str,
      "description": str,
      "department": int,                      // fk на отдел
      "user": int,                            // fk на ответственного
      "resolve_until": str,                   // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "incident_auto_trigger": bool,          // Включение автоматического срабатывания инцидента 
      "incident_template": int,               // fk на шаблон инцидента для автоматического срабатывания
      "read_only": bool,                      // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool,                   // Разрешение на удаление
      "incidents_active": int,                // Количество активных инцидентов
      "risk_costs": int                       // Сумма рисков
    },
  ]
}
```


### ChecklistItemCreate
- Используется для создания новых задач
- При создании вместе с загрузкой файлов - загружаем файлы через [Presigned URL](#получение-ссылки), прикрепляем ссылки на S3 в параметр `media`

**Запрос**
```javascript
POST /api/events/tasks/
{
      "checklist_item_template": int|null,    // fk на шаблон задачи
      "event": int,                           // fk на событие
      "stage": EventStage,
      "substage": EventSubstage,
      "position": int,                        // порядок в пределах события
      "status": ItemStatus,
      "previously_declined": bool,            // Была ранее отклонена при приёмке или нет
      "name": str,
      "description": str,
      "department": int,                      // fk на отдел
      "user": int,                            // fk на ответственного
      "resolve_until": str,                   // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "incident_auto_trigger": bool,          // Включение автоматического срабатывания инцидента 
      "incident_template": int,               // fk на шаблон инцидента для автоматического срабатывания
      "media": [                              // Ссылки на S3
         {"file": url},
         ...
      ]
}
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "organization": int,                     // fk на организацию
      "checklist_item_template": int|null,     // fk на шаблон задачи
      "event": int,                            // fk на событие
      "stage": EventStage,
      "substage": EventSubstage,
      "position": int,                         // порядок в пределах события
      "status": ItemStatus,
      "previously_declined": bool,             // Была ранее отклонена при приёмке или нет
      "name": str,
      "description": str,
      "department": int,                       // fk на отдел
      "user": int,                             // fk на ответственного
      "resolve_until": str,                    // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "incident_auto_trigger": bool,          // Включение автоматического срабатывания инцидента 
      "incident_template": int,               // fk на шаблон инцидента для автоматического срабатывания
      "read_only": bool,                      // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool                    // Разрешение на удаление
      "incidents_active": int,                // Количество активных инцидентов
      "risk_costs": int                       // Сумма рисков
}
```


### ChecklistItemUpdate
- Можно обновлять существующие задачи, если `read_only == false`. Все параметры опциональны.
- НЕ ИСПОЛЬЗУЕТСЯ для:
  - изменения исполнителя и отдела
  - изменения статуса задачи
  - добавления комментариев


**Запрос**
```javascript
PATCH /api/events/tasks/<id>/
{
      "position": int,                   // порядок в пределах события
      "name": str,
      "description": str,
      "resolve_until": str,              // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "incident_auto_trigger": bool,     // Включение автоматического срабатывания инцидента 
      "incident_template": int,          // fk на шаблон инцидента для автоматического срабатывания
      "media": [                         // Ссылки на S3
         {"file": url},
         ...
      ]
}
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "organization": int,                     // fk на организацию
      "checklist_item_template": int|null,     // fk на шаблон задачи
      "event": int,                            // fk на событие
      "stage": EventStage,
      "substage": EventSubstage,
      "position": int,                         // порядок в пределах события
      "status": ItemStatus,
      "previously_declined": bool,             // Была ранее отклонена при приёмке или нет
      "name": str,
      "description": str,
      "department": int,                       // fk на отдел
      "user": int,                             // fk на ответственного
      "resolve_until": str,                    // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "incident_auto_trigger": bool,           // Включение автоматического срабатывания инцидента 
      "incident_template": int,                // fk на шаблон инцидента для автоматического срабатывания
      "read_only": bool,                       // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool                     // Разрешение на удаление
      "incidents_active": int,                 // Количество активных инцидентов
      "risk_costs": int,                       // Сумма рисков
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
}
```

### ChecklistItemDestroy

Можно удалять существующие задачи, если `allow_delete == true`. 

**Запрос**
```
DELETE /api/events/tasks/<id>/
```

**Ответ**
```
HTTP 204 NO CONTENT
```

## Инциденты (Incident)

### IncidentList

- Используется для получения списка инцидентов
- По умолчанию API возвращает вообще все инциденты, доступные для чтения текущему пользователю. Это не очень полезно, поэтому добавлена возможность фильтрации результата через параметры запроса: 
  - `event` - id события, самый нужный нам параметр
  - `q` - строка для поиска по параметру `name`
  - `stage` - этап события (int)
  - `status` - статус инцидента (int)
  - `department` - id отдела 
  - `user` - id пользователя
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
- При создании вместе с загрузкой файлов - загружаем файлы через [Presigned URL](#получение-ссылки), прикрепляем ссылки на S3 в параметр `media`

**Запрос**
```javascript
GET /api/events/incidents/?event=<event_id>
```

**Ответ**
```javascript
HTTP 200 OK
{
  "count": int,
  "next": url|null,
  "previous": url|null,
  "results": [
    {
      "id": int,
      "organization": int,               // fk на организацию
      "incident_template": int|null,     // fk на шаблон
      "event": int,                      // fk на событие
      "checklist_items": [int],          // m2m на задачи 
      "stage": EventStage,
      "substage": EventSubstage,
      "status": ItemStatus,
      "severity": IncidentSeverity,      // Серьёзность
      "name": str,
      "description": str,
      "department": int,                 // fk на отдел
      "user": int,                       // fk на ответственного
      "resolve_until": str,              // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "escalate_if_unresolved": bool,    // Эскалировать, если просрочен
      "severity_if_unresolved": IncidentSeverity, // Серьёзность при эскалации
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "risks": [int],                    // id рисков
      "read_only": bool,                 // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool               // Разрешение на удаление
    },
  ]
}
```

### IncidentCreate
- Используется для создания новых инцидентов
- Нельзя создать два инцидента с одним именем в пределах события - иначе вернётся HTTP 400 Bad request
- По заполнению поле с рисками:
  - Если указаны id рисков в параметре `risks` - параметр `risk_costs` перезаписывается суммой параметров `cost` указанных рисков
  - Можно указать `risk_costs` напрямую, в этом случае параметр `risks` следует оставить пустым
  - Можно не указывать ни того, ни другого, в таком случае `risks = []` и `risk_costs = 0` 

**Запрос**
```javascript
POST /api/events/incidents/
{
      "incident_template": int|null,     // fk на шаблон
      "event": int,                      // fk на событие
      "stage": EventStage,
      "substage": EventSubstage,
      "severity": IncidentSeverity,      // Серьёзность
      "name": str,
      "description": str,
      "department": int,                 // fk на отдел
      "user": int,                       // fk на ответственного
      "checklist_items": [int],          // id задач
      "resolve_until": str,              // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "escalate_if_unresolved": bool,    // Эскалировать, если просрочен
      "severity_if_unresolved": IncidentSeverity, // Серьёзность при эскалации
      "media": [                         // Ссылки на S3
         {"file": url},
         ...
      ]
      "risks": [int], // id рисков
      "risk_costs": decimal // Сумма возможных убытков
}
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "organization": int,               // fk на организацию
      "incident_template": int|null,     // fk на шаблон
      "event": int,                      // fk на событие
      "checklist_items": [int],          // id задач 
      "stage": EventStage,
      "substage": EventSubstage,
      "status": ItemStatus,
      "severity": IncidentSeverity,      // Серьёзность
      "name": str,
      "description": str,
      "department": int,                 // fk на отдел
      "user": int,                       // fk на ответственного
      "resolve_until": str,              // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "escalate_if_unresolved": bool,    // Эскалировать, если просрочен
      "severity_if_unresolved": IncidentSeverity, // Серьёзность при эскалации
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "risks": [int],                    // id рисков
      "read_only": bool,                 // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool               // Разрешение на удаление
}
```


### IncidentUpdate
- Можно обновлять существующие инциденты, если `read_only == false`. Все параметры опциональны.
- НЕ ИСПОЛЬЗУЕТСЯ для:
  - изменения исполнителя и отдела
  - изменения статуса
  - добавления комментариев
- Поля `risks` и `risk_costs` работают как описано в предыдущем разделе


**Запрос**
```javascript
PATCH /api/events/incidents/<id>/
{
      "stage": EventStage,
      "substage": EventSubstage,
      "severity": IncidentSeverity,      // Серьёзность
      "name": str,
      "description": str,
      "checklist_items": [int],          // m2m на задачи 
      "resolve_until": str,              // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "escalate_if_unresolved": bool,    // Эскалировать, если просрочен
      "severity_if_unresolved": IncidentSeverity, // Серьёзность при эскалации
      "media": [                         // Ссылки на S3
         {"file": url},
         ...
      ],
      "risks": [],                       // id рисков
      "risk_costs": decimal              // Сумма возможных убытков
}
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "organization": int,               // fk на организацию
      "incident_template": int|null,     // fk на шаблон
      "event": int,                      // fk на событие
      "checklist_items": [int],          // m2m на задачи 
      "stage": EventStage,
      "substage": EventSubstage,
      "status": ItemStatus,
      "severity": IncidentSeverity,      // Серьёзность
      "name": str,
      "description": str,
      "department": int,                 // fk на отдел
      "user": int,                       // fk на ответственного
      "resolve_until": str,              // ISO datetime, например, "2026-05-28T22:00:00+03:00"
      "escalate_if_unresolved": bool,    // Эскалировать, если просрочен
      "severity_if_unresolved": IncidentSeverity, // Серьёзность при эскалации
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "risks": [int],                    // id рисков
      "read_only": bool,                 // Разрешение на редактирование (обратный флаг)
      "allow_delete": bool               // Разрешение на удаление
}
```

## Риски (Risk)

### RiskList

- Добавляются и редактируются через панель администратора
- Доступны параметры запроса:
  - `q` - строка для поиска по параметру `name`
  - `cost__gte` - фильтр >= по параметру `cost`, `?cost_gte=1000` возвращает все риски от 1000 р и "дороже"
  - 'cost__lte' - фильтр <= по параметру `cost`, `?cost_lte=1000` возвращает все риски от 1000 р и "дешевле"
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

**Запрос**
```
GET /api/events/risks/
```

**Ответ**
```javascript
HTTP 200 OK
{
  "count": int,
  "next": url|null,
  "previous": url|null,
  "results": [
    {
      "id": int,
      "organization": int,
      "name": str,
      "description": str,
      "cost": decimal,
      "read_only": bool,        // Разрешение на редактирование (обратный флаг)
      "allow_delete": false     // Разрешение на удаление
    },
    ...
  ]
}
```

## Действия пользователей (UserAction)

Действия пользователей - основной инструмент взаимодействия со списками задач. 

Если хотябы одна из проверок проваливается - вернётся HTTP 400 BAD REQUEST с кратким объяснением причин

### UserActionList

- По умолчанию API возвращает вообще все действия, доступные для чтения текущему пользователю. Это не очень полезно, поэтому добавлена возможность фильтрации результата через параметры запроса: 
  - `event` - id события, самый нужный нам параметр
  - `checklist_item` - id задачи
  - `incident` - id инцидента
  - `user` - id пользователя
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

**Запрос**
```
GET /api/events/actions/
```

**Ответ**
```javascript
HTTP 200 OK
{
  "count": int,
  "next": url|null,
  "previous": url|null,
  "results": [
    {
      "id": int,
      "user": int,                       // fk на пользователя
      "event": int,                      // fk на событие
      "checklist_item": int|null,        // fk на задачу
      "incident": int|null,              // fk на инцидент
      "previous_status": int|null,       // Предыдущий статус
      "new_status": int|null,            // Новый статус
      "previous_department": int|null,   // Предыдущий отдел
      "new_department": int|null,        // Новый отдел
      "previous_user": int|null,         // Предыдущий ответственный
      "new_user": int|null,              // Новый ответственный
      "comment": str,                    // Комментарий
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "read_only": bool,                 // Разрешение на редактирование (обратный флаг)
      "allow_delete": false              // Разрешение на удаление
    },
    ...
  ]
}
```

### UserActionCreate

- При создании действия выполняется следующий алгоритм:
  - Проверяется валидность полей
  - Проверяется, доступно ли данное действие пользователю 
  - Проверяется, не является ли действие нулевым (меняет ли оно состояние чего-либо)
  - Проверяется, не является ли действие дубликатом
  - Создаётся запись действия в БД, после чего обновляются связанные с действием ключи в таблицах задач и инцидентов

- При создании действия обязательно нужно указать параметр `event` и одно из (`checklist_item`, `incident`)
- Все остальные параметры опциональны. При отправке запроса нужно отправить только параметр, соответствующий текущему действию пользователя, остальные можно заглушить в `null` или не отправлять совсем
- Параметры с префиксом `previous_` заполняются на бэкенде и игронируются при чтении запроса

**Запрос**
```
POST /api/events/actions/
{
      "id": int,
      "event": int,                     // fk на событие
      "checklist_item": int|null,       // fk на задачу
      "incident": int|null,             // fk на инцидент
      "new_status": int|null,           // Новый статус
      "new_department": int|null,       // Новый отдел
      "new_user": int|null,             // Новый ответственный
      "comment": str,                   // Комментарий
      "media": [                        // Ссылки на S3
         {"file": url},
         ...
      ]
}
```

**Ответ**
```javascript
HTTP 200 OK
{
      "id": int,
      "user": int,                       // fk на пользователя
      "event": int,                      // fk на событие
      "checklist_item": int|null,        // fk на задачу
      "incident": int|null,              // fk на инцидент
      "previous_status": int|null,       // Предыдущий статус
      "new_status": int|null,            // Новый статус
      "previous_department": int|null,   // Предыдущий отдел
      "new_department": int|null,        // Новый отдел
      "previous_user": int|null,         // Предыдущий ответственный
      "new_user": int|null,              // Новый ответственный
      "comment": str,                    // Комментарий
      "media": [
        {
          "id": int,
          "event": int,
          "organization": int,
          "file": url,
          "user": int,
          "read_only": bool,
          "allow_delete": bool
        },
        ...
      ], 
      "read_only": bool,                 // Разрешение на редактирование (обратный флаг)
      "allow_delete": false              // Разрешение на удаление
}
```

## Медиафайлы (Media)

### Получение ссылки

Клиент запрашивает у сервера одноразовую ссылку для загрузки видеозаписи на S3:
```
GET /api/events/media/presigned_url/?extension=png
```

Здесь `extension` - расширение имени файла.

При этом сервер запрашивает у облака одноразовую ссылку через механизм [Presigned URL](https://yandex.cloud/en-ru/docs/storage/concepts/pre-signed-urls) и возвращает клиенту ответ вида:
```json
{
    "url": "https://storage.yandexcloud.net/hockeyscoutpro-video",
    "fields": {
        "key": "video/0123456789abcefg.webm",
        "x-amz-algorithm": "AWS4-HMAC-SHA256",
        "x-amz-credential": "YCAJE98uTrKJwAtqw********/20250516/ru-central1/s3/aws4_request",
        "x-amz-date": "20250516T145901Z",
        "policy": "eyJleHBpcmF0aW9uIjogIjIwMjUtMDUtMTZUMTU6NTk6MDFaIiwgImNvbmRpdGlvbnMiOiBbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsIDEsIDUyNDI4ODBdLCB7ImJ1Y2tldCI6ICJhbHRhcmFza2luLXRlc3Rlci1idWNrZXQifSwgeyJrZXkiOiAiZmlsZS50eHQifSwgeyJ4LWFtei1hbGdvcml0aG0iOiAiQVdTNC1ITUFDLVNIQTI1NiJ9LCB7IngtYW16LWNyZWRlbnRpYWwiOiAiWUNBSkU5OHVUcktKd0F0cXdySEpYTmg1TC8yMDI1MDUxNi9ydS1jZW50cmFsMS9zMy9hd3M0X3JlcXVlc3QifSwgeyJ4LWFtei1kYXRlIjogIjIwMjUwNTE2VDE0NTkw********",
        "x-amz-signature": "c2e1783095d20d89a7683fc582527740541de16156569d9950cfb1b7********"
    }
}
```

### Использование ссылки

Клиент может использовать полученную ссылку, чтобы загрузить видео на S3. Для этого нужно отправить запрос:

```javascript
POST https://storage.yandexcloud.net/hockeyscoutpro-video/
Content-Type: multipart/form-data
User-Agent: AndroidApp
```

К запросу должны быть прикреплены значения полей `key`, `X-Amz-Algorithm`, `X-Amz-Credential`, `X-Amz-Date`, `policy`, `X-Amz-Signature` из полученного ответа типом содержимого `multipart/form-data`. Само видео отправляется в поле `file`.

Если всё хорошо, в ответ придёт `HTTP204 No Content`

Установлены следующие ограничения:

- Время жизни ссылки 24 часа 
- Максимальный размер тела 50 Мб

### MediaCreate

В случае успешной загрузки клиент регистрирует загруженный файл на сервере. При этом можно сразу же привязать медиафайл к задаче, инциденту или действию, если они на момент регистрации уже созданы. 

**Запрос**
```javascript
POST /api/events/media/
{
  "file": url                  // Ссылка на S3
  "event": int,                // Обязательный параметр - id события
  "checklist_item": int|null,  // Необязательный параметр - id задачи
  "incident": int|null,        // Необязательный параметр - id инцидента
  "user_action": int|null,     // Необязательный параметр - id действия пользователя
}
```

**Ответ**
```javascript
{
  "id": int,
  "event": int,
  "organization": int,
  "file": url,
  "user": int,
  "read_only": bool,
  "allow_delete": bool,
}
```

### MediaList
- По умолчанию API возвращает вообще все медиа файлы, доступные для чтения текущему пользователю. Это не очень полезно, поэтому добавлена возможность фильтрации результата через параметры запроса: 
  - `event` - id события
  - `user` - id пользователя
  - `incident` - id инцидента
  - `checklist_item` - id задачи
  - `user_action` - id действия пользователя
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

**Запрос**
```javascript
GET /api/events/media/
```

**Ответ**
```javascript
{
  "count": int,
  "next": url,
  "previous": url,
  "results": [
    {
      "id": int,
      "event": int,
      "organization": int,
      "file": url,
      "user": int,
      "read_only": bool,
      "allow_delete": bool,
    },
    ...
  ]
}
```

## Шаблоны

### Шаблоны задач (ChecklistItemTemplate) - List
- ChecklistItemTemplate - шаблон, содержащий все необходимые поля для быстрого создания задачи. Предполагается, что пользователь открывает форму создания задачи (её пока нет в фигме, хотя есть кнопка "+" для её открытия), и может при желании выбрать из выпадающего списка один из шаблонов. При этом значения полей `stage`, `name`, `description`, `department`, `user`, `incident_auto_trigger`, `incident_template` копируются из шаблона в поля формы, в поле `checklist_item_template` записывается `id` шаблона, а в поле `resolve_until` записывается сумма датывремени начала матча и значения поля `resolve_until` шаблона.
- Второй юзкейс - автоматическая генерация задач на сервере
- Создаётся и редактируется через панель администратора
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
- Доступны параметры запроса: 
  - `q` - строка для поиска по параметру `name`

**Запрос**
```
GET /api/events/tasks/templates/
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
      "organization": int,
      "stage": EventStage,
      "substage": EventSubstage,
      "position": int,
      "name": str,
      "description": str,
      "department": int|null,
      "user": int,
      "resolve_until": "HH:MM:SS"|null, // Срок исполнения относительно начала матча
                                        // (например, "-02:00:00" - за два часа до начала)
      "incident_auto_trigger": bool,
      "incident_template": int,
      "read_only": true,
      "allow_delete": false
    },
    ...
  ]
}
```

### Шаблоны инцидентов (IncidentTemplate) - List
- IncidentTemplate - шаблон, содержащий все необходимые поля для быстрого создания инцидента. Предполагается, что пользователь открывает форму создания инцидента, и может при желании выбрать из выпадающего списка один из шаблонов. При этом значения полей `name`, `description`, `department`, `user`, `escalate_if_unresolved`, `severity_if_unresolved` копируются из шаблона в поля формы, в поле `incident_template` записывается `id` шаблона, а в поле `resolve_until` записывается сумма датывремени начала матча и значения поля `resolve_until` шаблона.
- Второй юзкейс - автоматическая генерация инцидентов на сервере по задачам с включённым `incident_auto_trigger`
- Создаётся и редактируется через панель администратора
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
- Доступны параметры запроса: 
  - `q` - строка для поиска по параметру `name`

**Запрос**
```
GET /api/events/incidents/templates/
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
      "organization": int,
      "name": str,
      "description": str,
      "severity": IncidentSeverity,
      "department": int|null,
      "user": int,
      "resolve_until": "HH:MM:SS"|null, // Срок исполнения относительно начала матча 
                                        // (например, "-02:00:00" - за два часа до начала)
      "risks": [int], 
      "escalate_if_unresolved": bool,
      "severity_if_unresolved": IncidentSeverity,
      "read_only": true,
      "allow_delete": false
    },
    ...
  ]
}
```


### Шаблоны списков задач (ChecklistTemplate) - List
- НЕ ИСПОЛЬЗУЕТСЯ в текущей версии интерфейса (возможно, будет нужен позже)
- ChecklistTemplate - именованный список шаблонов задач (ChecklistItemTemplate), предназначенный для генерации готовых списков задач по определённой цели - например, "Организация выездного матча", "Организация домашнего матча", и т.д.
- Создаётся и редактируется через панель администратора
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
- Доступны параметры запроса: 
  - `q` - строка для поиска по параметру `name`

**Запрос**
```
GET /api/events/templates/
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
      "organization": int,
      "name": str,
      "description": str,
      "department": int|null,
      "read_only": true,
      "allow_delete": false,
      "checklist_item_templates": [
        {
          "id": int,
          "organization": int,
          "stage": EventStage,
          "substage": EventSubstage,
          "position": int,
          "name": str,
          "description": str,
          "department": int,
          "user": int,
          "resolve_until": "HH:MM:SS"|null, // Срок исполнения относительно начала матча 
                                            // (например, "-02:00:00" - за два часа до начала)
          "incident_auto_trigger": bool,
          "incident_template": int|null,
          "read_only": true,
          "allow_delete": false
        },
        ...
      ]
    }
  ]
}
```

## Главная страница

Для работы с API на главной странице:
- Отправляем [запрос на конфигурации](#organizationconfiglist). Из каждого конфига извлекаем список команд. Вкладки главной называем по параметру `name` или `name_en` команд
- Содержание вкладки определяется по id команды. Отправляем [запрос списка событий](#EventList) с параметрами `?team={id}&rolling_window=1`. В ответ вернутся полные детали всех событий с командой в окне +- 2 дня от текущего момента. Из них заполняем большую часть интерфейса деталей.
- Периодически [перезапрашиваем](#EventDetail) открытое сейчас событие по id
- Блок "Спортивный результат" изначально отрисовываем по [запросу](#MatchDetail). Статус матча отображаем по параметру `stage` события. 
- Для обновления блока "Спортивный результат" используем вебсокет-броадкастер https://github.com/National-Scouting-Association/docs/wiki/API-%E2%80%90-5-%D0%9E%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B5-%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F
