# Match List

- Возвращает информацию о множестве матчей для отображения списком (экраны "Календарь", "Все игры")
- Поддерживает фильтрацию через параметры запроса (query parameters)
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

## `GET` /api/mobile/matches/

### Параметры запроса
- `scout`: int - от имени какого скаута идёт просмотр (функционал руководителя)
- `date_start`: "YYYY-MM-DD" - дата, начиная с которой выдать список. Проверка нестрогая (>=). По умолчанию - сегодня
- `date_end`: "YYYY-MM-DD" - дата, по которую выдать список. Проверка нестрогая (<=). По умолчанию - никогда (пагинация примерно на год вперёд - пока не кончатся игры)
- `utc_offset`: "HH:MM:SS" - часовой пояс, по которому считать дату. По умолчанию +3:00.
- `league`: int - лига, матчи которой показывать (см. enum `League`) - DEPRECATED
- `leagues`: int,int,... - лиги, матчи которых показывать, разделённые запятыми
- `groups_jhr`: int,int,... - группы ФХР, матчи которых показывать, разделённые запятыми
- `team`: int - id команды, матчи которой показывать
- `bookmarked`: int - `1` - вкладка "Мое расписание", `0` или не указано - вкладка "Все игры"
- `player_status`: int - статус игрока (Не просмотренные / Приоритетные / В закладках), см. enum `PlayerMatchStatus`
- `location`: str - локация матча. Кириллица, один из результатов запроса к `/api/mobile/matches/locations/`, не забываем url encode

### Формат ответа
- `HTTP 200 OK` и JSON со списком матчей, если всё хорошо
```javascript
{
  "count": int,
  "next": url,
  "previous": url,
  "results": [
  {
      "id": int, // id матча
      "league": int, // Лига (см. enum `League`)
      "season": {}, // Данные о чезоне, как в `seasons.md`
      "utc_datetime": ISO8601 datetime, // Дата и время начала матча UTC
      "utc_offset": "+-HH:MM", // Часовой пояс, UTC+/-
      "score": str, // Счет (если есть)
      "stage": str, // Этап кубка или № в сезоне
      "location": str, // Локация
      "host_team": {}, // Данные о команде слева (хозяева), как в `teams.md`
      "guest_team": {},  // Данные о команде справа (гости), как в `teams.md`
      "comment": str, // Текстовый доклад об игре
      "bookmarked": bool, // Статус "В моем расписании"
      "assigned_by": user_id | null, // Статус "Назначен руководителем" и id руководителя
      "recommended": bool, // Статус "Рекомендовано к просмотру"

      // Эти параметры более не используются и оставлены для совместимости
      // Используйте `utc_datetime` в паре с `utc_offset`
      "time": "HH:MM:SS", // Время начала, МСК
      "date": "YYYY-MM-DD", // Дата 
    },
    ...
  ]
}
```

### Пример ответа
`GET /api/mobile/matches/?date_start=2024-01-01&date_end=2024-01-03`
```javascript
{
  "count": 7,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 30029,
      "league": 2,
      "season": {
        "id": 92,
        "active": true,
        "name": "Регулярный чемпионат",
        "name_en": "Regular Season",
        "season_id": 1217,
        "league": 2,
        "year": 2022,
        "season_type": 1
      },
      "time": "14:00:00",
      "date": "2024-01-03",
      "score": "2—4",
      "stage": "№522",
      "location": "Омск",
      "host_team": {
        "id": 32,
        "name": "Авангард",
        "name_en": "Avangard",
        "abbreviation": null,
        "location": "Омск",
        "location_en": "Omsk",
        "league": 2,
        "logo": "http://localhost:8000/static/icons/team_logo_placeholder_m.png"
      },
      "guest_team": {
        "id": 36,
        "name": "Салават Юлаев",
        "name_en": "Salavat Yulaev",
        "abbreviation": null,
        "location": "Уфа",
        "location_en": "Ufa",
        "league": 2,
        "logo": "http://localhost:8000/static/icons/team_logo_placeholder_m.png"
      },
      "comment": "",
      "bookmarked": false,
      "assigned_by": null,
      "recommended": false
    },
  ...
  ]
}
```

## `GET` /api/mobile/matches/locations/

- Возвращает список локаций для фильтрации по локации
- Поддерживает те же параметры запроса, что и `/api/mobile/matches/`. Игнорирует параметр `location`.

### Пример ответа
```
[
  "Балашиха",
  "Владивосток",
  "Екатеринбург",
  "Казань",
  "Магнитогорск",
  "Москва",
  "Нижнекамск",
  "Нижний Новгород",
  "Новосибирск",
  "Омск",
  "Санкт-Петербург",
  "Тольятти",
  "Уфа",
  "ФТ Сириус",
  "Хабаровск",
  "Челябинск",
  "Череповец",
  "Ярославль"
]
```

# Match Detail

- Возвращает детальную информацию о матче
- Используется для добавления матча в приоритетные и удаления из них
- Используется для добавления/изменения общего комментария к матчу
- Запросы разделены аналогично вкладкам в приложении
- Во всех случаях команда хозяев (hosts) отображается первой (слева или сверху), команда гостей (guests) отображается второй (справа или снизу).

## `GET` /api/mobile/matches/\<id\>/
- Возвращает данные для первой вкладки ("Обзор")

### Формат ответа
```javascript
{
    "id": int, // id матча
    "league":  int, // Лигаб см. League enum
    "season": json, // Сезон матча, как в SeasonDetail
    "utc_datetime": ISO8601 datetime // Дата и время начала матча UTC
    "utc_offset": "+-HH:MM:SS", // Часовой пояс, UTC+/-
    "stage": str, // Этап
    "location": "Череповец", // Место
    "host_team": json, // Команда хозяев, как TeamDetail
    "guest_team": json, // Команда гостей, как TeamDetail
    "comment": str, // Общий комментарий/доклад по игре
    "bookmarked": bool, // В календаре или нет
    "assigned_by": json|null, // Кто назначил
    "recommended": bool, // Тэг "Рекомендовани системой"
    "host_team_ready": bool, // Состав хозяев готов
    "guest_team_ready": bool, // Состав гостей готов
    "score": str, // Счёт одной строкой
    "host_team_score": int, // Счёт хозяев
    "guest_team_score": int, // Счёт гостей
    "players_not_viewed_count": int, // Непросмотренных игроков в матче
    "players_priority_count": int, // Приоритетных игроков в матче
    "players_bookmarked_count": int // Игроков в закладках в матче

    // Эти параметры более не используются и оставлены для совместимости
    // Используйте `utc_datetime` в паре с `utc_offset`
    "time": "HH:MM:SS", // Время начала
    "date": "YYYY-MM-DD", // Дата матча
}
```


## `PATCH` /api/mobile/matches/\<id\>/
- Позволяет изменить пользовательские параметры матча - принадлежность календарю и комментарий/доклад
- Позволяет пометить игроков матча как просмотренных в дату матча. Так как при этом прошлый даты перезаписываются новыми, отменить это действие невозможно.

### Формат запроса
- Все параметры опциональны
```javascript
{
    "bookmarked": bool, // true - добавить в кадендарь, false - удалить из календаря
    "comment": str // Текст доклада/комментария
    "viewed": bool // true - пометить игроков как просмотренных, false - ничего не делать.   
}
```

### Формат ответа
- `HTTP 202 ACCEPTED`, если всё хорошо
 
## `GET` /api/mobile/matches/\<id\>/host_team/
## `GET` /api/mobile/matches/\<id\>/guest_team/
- Возвращает данные для второй (/host_team/) или третьей (/guest_team/) вкладки
- `<pos>` - цифровая строка, определяющая положение игрока на листе в режиме отображения "Плитка".  Для втраатей - "0", "1", "2". Для полевых игроков - "0", "1", "2", "3", "4". Некоторые позиции могут быть пропущены.

### Формат ответа
```javascript
{
    "id": int, // id матча
    "host": bool, // Хозяева или гости
    "team": json, // Команда, как TeamDetail
    "goalkeepers": { // Вратари
        <pos> : { // Карточка игрока на позиции <pos>
            "id": int, // id игрока
            "name": str, // Имя кириллицей
            "name_en": str, // Имя латиницей
            "birthday": "YYYY-MM-DD", // ДР
            "role": int, // Амплуа (см. enum Role)
            "position": int|null, // Позиция (см. enum Position)
            "number": int|null, // Игровой номер
            "height": int|null, // Рост
            "weight": int|null, // Вес
            "photo": url|null, // Ссылка на фото
            "underage": bool, // Тэг "Underage"
            "goes_draft": bool, // Тэг "Draft"
            "viewed": bool, // Тэг "Не просмотрен" (инверсия)
            "bookmarked": bool, // Закладка
            "priority": int|null, // Приоритет
            "stats_current": { // Статистика, левый блок
                "season": json, // Сезон
                "games": int|null, // И
                "wins": int|null, // В
                "losses": int|null // П
            },
            "stats_previous": {  // Статистика,правый блок
                "season": json, // Сезон
                "games": int|null, // И
                "wins": int|null, // В
                "losses": int|null // П
            },
            "player_mark_draft": json, // Черновик доклада, если есть
            "player_mark_commit": json, // Опубликованный доклад, если есть
        }
    }
    "first_five" {
        <pos> : { // Карточка игрока на позиции <pos>
        ... // Те же поля, отличаются только статистикой
            "stats_current": { // Статистика, левый блок
                "season": json, // Сезон
                "games": int, // И
                "goals": int, // Ш
                "assists": int // А
            },
            "stats_previous": {  // Статистика,правый блок
                "season": json, // Сезон
                "games": int|null, // И
                "goals": int|null, // Ш
                "assists": int|null // А
            },
        }
    },
    "second_five": json, // Аналогично
    "third_five": json, // Аналогично
    "fourth_five": json, // Аналогично
}
```

# Обновление от 24.12.2025 - Ростеры
## `GET` /api/mobile/matches/\<id\>/host_team/roster/
## `GET` /api/mobile/matches/\<id\>/guest_team/roster/

- Возвращает данные для второй (/host_team/roster/) или третьей (/guest_team/roster/) вкладки при `host_team_ready=False` или `guest_team_ready=False`
- При отображении данных из этого API обязательно нужно указать, что это не фактический состав на матч, а ростер команды
- Количество игроков варьируется от 0 до 100+ в некоторых командах и ничем не ограничено
- Позиции игроков не определены
- Номера игроков могут отсутствовать (null) или отличаться от фвктических


### Формат ответа
```javascript
{
    "id": int, // id матча
    "host": bool, // Хозяева или гости
    "team": json, // Команда, как TeamDetail
    "goalkeepers": [ // Вратари
        {
            "id": int, // id игрока
            "name": str, // Имя кириллицей
            "name_en": str, // Имя латиницей
            "birthday": "YYYY-MM-DD", // ДР
            "role": int, // Амплуа (см. enum Role)
            "position": int|null, // Позиция (см. enum Position)
            "number": int|null, // Игровой номер
            "height": int|null, // Рост
            "weight": int|null, // Вес
            "photo": url|null, // Ссылка на фото
            "underage": bool, // Тэг "Underage"
            "goes_draft": bool, // Тэг "Draft"
            "viewed": bool, // Тэг "Не просмотрен" (инверсия)
            "bookmarked": bool, // Закладка
            "priority": int|null, // Приоритет
            "player_mark_draft": json, // Черновик доклада, если есть
            "player_mark_commit": json, // Опубликованный доклад, если есть
        },
        ...
    ],
    "field_players": [ // Полевые игроки
        {
            "id": int, // id игрока
            "name": str, // Имя кириллицей
            "name_en": str, // Имя латиницей
            "birthday": "YYYY-MM-DD", // ДР
            "role": int, // Амплуа (см. enum Role)
            "position": int|null, // Позиция (см. enum Position)
            "number": int|null, // Игровой номер
            "height": int|null, // Рост
            "weight": int|null, // Вес
            "photo": url|null, // Ссылка на фото
            "underage": bool, // Тэг "Underage"
            "goes_draft": bool, // Тэг "Draft"
            "viewed": bool, // Тэг "Не просмотрен" (инверсия)
            "bookmarked": bool, // Закладка
            "priority": int|null, // Приоритет
            "player_mark_draft": json, // Черновик доклада, если есть
            "player_mark_commit": json, // Опубликованный доклад, если есть
        },
        ...
    ]
}
```

# MatchReport

- Используется для создания, редактирования, просмотра отчётов о матче
- Этот функционал присутствует только у организаций и пользователей с подключенной опцией "Детальный отчёт о матчах" (id1)

## `GET` /api/mobile/matches/\<id\>/report/?user=

- Возвращает отчёт о матче целиком
- Если отчёт еще не создан, вернётся дефолтный отчет с пустыми строками комментариев и `null` вместо чисел

## Параметры запроса

- `user`:int - отчёт какого пользователя показывать (по умолчанию - свой)

## Формат ответа

```javascript
HTTP 200 OK
{
    "user": int // id автора
    "comment": str // Общий комментарий к матчу
    "published": bool // Опубликован или нет

    "preps_disabled": bool, // Поля "Подготовка" выключены да/нет 
    "preps_road": int|null, // Значение поля "Подготовка/Дорога"
    "preps_food": int|null, // Значение поля "Подготовка/Питание"
    "preps_training": int|null, // Значение поля "Подготовка/Тренировка"
    "preps_warmup": int|null, // Значение поля "Подготовка/Раскатка"
    "preps_road_comment": str, //  Комментарий к полю "Подготовка/Дорога"
    "preps_food_comment": str, //  Комментарий к полю "Подготовка/Питание"
    "preps_training_comment": str, //  Комментарий к полю "Подготовка/Тренировка"
    "preps_warmup_comment": str, //  Комментарий к полю "Подготовка/Раскатка"

    "p1_motivation": int|null, // Значение поля "1 период/Настрой на игру"
    "p1_teamwork": int|null, // Значение поля "1 период/Командное взаимодействие"
    "p1_blocking": int|null, // Значение поля "1 период/Блокировка бросков"
    "p1_competition": int|null, // Значение поля "1 период/Единоборства"
    "p1_losses": int|null, // Значение поля "1 период/Потери"
    "p1_motion": int|null, // Значение поля "1 период/Движение"
    "p1_coaching": int|null, // Значение поля "1 период/Работа тренерского штаба"
    "p1_motivation_comment": str, //  Комментарий к полю "1 период/Настрой на игру"
    "p1_teamwork_comment": str, //  Комментарий к полю "1 период/Командное взаимодействие"
    "p1_blocking_comment": str, //  Комментарий к полю "1 период/Блокировка бросков"
    "p1_competition_comment": str, //  Комментарий к полю "1 период/Единоборства"
    "p1_losses_comment": str, //  Комментарий к полю "1 период/Потери"
    "p1_motion_comment": str, //  Комментарий к полю "1 период/Движение"
    "p1_coaching_comment": str, //  Комментарий к полю "1 период/Работа тренерского штаба"

    "p2_motivation": int|null, // Значение поля "2 период/Настрой на игру"
    "p2_teamwork": int|null, // Значение поля "2 период/Командное взаимодействие"
    "p2_blocking": int|null, // Значение поля "2 период/Блокировка бросков"
    "p2_competition": int|null, // Значение поля "2 период/Единоборства"
    "p2_losses": int|null, // Значение поля "2 период/Потери"
    "p2_motion": int|null, // Значение поля "2 период/Движение"
    "p2_coaching": int|null, // Значение поля "2 период/Работа тренерского штаба"
    "p2_motivation_comment": str, //  Комментарий к полю "2 период/Настрой на игру"
    "p2_teamwork_comment": str, //  Комментарий к полю "2 период/Командное взаимодействие"
    "p2_blocking_comment": str, //  Комментарий к полю "2 период/Блокировка бросков"
    "p2_competition_comment": str, //  Комментарий к полю "2 период/Единоборства"
    "p2_losses_comment": str, //  Комментарий к полю "2 период/Потери"
    "p2_motion_comment": str, //  Комментарий к полю "2 период/Движение"
    "p2_coaching_comment": str, //  Комментарий к полю "2 период/Работа тренерского штаба"

    "p3_motivation": int|null, // Значение поля "3 период/Настрой на игру"
    "p3_teamwork": int|null, // Значение поля "3 период/Командное взаимодействие"
    "p3_blocking": int|null, // Значение поля "3 период/Блокировка бросков"
    "p3_competition": int|null, // Значение поля "3 период/Единоборства"
    "p3_losses": int|null, // Значение поля "3 период/Потери"
    "p3_motion": int|null, // Значение поля "3 период/Движение"
    "p3_coaching": int|null, // Значение поля "3 период/Работа тренерского штаба"
    "p3_motivation_comment": str, //  Комментарий к полю "3 период/Настрой на игру"
    "p3_teamwork_comment": str, //  Комментарий к полю "3 период/Командное взаимодействие"
    "p3_blocking_comment": str, //  Комментарий к полю "3 период/Блокировка бросков"
    "p3_competition_comment": str, //  Комментарий к полю "3 период/Единоборства"
    "p3_losses_comment": str, //  Комментарий к полю "3 период/Потери"
    "p3_motion_comment": str, //  Комментарий к полю "3 период/Движение"
    "p3_coaching_comment": str, //  Комментарий к полю "3 период/Работа тренерского штаба"

    "ot_disabled": int|null, // Поля овертайма выключены да/нет
    "ot_coaching": int|null, // Значение поля "Овертайм/Работа тренерского штаба"
    "ot_coaching_comment": str, //  Комментарий к полю "Овертайм/Работа тренерского штаба"

    // Последующие поля есть в БД, но сейчас не используются клиентом. Когда-то они были в интерфейсе,
    // было принято решение их убрать. Так как требования могут измениться в обратную сторону, решено их
    // оставить как есть, и скрыть виджеты, с которыми они связаны. 
    "ot_motivation": int|null, // Значение поля "Овертайм/Настрой на игру" 
    "ot_teamwork": int|null, // Значение поля "Овертайм/Командное взаимодействие" 
    "ot_blocking": int|null, // Значение поля "Овертайм/Блокировка бросков" 
    "ot_competition": int|null, // Значение поля "Овертайм/Единоборства" 
    "ot_losses": int|null, // Значение поля "Овертайм/Потери" 
    "ot_motion": int|null, // Значение поля "Овертайм/Движение" 
    "ot_motivation_comment": str, //  Комментарий к полю "Овертайм/Настрой на игру" 
    "ot_teamwork_comment": str, //  Комментарий к полю "Овертайм/Командное взаимодействие" 
    "ot_blocking_comment": str, //  Комментарий к полю "Овертайм/Блокировка бросков" 
    "ot_competition_comment": str, //  Комментарий к полю "Овертайм/Единоборства" 
    "ot_losses_comment": str, //  Комментарий к полю "Овертайм/Потери" 
    "ot_motion_comment": str, //  Комментарий к полю "Овертайм/Движение" 
}
```


## `PATCH` /api/mobile/matches/\<id\>/report/

- Задаёт значения нескольким параметрам отчета. Запрос на редактирование всегда будет уходить в черновик своего отчёта (разграничения по пользователям нет, т.к. чужое редактировать нельзя)
- Если отчёт не создан, он создастся автоматически
- Возвращает отчёт о матче целиком

## Формат запроса

В запросе можно передавать любое количество пар "ключ-значение" из приведённых выше. Например: 
```javascript
{
    "p1_motivation": 5, // Значение поля "1 период/Настрой на игру"
    "p1_motivation_comment": "Настрой на пятёрку", //  Комментарий к полю "1 период/Настрой на игру"
}
```

## Формат ответа

- Если всё хорошо - то же, что и выше при запросе `GET /api/mobile/matches/<id>/report/`
- Если что-то пошло не так - `HTTP 400 Bad Request`. В теле постараюсь объяснить, в чем именно проблема


## `POST` /api/mobile/matches/\<id\>/report/publish/

- Публикует **свой** доклад
- Если всё хорошо - то же, что и выше при запросе `GET /api/mobile/matches/<id>/report/`
- Если доклад уже опубликован - `HTTP 400 Bad Request`
- После публикации запрос `PATCH /api/mobile/matches/<id>/report/` будет возвращать `HTTP 400 Bad Request`


# Season List

- Используется для получения информации о нескольких сезонах сразу
- Лига [кодируется числом](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/general.md#enumerations).
- Тип сезона (например, плей-офф) [кодируется числом](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/general.md#enumerations).
- Поддерживаются параметры запроса:
  - `league`
  - `year`
  - `season_type`
  - `season_id`
  - `limit`
  - `offset`
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
    
## GET /api/mobile/seasons/[?league=&year=&season_type=&season_id=]
Формат ответа:
```javascript
{
    "count": int,
    "next": url,
    "previous": url,
    'results': [
      {
          'id': int,
          'season_id': int, // id сезона в системе КХЛ
          'league': int, // Лига
          'name': str, // Название
          'name_en': str, // Название (англ.)
          'year': str, // Год (для плей-офф - год начала предыдущего регулярного сезона)
          'season_type': str, // Тип сезона
      },
        ...
    ]
}
```


# Season Detail

- Используется для получения информации о сезоне

## GET /api/mobile/seasons/\<id\>/
Формат ответа:
```javascript
{
    'id': int,
    'season_id': int, // id сезона в системе КХЛ
    'league': int, // Лига
    'name': str, // Название
    'name_en': str, // Название (англ.)
    'year': str, // Год (для плей-офф - год начала предыдущего регулярного сезона)
    'season_type': str, // Тип сезона
}
```

# Team Detail

- Используется для получения информации о команде

## GET /api/mobile/teams/\<id\>/
Формат ответа:
```javascript
{
    'id': int, 
    'league': int, // Лига
    'name': str, // Название
    'name_en': str, // Название (англ.)
    'location': str, // Локация
    'location_en': str, // Локация (англ.)
    'logo': str, // Логотип
}
```

# Team List

- Используется для получения информации о нескольких командах сразу
- Лига [кодируется числом](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/general.md#enumerations).
- Поддерживаются параметры запроса:
  - `league`- вывести только команды определённой лиги
  - `limit`
  - `offset`
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
  
## GET /api/mobile/teams/[?league=]
Формат ответа:
```javascript
{
    "count": int,
    "next": url,
    "previous": url,
    'results': [
        {
            'id': int, 
            'league': int, // Лига
            'name': str, // Название
            'name_en': str, // Название (англ.)
            'location': str, // Локация
            'location_en': str, // Локация (англ.)
            'logo': str, // Логотип
        },
        ...
    ]
}
```

# Доклады по игрокам 

## Общая информация

- Набор эндпоинтов, отвечающих за создание, просмотр, изменение, удаление, публикацию **докладов**.
- Бизнес-логика описана [здесь](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md)
- Данные хранятся в 4 таблицах в зависимости от роли игрока и статуса (черновик/опубликованный доклад)
- В базе данных наложен `UNIQUE` на поля `[user, player, match]`. Т.е. у **пользователя** по **игроку** на **матче** может быть только один доклад.
- В базе данных наложен запрет на повторную публикацию черновиков докладов.

## GET /api/mobile/matches/\<match_id\>/marks/
- Возвращает все доклады, сделанные в матче с id `match_id`
- Использует [пагинацию](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/general.md#%D0%BF%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0%D1%86%D0%B8%D1%8F)

### Формат ответа
```javascript
{
    "count": int,
    "next": url,
    "previous": url,
    "results": [
        {
            "url": url, // Ссылка на доклад
            "author": str, // Имя автора
            "player": int, // id игрока
            "match": int, // id матча 
            "you_are_the_author": bool, // Текущий пользователь == автор?
            "opponent_club": str, // Название клуба-оппонента
            "score_for_the_game": int, // Оценка за игру, A | B | C | D , исп. Enum GameScore
            "potential": int, // Потенциал, 0...10
            "overall": str, // Общая оценка, "0.0" ... "10.0"
            "date": str, // Дата игры, ISO
            "comment": str, // Заметка
            "saved": str, // Дата-время сохранения, ISO  
            "published": str|null, // Дата-время публикации, ISO  
        },
        ...
    ]
}
```

## GET /api/mobile/fieldplayermark/\<id\>/ 
## GET /api/mobile/goalkeepermark/\<id\>/
## GET /api/mobile/fieldplayercommit/\<id\>/ 
## GET /api/mobile/goalkeepercommit/\<id\>/
- Возвращает доклад по id
- Ссылки брать из ответов на запросы из [Игрового листа](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/marks.md#get-apimobilematchesmatchidmarks) и [Профиля игрока](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/player_detail.md#get-apimobileplayersidmarks)

### Формат ответа
```javascript
{
  "url": url, // Ссылка на доклад
  "match": int, // id матча
  "player": int, // id игрока
  "author": str, // имя автора
  "created": str, // Дата-время создания, ISO  
  "saved": str, // Дата-время сохранения, ISO  
  "published": str|null, // Дата-время публикации, ISO. Если null - доклад является черновиком.  
  "comment": str, // Текстовый доклад/заметка
  "date": str, // Дата игры, ISO
  "opponent_club": str, // Название клуба оппонетов
  "video_url": url, // Ссылка на видео

  "score_for_the_game": int, // Оценка за игру, A | B | C | D , исп. Enum GameScore
  "potential": int, // Потенциал, 0...10
  "overall": str, // Общая оценка, "0.0" ... "10.0"

  // Далее параметры для полевых игроков (fieldplayer)
  "skating": int,
  "quickness": int,
  "top_speed": int,
  ...

  // ИЛИ для вратарей (goalkeeper)
  "skating": int,
  "tools": int,
  "catching_glove": int,
  ...
}
```
Полный набор параметров - в таблицах [для полевых игроков ](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%BD%D0%B0%D0%BF%D0%B0%D0%B4%D0%B0%D1%8E%D1%89%D0%B8%D1%85-%D0%B8-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2) и [для вратарей ](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%B2%D1%80%D0%B0%D1%82%D0%B0%D1%80%D0%B5%D0%B9)

## POST /api/mobile/fieldplayermark/
## POST /api/mobile/goalkeepermark/
- Создаёт черновик доклада
- Возвращает созданный черновик как в аналогичном GET-запросе

### Формат запроса
```javascript
{
  "match": int, // id матча
  "player": int, // id игрока
  "comment": str, // Текстовый доклад/заметка
  "date": str, // Дата игры, ISO
  "opponent_club": str, // Название клуба оппонетов
  "video_url": url, // Ссылка на видео

  "score_for_the_game": int, // Оценка за игру, A | B | C | D , исп. Enum GameScore
  "potential": int, // Потенциал, 0...10

  // Далее параметры для полевых игроков (fieldplayer)
  "skating": int,
  "quickness": int,
  "top_speed": int,
  ...

  // ИЛИ для вратарей (goalkeeper)
  "skating": int,
  "tools": int,
  "catching_glove": int,
  ...
}
```
Полный набор параметров - в таблицах [для полевых игроков ](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%BD%D0%B0%D0%BF%D0%B0%D0%B4%D0%B0%D1%8E%D1%89%D0%B8%D1%85-%D0%B8-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2) и [для вратарей ](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%B2%D1%80%D0%B0%D1%82%D0%B0%D1%80%D0%B5%D0%B9)

## PATCH /api/mobile/fieldplayermark/\<id\>/ 
## PATCH /api/mobile/goalkeepermark/\<id\>/ 
- Редактирует черновик доклада
- Все поля опциональны (например, `{'skating': 5}` - валидный запрос)
- Read-only поля: `url`, `author`, `created`, `saved`, `published`, `player`, `match`, `date`, `opponent_club`, `overall`.
- Возвращает отредактированный черновик как в аналогичном GET-запросе
- Можно редактировать только собственные доклады и доклады подчинённых

### Формат запроса
```javascript
{
  "comment": str, // Текстовый доклад/заметка
  "video_url": url, // Ссылка на видео
  "score_for_the_game": int, // Оценка за игру, A | B | C | D , исп. Enum GameScore
  "potential": int, // Потенциал, 0...10

  // Параметры для полевых игроков (fieldplayer)
  "skating": int,
  "quickness": int,
  "top_speed": int,
  ...

  // ИЛИ для вратарей (goalkeeper)
  "skating": int,
  "tools": int,
  "catching_glove": int,
  ...
}
```
Полный набор параметров - в таблицах [для полевых игроков ](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%BD%D0%B0%D0%BF%D0%B0%D0%B4%D0%B0%D1%8E%D1%89%D0%B8%D1%85-%D0%B8-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2) и [для вратарей ](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/marks.md#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B4%D0%BB%D1%8F-%D0%B2%D1%80%D0%B0%D1%82%D0%B0%D1%80%D0%B5%D0%B9)

## DELETE /api/mobile/fieldplayermark/\<id\>/ 
## DELETE /api/mobile/goalkeepermark/\<id\>/ 
- Удаляет черновик доклада
- Возвращает `HTTP 204 NO CONTENT`
- Можно удалять только собственные доклады и доклады подчинённых

## POST /api/mobile/fieldplayermark/\<id\>/publish/
## POST /api/mobile/goalkeepermark/\<id\>/publish/
- Создаёт окончательную (опубликованную) версию доклада
- Возвращает опубликованный доклад аналогично запросам **GET /api/mobile/fieldplayercommit/\<id\>/**
и **GET /api/mobile/goalkeepercommit/\<id\>/**
- Можно публиковать только собственные доклады

# Обновление от 21.10.2025 - API router

Для упрощения работы с API оценок добавлен роутер, автоматически перенаправляющий запросы на нужные эндпоинты, пользуясь тремя параметрами - `player_id`, `match_id`, `user_id` (последний определяется по токену авторизации). Амплуа игрока, статус и url доклада определяются автоматически. Поддерживаются только методы `GET` для получения информации и `PATCH` для её обновления. URL общий.

## GET   /api/mobile/playermark/match/<match_id>/player/<player_id>/
- Находит доклад текущего пользователя на указанном матче по указанному игроку.
- Если такого доклада нет - возвращает `HTTP 204 NO CONTENT`
- Если доклад есть в черновиках - возвращает черновик, как если бы он был запрошен по [ссылке](#get-apimobilefieldplayermarkid)
- Если доклад опубликован - возвращает доклад, как если бы он был запрошен по [ссылке](#get-apimobilefieldplayermarkid)

## PATCH /api/mobile/playermark/match/<match_id>/player/<player_id>/
- Обновляет доклад текущего пользователя на указанном матче по указанному игроку.
- Если такого доклада нет - предварительно создаёт его, после чего возвращает черновик, как если бы он был изменён по [ссылке](#patch-apimobilefieldplayermarkid)
- Если доклад уже опубликован - возвращает `HTTP 409 CONFLICT` с текстом "Невозможно изменить уже опубликованный доклад"
- Если доклад есть в черновиках - возвращает черновик, как если бы он был изменён по [ссылке](#patch-apimobilefieldplayermarkid)