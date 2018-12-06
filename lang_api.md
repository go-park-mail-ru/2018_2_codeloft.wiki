# Запрос на смену языка
`backend.codeloft.ru/user/updateLang` method: **POST**

Получает:

```json
{
 "lang": "en" // (en, ru)
}
```

При удачной смене возвращает json c user`ом.

# Cкрипт для добавления переводов

Запуск `node update_langs.js <username> <password>`

Информация берется из `src/static/text/text.json` в репозитории фронтэнда

Формат данных:

```json
{
"имя блока" : {
"en": "In English",
"ru": "На русском"
},
"след блок" : {
"en": "In English",
"ru": "На русском"
}
```

Если уже существует запись для такого блока, значение изменится на новое.