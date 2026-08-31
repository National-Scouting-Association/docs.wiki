## Канал оперативных обновлений по Webscokets

### Подключение
- Подключиться к вебсокету можно по URL `wss://hockeyscout.pro/ws/mobile/`. Канал публичный. Ничего отправлять не нужно.
- Каждые ~10 минут имеет смысл переподключаться, т.к. вебсокеты могут незаметно терять соединение. 

### Общая схема для всех моделей:
```javascript
{
  "model": str, // название модели
  "token": str, // хэш для отслеживания уникальность данных - служебное
  "key": str, // ключ для кэширования - служебное
  "ttl": int, // время жизни в секундах - служебное
  "fields": {
    ...
    "downloaded": "YYYY-MM-DDTHH:MM:SS.sss"  // Актуальность
  }
}
```

### Схема для модели "Матч"
```javascript
{
  "model": "mobile.match",
  ...
  "fields": {
    "id": int, // id матча
    "time": "HH:MM", // Время матча (может неожиданно поменяться!)
    "date": "YYYY-MM-DD", // Дата матча (может неожиданно поменяться!)
    "location": str, // Локация
    "score": str, // Счет одной строкой
    "host_team_score": int, // Счет хозяев
    "guest_team_score": int, // Счет гостей
    "score_overtime": bool, // В овертайме, да/нет
    "score_penalty": bool, // По буллитам, да/нет
    "host_team_ready": bool, // Составы хозяев готовы
    "guest_team_ready": bool, // Составы гостей готовы
    "downloaded": "YYYY-MM-DDTHH:MM:SS.sss" // Актуальность
  }
}
```

### Схема для модели "Событие матча" ("Шайба")
```javascript
{
  "model": "mobile.match_event",
  ...
  "fields": {
    "id": int, // id события
    'event_type': int, // Тип события (1 = Шайба)
    'match': int, // id матча
    'player1': int, // id основного игрока (для шайбы - кто забил)
    'player2': int|null, // id второстепенного игрока (для шайбы - кто пропустил)
    'host': bool, // Команда (true - хозяева, false - гости)
    'time': str, // Время события в формате ISO timedelta, например, "P0DT00H29M05S" - 29:05
    'description': str, // Текст события как в источнике (для дебага)
  }
}
```


### Схема для модели "Статистика матча"
```javascript
{
  "model": "mobile.match_stats",
  ...
  "fields": {
      'id': int // id объекта статов
      'match': int // id матча
      'host': bool, // Команда (true - хозяева, false - гости)
      'period': int, // Период (см. enum MatchPeriod, цифры 1-3 совпадают с номерами периодов, 0 - общая, 4 - овертайм)
      'goals': int, // Ш
      'shots_on_goal': int, // БВ
      'face_offs': int, // ВБр
      'face_offs_won':  int, // ВВБр
      'hits':  int, // СПр
      'blocked_shots':  int, // БлБ
      'penalty':  int, // Штр
      'takeaways':  int, // Отб
      'pass_interceptions':  int, // перехваты, не исп.
      'losses':  int, // потери, не исп.
  }
}
```



### Проверка
Попробовать подключиться к каналу можно через браузер. На примере Chrome:
- Открываем в адресной строке `about:blank` (важно, иначе получим ошибку Content Security Policy)
- Нажимаем F12, переходим в консоль
- Подключаемся к каналу и вешаем EventHandler на получение пакета и разрыв соединения
```javascript
ws = new WebSocket("wss://hockeyscout.pro/ws/mobile/");
ws.onmessage = (event) => {event.data.text().then((x)=>console.log(x))};
ws.onclose = (event) => {console.log("Disconnected")};
```
- Ждем. Через короткое время к нам должны начать приходить пакеты:
![image](https://github.com/user-attachments/assets/2a3fcba0-bde5-4e0d-ae9d-d881baebd71c)