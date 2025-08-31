# Расписание команд

В этом модуле обрабатываются:
- блоки расписания команд ("Команда" / Имя команды / "Расписание")
- активности внутри блоков
- профили активностей
- дерево направленностей активностей
- схемы активностей

## Схема данных
![alt](https://github.com/National-Scouting-Association/docs/blob/main/images/team_schedule.svg)

## Создание блока занятий
Блок занятий создаётся одним запросом, при этом одновременно создаются контейнер Workout и его содержимое - множество объектов упражнений (Activity). 

**Запрос**
```javascript
POST /api/team_schedule/
{
  "team": int, // id команды
  "date": str, // dd.mm.YYYY, дата
  "time": str, // HH:MM, время
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "activities": [ // упражнения
    {
      "order": int, // порядок в контейнере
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
  "team": int, // id команды
  "date": str, // dd.mm.YYYY, дата
  "time": str, // HH:MM, время
  "activity_type": ActivityType, // enum, 1 - ОФП, 2 - Лёд
  "activities": [ // упражнения
    {
      "id": int, 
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
