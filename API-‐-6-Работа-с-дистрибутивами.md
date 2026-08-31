# Введение
API в этом разделе предназначены для автоматизированного обмена дистрибутивами программы в версиях для платформ Windows, Android, MacOS. Скрипт-сборщик отправляет собранный файл (exe, apk, dmg) на сервер с указанием версии. Загруженный файл регистрируется в БД и загружается на S3. API сортирует полученные сборки по версии по убыванию и по запросу возвращает актуальную сборку, либо их список.

## Доступы

### Не требуют авторизации
- Скачивание самого файла дистрибутива. Ссылка содержит случайный 64-битный токен, так что не зная точную ссылку, получить файл не получится.
- Получение мета-информации о последней сборке и ссылки для скачивания. Это делает возможным автоматические обновления без авторизации.

### Требуют прав администратора (is_staff)
- Просмотр информации о всех известных версиях дистрибутива
- Создание новой версии дистрибутива с загрузкой файла
- Обновление данных о существующей версии дистрибутива

# Дистрибутивы Android

## Получить сборку
``` GET /api/distrib/apk/recent/```

``` GET /api/distrib/apk/<version>/```

Ответ:
```javascript
{
    "id": int,
    "file": "/hockeyscoutpro-distrib/apk/1b4d8b8b16500afc5aa6e8f5064ea60fa6986c3954c8b811de4422c53a2f2280/hockeyscoutpro1.0.0000.apk",
    "created": ISOdatetime,
    "md5": str,
    "version": str,
    "name": "HockeyScout Pro",
    "description": str,
    "changelog": str,
    "releaseType": int
}
```
[Пример в Postman](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-587fe50e-0471-48c3-9864-e816b1b2facd?action=share&creator=36242720)

## Загрузить сборку

Для загрузки сборки нужно отправить `POST /api/distrib/apk/` с `Content-Type: multipart/form-data`. 
Поля формы:
- `version:text` - версия сборки. Уникальная строка. Осторожно с форматированием, API сортирует лексикографически.
- `file:file` - собранный файл
- `description:text` - краткое описание сборки (не обязательно)
- `changelog:text` - краткое описание изменений (не обязательно)
- `releaseType:text` - тип релиза - Default(1), Bugfix(2), FeaturePreview(3). Не обязательно, по умолчанию 1. Предполагается, что обновления Default и Bugfix поставляются всем, а FeaturePreview - только тем, кто учавствует в разработке приложения. 

Ответ аналогичен GET-запросу.
[Пример в Postman](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-608b889d-42db-4f13-93cc-a368e371b2fc?action=share&creator=36242720)

### Curl
```
VERSION=`git describe --tags --abbrev=0`
curl -X POST "https://hockeyscout.pro/api/distrib/apk/" -H "Accept: application/json" -H "Authorization: Token $AUTH_TOKEN" -F "version=$VERSION" -F "file=@app_release.apk"

```

## Обновить существующую сборку
``` 
PATCH /api/distrib/apk/<version>/
{
    "name": "HockeyScout Pro",
    "description": str,
    "changelog": str,
    "releaseType": int,
    "active": bool
}
```
Все поля опциональны. Ответ аналогичен GET-запросу.
[Пример в Postman](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-778baa26-08cb-4a84-b965-9de7419fcb7e?action=share&creator=36242720)

## Изъять проблемную сборку
``` 
PATCH /api/distrib/apk/<version>/
{
    "active": false
}
```

[Пример в Postman](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-13288246-7ec7-4799-a8de-0a88640be05f?action=share&creator=36242720)

## Восстановить сборку
``` 
PATCH /api/distrib/apk/<version>/
{
    "active": true
}
```

## Просмотреть существующие сборки
``` GET /api/distrib/apk/```

Ответ аналогичен запросу одной сборки, но с пагинацией `LimitOffset`. Сборки расставляются лексикографически по `version` в порядке убывания. Первая в списке - сборка по ссылке `/api/distrib/apk/recent/`

[Пример в Postman](https://hockeyscout-pro-mobile.postman.co/workspace/HockeyScout-Pro-Mobile-Workspa~8d5d49cf-be25-4709-b69b-671340096091/request/36242720-0a33e0cd-a776-4c1b-adbe-1db64b188677?action=share&creator=36242720)


# Дистрибутивы Windows и MacOS
Все работает аналогично, с тем отличием, что для Windows нужно заменить во всех ссылках `/apk/` на `/exe/`, а для MacOS - на `/dmg/` и `/dmg_x86`.