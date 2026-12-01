# Общая информация по работе с API

## Хост
https://hockeyscout.pro

## HTTP заголовки
- **Authorization** "Token {api_token}"
- **User-Agent** "AndroidApp"
- **Content-Type** "application/json"
- **System** "Android {version}"
- **Machine** - id устройства (по возможности)
- **HockeyScoutProVersion** - "Mobile v{version}"

## Медиафайлы
API предоставляет url к фото игроков и лого команд в исходном разрешении. Есть возможность скачивать их уменьшенные копии. Это особенно удобно с фотографиями игроков, т.к. в уменьшенном виде они имеют одинаковый аспект `1:1` (квадратные).

Для получения уменьшенного фото нужно заменить `/photo/` в url на `/photo_m/`, `/photo_s/`, или `/photo_xs/`.
Аналогично с лого: `/logo/` на `/logo_m/`, `/logo_s/`, или `/logo_xs/`.

![photo](https://hockeyscout.pro/media/photo/30629_1c4aaec8a277c9b5a458245d6599e3f0.jpg)
![photo_m](https://hockeyscout.pro/media/photo_m/30629_1c4aaec8a277c9b5a458245d6599e3f0.jpg)
![photo_s](https://hockeyscout.pro/media/photo_s/30629_1c4aaec8a277c9b5a458245d6599e3f0.jpg)
![photo_xs](https://hockeyscout.pro/media/photo_xs/30629_1c4aaec8a277c9b5a458245d6599e3f0.jpg)

## Enumerations
Классифицированные данные (приоритет, лига, хват, позиция и т.д.) кодируются в виде целых чисел. 

```python
class League(IntEnum):
    MHL = 1
    KHL = 2
    VHL = 3
    NMHL = 4
    JHR = 5
    AHL = 6
    NHL = 7
    USHL = 8
    CHL = 9
    WHL = 10
    OHL = 11
    QMJHL = 12
    ECHL = 13
    BCHL = 19
    NAHL = 20
    NCAA = 21
    BY = 22

class Priority(IntEnum):
    A = 5
    B = 4
    C = 3
    D = 2
    W = 1
    No = 0
    Any = 6

class GameScore(BaseEnum):
    A = 4
    B = 3
    C = 2
    D = 1

class Role(IntEnum):
    Forward = 1
    Defence = 2
    Goalkeeper = 3

class Position(IntEnum):
    Left = 1
    Center = 2
    Right = 3

class Archetype(IntEnum):
    Sniper = 1
    Playmaker = 2
    TwoSidedForward = 3 
    AttackingForward = 4
    DefendingDefence = 5
    TwoSidedDefence = 6
    DefendingForward = 7
    AttackingDefence = 8

class Grip(IntEnum):
    LeftHanded = 1
    RightHanded = 3

class SeasonType(IntEnum):
    Regular = 1
    Playoff = 2
    Playin  = 3
    Playout = 4
    HopeCup = 5
    Junior = 10
    AllStar = 11
    PreSeason = 12

class MarksPeriod(IntEnum):
    AllTimeAvg = 0
    CurrentSeasonAvg = 1
    ThreeMonthAvg = 2
    CurrentMatch = 3

class PlayerMatchStatus(IntEnum):
    Any = 0
    NotViewed = 1
    Priority = 2
    Bookmarked = 3

class PlayerContactType(BaseEnum):
    Default = 0          # Контакт игрока
    AgentContact = 1     # Контакт агента
    ParentsContact = 2   # Контакт родителя
    Other = 3            # Прочее

class MatchPeriod(BaseEnum):
    Overall = 0
    P1 = 1
    P2 = 2
    P3 = 3
    Overtime = 4
```

## Пагинация
Запросы ListView по умлочанию используют [LimitOffset Pagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination). С запросом посылаются query parameters `limit` (сколько элементов вернуть) и `offset` (с какого элемента начать). Например:
```
GET https://hockeyscout.pro/api/mobile/teams/?limit=2&offset=10
```
Ответ содержит параметры `count`(сколько объектов всего), `next`(url следующей страницы), `previous`(url предыдущей страницы) и выборку `results`:
```javascript
HTTP/1.1 200 OK (11 headers)
{
    "count": 522,
    "next": "https://hockeyscout.pro/api/mobile/teams/?limit=2&offset=12",
    "previous": "https://hockeyscout.pro/api/mobile/teams/?limit=2&offset=8",
    "results": [
        {
            "id": 637,
            "name": "АНО \"ДХК Авангард\"",
            "name_en": "ANO \"DKhK Avangard\"",
            "abbreviation": null,
            "location": "Ивановская область",
            "location_en": "Ivanovskaya oblast",
            "league": 5,
            "logo": null
        },
        {
            "id": 535,
            "name": "АНО \"МХК \"ОЛИМПИЯ\"",
            "name_en": "ANO \"MKhK \"OLIMPIYa\"",
            "abbreviation": null,
            "location": "Кировская область",
            "location_en": "Kirovskaya oblast",
            "league": 5,
            "logo": "https://hockeyscout.pro/media/logo/377961-70_7144c702702bd9fc30b5817d109c2f6b.png"
        }
    ]
}

```
По умолчанию 
```
limit = 100
offset = 0
```

# Подключаемые опции

Для конфигурации приложения под конкретную организацию используется API подключаемых опций. Каждая опция представляет собой пару "id-название" и заводится через панель администратора. Если пользователю недоступна какая-то из подключаемых опций, в клиенте должны скрываться соответствующие ей виджеты, контроля использования подключаемых опций на бэкенде не предусмотрено.

Узнать о доступных текущему пользователю опций можно по запросу: 

```
GET /api/users/options/
```

В ответ придёт список, например:
```javascript
[
  {
    "id": 1,
    "name": "Детальный отчёт о матчах"
  },
  {
    "id": 5,
    "name": "Модуль \"Расписание команды\""
  }
]
```

Идентификация опции производится по параметру `id`, параметр `name` передаётся для удобства работы с API.

## ВАЖНО
Каждая фича в этом API соответствует какому-либо фрагменту логики. Этот фрагмент может быть связан с десктопным и/или мобильным клиентом, бэкендовыми API, фоновыми процессами на бэкенде. API не делает различий между клиентами и всегда отправляет полный список доступных фич, независимо от того, релевантны они для клиента-получателя или нет.