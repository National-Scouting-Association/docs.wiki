# Player List

- Возвращает информацию о множестве игроков для отображения списком 
- Поддерживает пагинацию, фильтрацию, сортировку
- Использует метод `POST` вместо `GET`, т.к. сложные запросы неудобно кодировать в URL
- Использует [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)

## `POST` /api/mobile/players/

### Формат запроса 
```javascript
{
    'search_query': str, // Текст для поиска
    'order': str // Режим сортировки - один из:
        // 'priority',
        // '-priority' (default),
        // 'name',
        // '-name',
        // 'name_en',
        // '-name_en',
        // 'birthday',
        // '-birthday' 

    'query': {
        'birthday__gt': str, // ISO format date, >
        'birthday__gte': str, // ISO format date, >=
        'birthday__lt': str, // ISO format date, <
        'birthday__lte': str, // ISO format date, <=
        'height__gt': int // Рост, >
        'height__gte': int // Рост, >=
        'height__lt': int // Рост, <
        'height__lte': int // Рост, <=
        'weight__gt': int // Вес, >
        'weight__gte': int // Вес, >=
        'weight__lt': int // Вес, <
        'weight__lte': int // Вес, <=
        'leagues': [int] // Лиги см. Enum League
        'teams': [int], // id команд
        'match': int, // id матча
        'role': int, // Амплуа см. Enum Role
        'archetype': int, // Типаж см. Enum Archetype
        'priorities': [int], // Категории приоритета, см. Enum Priority
        'viewed': bool, // Просмотрен или нет
        'bookmarked': bool, // В закладках или нет
        'underage': bool, // Категория "Underage"
        'goes_draft': bool, // Игроки на драфт текущего сезона
        'goes_draft_later': bool, // Игроки на драфт следующих сезонов
        'has_marks': bool, // Наличие оценок
        'has_marks_or_priority': bool, // Наличие оценок или приоритета 
        'marks_period': int, // Период оценок, см. Enum MarksPeriod
        'has_contacts': bool, // Наличие контактов
        'stats_subquery': {
            // Фильтрация по статистике
            'query': {}, // Тело запроса, см. ниже
            'seasons': [int], // id сезонов, по которым смотреть статистику
            'leagues': [int], // лиги, по которым смотреть статистику, см. Enum League
        }

        // Эти параметры более не используются и оставлены для совместимости
        // Используйте `leagues`, чтобы запросить игроков нескольких лиг
        'league': int, // Лига см. Enum League
        'in_mhl': bool, // Играет в МХЛ
        'in_khl': bool, // Играет в КХЛ
        'in_vhl': bool, // Играет в ВХЛ
        'in_nmhl': bool, // Играет в НМХЛ
        'in_jhr': bool, // Играет в ДЮС ФХР
        'in_ahl': bool, // Играет в AHL
        'in_nhl': bool, // Играет в NHL
    }
}
```
Все поля внутри `query` соответствуют элементам интерфейса в модале "Фильтры" и **опциональны**. По умолчанию, если фильтры не установлены, выборка пуста (`'query': {}`). Включение пользователем фильтров добавляет параметры в `query`, например, при выборе амплуа "Нападающий" в модале "Фильтры", выборка будет содержать один параметр `role`: `'query': {'role': 1}`.

Поля внутри `stats_subquery_constructor` **обязательны** (само поле `stats_subquery_constructor` опционально).


#### Тело подзапроса фильтрации по статистике

Тело подзапроса состоит из одной или нескольких пар "ключ-значение", где ключ имеет вид `<параметр><двойное подчёркивание><оператор>`. Например, `'games__lt'` или `'goals__gte'`. Параметры и операторы могут быть любыми из списков:

#### Операторы фильтрации по статистике
- `lt` - строго меньше
- `lte` - меньше или равно
- `gte` - больше или равно
- `gt` - строго больше

#### Параметры
| Параметр | Тип | Сокращение | Расшифровка |
|----------|-----|------------|-------------|
| `'games'` | int | И | количество проведенных игр |
| `'goals'` | int | Ш | заброшенные шайбы
| `'assists'` | int | А | передачи
| `'points'` | int | О | очки
| `'plusminus'` | int | `+/-` |  плюс/минус
| `'plus'` | int | `+` |  плюс
| `'minus'` | int | `-` |  минус
| `'penalty'` | int | Штр |  штрафное время
| `'equality_goals'` | int | ШР |  шайбы, заброшенные в равенстве
| `'power_play_goals'` | int | ШБ | шайбы, заброшенные в большинстве
| `'shorthanded_goals'` | int | ШМ | шайбы, заброшенные в меньшинстве
| `'overtime_goals'` | int | ШО |  шайбы, заброшенные в овертайме
| `'game_winning_goals'` | int | ШП | победные шайбы
| `'shootout_deciding_shots'` | int | РБ | решающие буллиты
| `'shots_on_goal'` | int | БВ |  броски по воротам
| `'shots_on_goal_percentage'` | int | %БВ | процент реализованных бросков
| `'avg_shots_per_game'` | float | БВ/И | среднее количество бросков по воротам за игру
| `'face_offs'` | int | Вбр |  вбрасывания
| `'face_offs_won'` | int | ВВбр | выигранные вбрасывания
| `'face_offs_won_percentage'` | int | %Вбр | процент выигранных вбрасываний
| `'avg_time_on_ice_seconds'` | int | ВП/И | среднее время на площадке за игру, с
| `'avg_shifts_per_game'` | float | См/И | среднее количество смен за игру
| `'hits'` | int | СПр | силовые приемы
| `'blocked_shots'` | int | БлБ | блокированные броски
| `'foul_against'` | int | ФоП | фолы против игрока
| `'takeaway'` | int | ОТБ | отборы шайбы
| `'wins'` | int | В | выигрыши
| `'losses'` | int | П | проигрыши
| `'shootouts'` | int | ИБ | игры с буллитными сериями
| `'goals_allowed'` | int | ПШ |  пропущено шайб
| `'saves'` | int | ОБ |  отраженные броски
| `'saves_percentage'` | int | %ОБ | процент отраженных бросков
| `'goal_against_avg'` | float | КН | коэффициент надежности вратаря
| `'shutouts'` | int | И"0" | "сухие игры"
| `'time_on_ice_seconds'` | int | ВП | время на площадке, с
| `'time_to_score_seconds'` | int | ВННО | время на набор очка, с
| `'team_goals_all'` | int | ГК | голы команды
| `'team_goals_scored'` | float | %ПДК | полезность для команды
| `'goalkeeper_load'` | int | %Н | нагрузка на вратаря

### Пример подзапроса
![image](https://github.com/National-Scouting-Association/scouting-mobile/assets/92844006/516e9f74-444b-4598-b6b3-9f2160cc1192)

```javascript
    'stats_subquery': {
        'leagues': [1, 4, 5], // МХЛ | НМХЛ | ДЮС ФХР
        'seasons': [1219, 1217, 102023], // id регулярных чемпионатов МХЛ, НМХЛ, игры ДЮС ФХР
        'query': {
            'games__lt': 10,
            'goals__gte': 5
        },
    }
```

### Формат ответа
- `HTTP 200 OK` и JSON со списком игроков, если всё хорошо
```javascript
{
    "count": int,
    "next": url,
    "previous": url,
    'results': [
        {
            'id': int, // id игрока в нашей системе
            'name': str, // Фамилия Имя
            'name_en': str, // Surname Name
            'birthday': str, // Дата рождения, ISO
            'role': int, // Амплуа см. Enum Role
            'position': int, // Позиция см. Enum Position
            'number': int, // Игровой номер
            'height': int, // Рост
            'weight': int, // Вес
            'team_mhl': {}, //  команда МХЛ, см. TeamDetail
            'team_khl': {}, //  команда КХЛ, см. TeamDetail
            'team_vhl': {}, //  команда ВХЛ, см. TeamDetail
            'team_nmhl': {}, //  команда НМХЛ, см. TeamDetail
            'team_jhr': {}, // спортшкола ФХР, см. TeamDetail
            'archetype': str // Типаж
            'photo': str, // Фото игрока
            'underage': bool, // Категория "Underage"
            'goes_draft': bool, // Категория "Draft"
            'viewed': bool, // Просмотрен/не просмотрен
            'bookmarked': bool, // Наличие закладки
            'priority': int, // Приоритет
            'avg_mark': decimal str, // Средняя оценка (если есть)
        },
    ...
    ]
}

```
- `HTTP 401 UNAUTHORIZED`, если не был отправлен токен авторизации
- `HTTP 400 BAD REQUEST`, если запрос составлен неправильно


# Player Detail

- Используется для получения информации об игроке
- Используется для добавления в избранное
- Используется для установки приоритета
- Используется для добавления личной заметки
- Приоритет, амплуа, позиция, хват [кодируются числами](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/general.md#enumerations).

## `GET` /api/mobile/players/\<id\>/
### Формат ответа

- `HTTP 200 OK` и JSON, если всё хорошо
```javascript
{
    'id': int, // id игрока в нашей системе
    'league_id': int, // id игрока в системе КХЛ
    'name': str, // Фамилия Имя
    'name_en': str, // Surname Name
    'birthday': str, // Дата рождения, ISO
    'role': int, // Амплуа см. Enum Role
    'archetype': str // Типаж
    'position': int, // Позиция см. Enum Position
    'number': int, // Игровой номер
    'height': int, // Рост
    'weight': int, // Вес
    'grip': int, // Хват см. Enum Grip
    'leagues': [int], // Лиги, в которых играет, см. League
    'teams': [{},{},...], // команды игрока списком, см. TeamDetail
    'photo': str, // Фото игрока
    'drafted': str, // Данные о драфте
    'underage': bool, // Категория "Underage"
    'goes_draft': bool, // Категория "Draft"
    'viewed': bool, // Просмотрен/не просмотрен
    'view_date': str, // Дата просмотра, ISO
    'bookmarked': bool, // Наличие закладки
    'priority': int, // Приоритет 
    'comment': str, // Личная заметка
    'avg_mark': decimal str, // Средняя оценка (если есть)
    'questionnaire': [ // Анкета (набор вопросов с ответами)
        {
            'q': str, // Вопрос
            'a': str  // Ответ
        },
        ...
        ],
    'contacts': {
        'phone': str,
        'email': str,
        // данные агента
        'agent_name': str,
        'agent_org': str,
        'agent_phone': str,
        'agent_email': str,
    }
    // Эти параметры более не используются и оставлены для совместимости
    // Используйте `teams`, чтобы получить все команды одним списком, в том же порядке
    'team_mhl': {}, //  команда МХЛ, см. TeamDetail
    'team_khl': {}, //  команда КХЛ, см. TeamDetail
    'team_vhl': {}, //  команда ВХЛ, см. TeamDetail
    'team_nmhl': {}, //  команда НМХЛ, см. TeamDetail
    'team_jhr': {}, // спортшкола ФХР, см. TeamDetail
    'team_ahl': {}, //  команда AHL, см. TeamDetail
    'team_nhl': {}, //  команда NHL, см. TeamDetail
    // Используйте `leagues`, чтобы получить все лиги одним списком
    'in_mhl': bool, // Играет в МХЛ
    'in_khl': bool, // Играет в КХЛ
    'in_vhl': bool, // Играет в ВХЛ
    'in_nmhl': bool, // Играет в НМХЛ
    'in_jhr': bool, // Играет в ДЮС ФХР
    'in_ahl': bool, // Играет в AHL
    'in_nhl': bool, // Играет в NHL
    //
}
```
- `HTTP 401 UNAUTHORIZED`, если не был отправлен токен авторизации

## `POST` /api/mobile/players/\<id\>/

### Формат запроса
```javascript
{
    'bookmarked': int, // Наличие закладки
    'priority': int, // Приоритет 
    'comment': str // Личная заметка
}
```

## `PATCH` /api/mobile/players/\<id\>/
- Аналогично `POST`, но все параметры опциональны. Можно использовать не перезаписывая все три параметра при запросе.

### Формат запроса
```javascript
{
    'bookmarked': int, // Наличие закладки
    'priority': int, // Приоритет 
    'comment': str // Личная заметка
}
```

### Формат ответа
- `HTTP 202 ACCEPTED`, если всё хорошо
- `HTTP 401 UNAUTHORIZED`, если не был отправлен токен авторизации
- `HTTP 400 BAD REQUEST`, если запрос составлен неправильно

## `GET` /api/mobile/players/\<id\>/marks/
- Страница "Оценки/Доклады" профиля игрока
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
  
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

## `GET` /api/mobile/players/\<id\>/marks/recent/
- Страница "Оценки/Последние оценки" профиля игрока
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
- По умолчанию выдаёт 3 последних оценки
  
### Формат ответа
```javascript
{
    "count": int,
    "next": url,
    "previous": url,
    "results": [
        {
            "url": url, // Ссылка на объект (по id не получится, т.к. доклады хранятся в нескольких таблицах
            "author": str, // Имя автора
            "you_are_the_author": bool, // Текущий пользователь == автор?
            "date": str, // Дата игры, ISO
            "opponent_club": str, // Название клуба-оппонента
            "score_for_the_game": int|null, // Оценка за игру, A | B | C | D , исп. Enum GameScore
            "potential": int|null, // Потенциал, 0...10
            "skating": int|null, // Катание, 0...10
            "skill": int|null, // Руки, 0...10, НЕ для вратарей (Player.Role!=3)
            "shot": int|null, // Бросок, 0...10, НЕ для вратарей (Player.Role!=3)
            "character": int|null, // Характер, 0...10
            "hockey_sense": int|null, // Игровое чутьё, 0...10
            "physical_abilities": int|null, // Физические данные, 0...10
            "tools": int|null // Инструментарий, 0...10, ТОЛЬКО для вратарей (Player.Role==3)
        },
        ...
    ]
}
```

## `GET` /api/mobile/players/\<id\>/marks/average/
- Страница "Оценки/Средние оценки" профиля игрока

### Формат ответа
```javascript
[
    {
        "author": str, // Имя автора
        "you_are_the_author": bool, // Текущий пользователь == автор?
        "score_for_the_game": float, // Оценка за игру, A | B | C | D , исп. Enum GameScore
        "potential": float, // Потенциал
        "skating": float, // Катание, 0...10
        "skill": float, // Руки, 0...10, НЕ для вратарей (Player.Role!=3)
        "shot": float, // Бросок, 0...10, НЕ для вратарей (Player.Role!=3)
        "character": float, // Характер, 0...10
        "hockey_sense": float, // Игровое чутьё, 0...10
        "physical_abilities": float, // Физические данные, 0...10
        "tools": float, // Инструментарий, 0...10, ТОЛЬКО для вратарей (Player.Role==3)
    },
    ...
]
```


## `GET` /api/mobile/players/\<id\>/marks/average/charts/
- Графики для страницы "Оценки/Средние оценки" профиля игрока
- Все графики показывают одни и те же данные, отличаются только выделением
- По умолчанию должен отображаться нулевой график
- При наведении на имя автора должен отображаться соответствующий ему график
- Font-family не указана, по идее должна наследоваться из контекста. Посмотрим, как будет работать, будет нужно - укажем.

### Формат ответа
```javascript
[
    {
        "author": str, // Имя выделенного автора (по умолчанию - null)
        "chart": str // График в формате SVG
    },
    ...
]
```

### Пример изображения
#### По умолчанию
![try_starplot](https://github.com/user-attachments/assets/dc9d3f39-e260-4ec1-99b9-5b92a047c3d5)

#### Выделение
![try_starplot](https://github.com/user-attachments/assets/8ed9f58d-1bf9-48dd-a77b-6383c9496c83)

# Player Contacts

- Используется для создания/получения/изменения контактов игрока
- Тип контакта [кодируется числом в enum PlayerContactType](https://github.com/National-Scouting-Association/scouting-mobile/blob/main/docs/api/general.md#enumerations). Названия типов есть в комментариях к enum.
- Изменять можно только контакты, введённые текущим пользователем

## `GET` /api/mobile/players/\<player_id\>/contacts/

- Запрашивает все доступные контакты игрока

### Формат ответа

- `HTTP 200 OK` и JSON, если всё хорошо
```javascript
{
    "count": int,
    "next": url,
    "previous": url,
    "results": [
      {
        "id": int, 
        "player": int, // id игрока
        "contact_type": PlayerContactType, 
        "name": str,
        "description": str,
        "phone": str,
        "email": str,
        "user": int, // id пользователя
        "provided_by": str // Фамилия Имя пользователя
      },
      ...
    ]
}
```

## `POST` /api/mobile/players/\<player_id\>/contacts/

- Добавляет новый контакт игроку

### Формат запроса
```javascript
{
    "contact_type": PlayerContactType, 
    "name": str,
    "description": str,
    "phone": str,
    "email": str,
}
```

### Формат ответа

- `HTTP 200 OK` и JSON, если всё хорошо
```javascript
{
    "id": int, 
    "player": int, // id игрока
    "contact_type": PlayerContactType, 
    "name": str,
    "description": str,
    "phone": str,
    "email": str,
    "user": int, // id пользователя
    "provided_by": str // Фамилия Имя пользователя
}
```


## `PATCH` /api/mobile/players/\<player_id\>/contacts/\<contact_id\>/

- Обновляет существующий контакт игрока. Все поля запроса опциональны, рекомендуется отправлять только изменённые поля.

### Формат запроса
```javascript
{
    "contact_type": PlayerContactType, 
    "name": str,
    "description": str,
    "phone": str,
    "email": str
}
```

### Формат ответа

- `HTTP 200 OK` и JSON, если всё хорошо
```javascript
{
    "id": int, 
    "player": int, // id игрока
    "contact_type": PlayerContactType,
    "name": str,
    "description": str,
    "phone": str,
    "email": str,
    "user": int, // id пользователя
    "provided_by": str // Фамилия Имя пользователя
}
```

# Player Bulk Update

Набор API, позволяющих установить какой-либо атрибут сразу большому количеству игроков.

## `POST` /api/mobile/players/bulk/bookmark/
Добавить/убрать закладку нескольким игрокам сразу (для работы с базой игроков)
### Формат запроса
```javascript
{
    'ids': [int], // id игроков
    'value': bool // значение закладки, есть/нет
}
```

### Формат ответа
- `HTTP 202 ACCEPTED`, если всё хорошо
- `HTTP 401 UNAUTHORIZED`, если не был отправлен токен авторизации
- `HTTP 400 BAD REQUEST`, если запрос составлен неправильно

  
## `POST` /api/mobile/players/bulk/priority/
Установить приоритет нескольким игрокам сразу (для работы с базой игроков)
### Формат запроса
```javascript
{
    'ids': [int], // id игроков
    'value': int|null // значение приоритета, см. Enum Priority. Снять приоритет - выставить в null
}
```

### Формат ответа
- `HTTP 202 ACCEPTED`, если всё хорошо
- `HTTP 401 UNAUTHORIZED`, если не был отправлен токен авторизации
- `HTTP 400 BAD REQUEST`, если запрос составлен неправильно

  
## `POST` /api/mobile/players/bulk/view/
Установить дату просмотра нескольким игрокам сразу (для работы с игровым листом)
### Формат запроса
```javascript
{
    'ids': [int], // id игроков
    'value': YYYY-MM-DD // Дата просмотра
}
```

### Формат ответа
- `HTTP 202 ACCEPTED`, если всё хорошо
- `HTTP 401 UNAUTHORIZED`, если не был отправлен токен авторизации
- `HTTP 400 BAD REQUEST`, если запрос составлен неправильно

# Player Stats

- Используется для получения статистики игрока
- Поддерживаются параметры запроса:
  - `league`- вывести только статистику по определённой лиге
  - `limit`
  - `offset`
- Используется [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination)
- Статистика собирается с нескольких источников и приводится к общему виду. Многие параметры могут отсутствовать (null), это нормально.

## GET /api/mobile/players/\<id\>/stats/?league=
Формат ответа:
```javascript
    "count": int,
    "next": url,
    "previous": url,
    "results": [
        {
            "league": int, // Лига
            "season": int, // id сезона
            "tournament_name": str|null, // Название турнира
            "goalkeeper": bool, // Является ли игрок вратарём - от этого зависит, какие поля показывать.
            "games": int|null, // И, игры
            "wins": int|null, // В, выигранные игры
            "losses": int|null, // П, проигранные игры
            "goals": int|null, // Ш, заброшенные шайбы
            "assists": int|null, // А, передачи
            "points": int|null, // О, очки
            "plusminus": int|null, // +/-
            "plus": int|null, // +
            "minus": int|null, // -
            "penalty": int|null, // Штр, штрафное время
            "equality_goals": int|null, // ШР, шайбы в равенстве
            "power_play_goals": int|null, // ШБ, шайбы в большинстве
            "shorthanded_goals": int|null, // ШМ, шайбы в меньшинстве
            "overtime_goals": int|null, // ШО, шайбы в овертайме
            "game_winning_goals": int|null, // ШП, победные шайбы
            "shootout_deciding_shots": int|null, // РБ, решайющие буллиты
            "shots_on_goal": int|null, // БВ, броски по воротам
            "shots_on_goal_percentage": decimal str|null, // %БВ, процент реализованных бросков
            "avg_shots_per_game": decimal str|null, // БВ/И, бросков по воротам за игру
            "face_offs": int|null, // Вбр, выбрасывания
            "face_offs_won": int|null, // ВВбр, выигранные выбрасывания
            "face_offs_won_percentage": decimal str|null, // %Вбр, процент выигранных вбрасываний
            "avg_shifts_per_game": decimal str|null, // См/И, смен за игру
            "hits": int|null, // СПр, силовые приемы
            "blocked_shots": int|null, // БлБ, блокированные броски
            "foul_against": int|null, // ФоП, фоллы против игрока
            "takeaway": int|null, // ОТБ, отборы шайбы
            "shootouts": int|null, // ИБ, игры с буллитными сериями
            "goals_allowed": int|null, // ПШ, пропущено шайб
            "saves": int|null, // ОБ, отраженные броски
            "saves_percentage": decimal str|null, // %ОБ, процент отраженных бросков
            "goal_against_avg": decimal str|null, // КН, коэффициент надежности вратаря
            "shutouts": int|null,  // И"0", сухие игры
            "time_to_score": "MMMM:SS"|null, // ВННО, время на набор очка
            "time_on_ice": "MMMM:SS"|null, // ВП, время на площадке
            "avg_time_on_ice": "MMMM:SS"|null, // ВП/И, время на площадке за игру
            "goalkeeper_load": decimal str|null, // %Н, нагрузка на вратаря
            "team_goals_all": int|null, // ГК, голы команды
            "team_goals_scored": decimal str|null, // %ПДК, полезность для команды
        },
        ...
    ]
}
```

## Отображение в интерфейсе
### Статистика вратарей МХЛ, НМХЛ, КХЛ, ВХЛ, AHL, NHL

Колонки: 
```
[
    "season", // {season.year}/{season.year + 1} {season.name}
    "games",
    "wins",
    "losses",
    "shootouts",
    "shots_on_goal",
    "goals_allowed",
    "saves",
    "saves_percentage",
    "goal_against_avg",
    "goals",
    "assists",
    "shutouts",
    "penalty",
    "time_on_ice",
    "goalkeeper_load",
]
```
![image](https://github.com/National-Scouting-Association/scouting-mobile/assets/92844006/b5bef852-ea8e-4bb8-93bd-53e7845af0d0)

### Статистика нападающих и защитников МХЛ, НМХЛ, КХЛ, ВХЛ, AHL, NHL

Колонки: 
```
[
    "season", // {season.year}/{season.year + 1} {season.name}
    "games",
    "goals",
    "assists",
    "points",
    "plusminus",
    "penalty",
    "shots_on_goal",
    "avg_shots_per_game",
    "face_offs",
    "face_offs_won_percentage",
    "avg_time_on_ice",
    "hits",
    "blocked_shots",
    "time_to_score",
    "team_goals_scored",
]
```
![image](https://github.com/National-Scouting-Association/scouting-mobile/assets/92844006/446af495-368a-406f-9ca5-51c882f8a95b)

### Статистика детей/юношей ДЮС ФХР

ДЮС ФХР не публикует отдельной статистики по вратарям. Сам набор параметров тоже отличается - здесь нет регулярных чемпионатов и плей-офф, статистика приводится по турнирам.

Колонки: 
```
[
    "season", // {season.year}/{season.year + 1} {season.name}
    "tournament_name",
    "games",
    "goals",
    "assists",
    "points",
    "plus",
    "minus",
    "plusminus",
    "penalty",
    "goals_per_game",
    "points_per_game",
    "penalty_per_game",
]
```
![image](https://github.com/National-Scouting-Association/scouting-mobile/assets/92844006/ee5ffdd7-7af2-40c4-a5f5-c92b9e54e9dc)


