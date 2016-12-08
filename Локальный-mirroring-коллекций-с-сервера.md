Как сделать так, чтобы локально у вас было то же самое в MongoDB коллекциях, что и на сервере:

1. Добавить в локальный `config.json` следующие параметры:

```json
                   "developer":    true,
        "mirrorProductionData":    true,
  "mirrorProductionServerName":   "pk.management",
       "mirrorProductionEmail":   "<email>",
    "mirrorProductionPassword":   "<password>"                                                                                    
```

2. Проверить, есть ли соответствующий флаг у интересующих вас коллекций в `collections.js`, например:

```
    news: {
        names: ['новость', 'новости', 'новостей', 'новость'],
        mirrorProductionData: true,
```

Теперь при каждом запуске локального сервера, содержимое `news` будет копироваться с продакшен сервера (через ендпойнт `/api/news`). Включайте это только при необходимости, чтобы не замедлять (и без того небыстрый) запуск локального сервера.