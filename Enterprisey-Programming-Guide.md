# `node_modules/enterprisey`

Как можно догадаться по названию, это что-то типа фреймворка для энтерпрайз-приложений. По сути — переиспользуемая middleware-прослойка между высокоуровневым прикладным кодом (бизнес-логика PK) и низкоуровневым HTTP API, про который вам стоит сначала почитать тут:

## Сначала почитайте

1. **[Вкратце о Promises, Androgene.js и новом сервере](https://github.com/kroitor/pk/wiki/%D0%92%D0%BA%D1%80%D0%B0%D1%82%D1%86%D0%B5-%D0%BE-Promises,-Androgene.js-%D0%B8-%D0%BD%D0%BE%D0%B2%D0%BE%D0%BC-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B5)**

2. **[Useless HTTP Server Reference](https://github.com/kroitor/pk/wiki/HTTP-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80)** (incomplete)

## Зачем

Формально это отделено от PK с целью возможности переиспользования в других наших проектах — если таковые появятся. Но реализовано как приватный node модуль — мы не публикуем его в NPM из базовых соображений секьюрности (security through obscurity, ага). Выигрыша от опенсорс-публикации здесь не будет: в текущем состоянии никто кроме нас не станет этот модуль использовать — а значит, и баги в нём находить/исправлять тоже. Поскольку в нём сосредоточены критически важные для безопасности вещи (DAL, auth, пермишены) — не хотелось бы лишний раз светить наши дырки, дыры и дырищи всем подряд, коли никакого компенсирующего профита от этого нет.

# Что, где

* Некоторый common-код (`base/Format.js`, `base/DAL.js`), разделяемый между фронтом и бэком

* `server/base/db.js`: обертка над Mongo, трансформирующая его коллбечный API в промисы

* `server/auth.js`: авторизация, идентификация, базовое разграничение прав доступа (админ/неадмин)

* `server/entity.js`: высокоуровневая абстракция для доступа к БД

* `server/counters.js`: абстракция для работы с именованными счётчиками

* `server/history.js`: журналирование для операций `entity.js` (история изменений)

* `server/tests.js`: расширенная функциональность юнит-тестов модулей сервера (менеджмент тестовых fixtures для БД)

* Collection API (`client/base`): фронт-енд либа для журналируемого доступа к коллекциям c realtime-синхронизацией изменений 

* `client/`: библиотека виртуализируемых (способных отображать неограниченное кол-во данных без пагинации) UI компонентов, бесшовно работающих с Collection API: `TableView`, `TileView`, `Popover`, `FormDialog`, `RangeControl`, `ContextMenu`. Из этих штук непосредственно собирается end-user админка, а также некоторые клиентские интерфейсы: личный кабинет для моделей, управление проектами для заказчиков. Упор идет на максимальную универсальность и автоматическую конфигурируемость из схемы данных — в идеале, чтобы админка полностью генерировалась из `collections.js` (схемы коллекций).

Далее речь пойдет подробнее про конкретные подсистемы. Досконально выписывать весь имеющийся API я не буду — код довольно читабельный (если знать куда смотреть), его можно юзать как референс. Но для понимания общей картины расскажу про наиболее ключевые вещи — дальше уже сами.

# Чайнинг для чайников

Почти весь функционал бэкенда реализован как chainable-методы, которые можно «врезать» в обработчики запросов, пример:

```javascript
      'lists/:id': [
          this.requireAdmin,
          this.findEntityById.$ ('lists'), // $ — удобный алиас для _.partial
          list => this.template ('list.html', { list: list })
      ]
```

Эта конструкция эквивалентна следующей:

```javascript
    'lists/:id': () =>
         this.requireAdmin ().then (() =>
            this.findEntityById ('lists').then (list =>
               this.template ('list.html', { list: list })
            )
         )
```

Подробнее про этот механизм можно почитать в [гайде по HTTP серверу](https://github.com/kroitor/pk/wiki/HTTP-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80). Там описаны все грязные подробности обработки исключений, возврата значений и их интерпретации, а также про псевдо-глобальные переменные `$http` или `$env`, для доступа к контексту запроса.

# Авторизация, идентификация, права доступа

## $env.who

Текущий пользователь. Берётся из коллекции `users`. Может быть `undefined` — это значит, что пользователь не был определён. Такое может быть если:

1. Пользователь не залогинен
2. При этом ранее в цепочке было выполнено `resolveUser` или `requireXXX` — о которых речь пойдёт ниже.

```javascript
    if ($env.who) { sendMail ($env.who.email, "thanks for registration!") }
```

## this.resolveUser

```javascript
   'some/thing': [this.resolveUser, who => ...]
```

Читает куки и ищет подходящего пользователя в БД (в коллекции `users`), записывая результат в случае успеха в псевдо-глобальную переменную `$env.who` — а также возвращая его как результат промиса. Этот результат также автоматом передается в качестве параметра следующего обработчика цепочки.

Если пользователя найти не удалось, возвращает `undefined` — но никаких ошибок при этом не выбрасывается. Если же вам нужно выбрасывать ошибку при неудаче (явно требуя логина) — см. следующую группу методов...

## this.requireUser<br/>this.requireAdmin<br/>this.requireDeveloper

```javascript
   'needs/login':    [this.requireUser,      who => ...],
   'admin/only':     [this.requireAdmin,     who => ...],
   'developer/only': [this.requireDeveloper, who => ...],
```

Зачатки системы permissions. Однажды мы сделаем гибкую систему разграничения прав доступа, с конфигурируемыми из админки наборами permissions для разных действий — но пока что у нас просто три хардкоженные градации: 

1. **this.requireUser**. То же самое что `resolveUser` — только вместо `undefined`, выбрасывает исключение `$http.NotFoundError` в случае, если пользователя не удалось определить. Подходит как модификатор для API, имеющих смысл лишь в контексте залогиненного пользователя — чтобы не писать проверки вручную.

2. **this.requireAdmin**. Ещё более специфичный вариант — требует, чтобы пользователь был админом (`$env.who.isAdmin`). Используйте как модификатор для API, доступных только админам.

3. **this.requireDeveloper**. Самый строгий модификатор — требует, чтобы пользователь был разработчиком системы (`$env.who.isAdmin && $env.who.isDeveloper`). Используйте для ограничения опасных API от случайного доступа обычных админов. К слову, все ныне созданные админы являются разработчиками — других пока не завезли... но это только на первых порах. 

## this.isAdmin<br/>this.isDeveloper

Удобный шорткат вместо `if ($env.who && $env.who.isAdmin) { ... }`. Недостаточно просто проверить `if ($env.who.isAdmin) { ... }` — переменная `$env.who` может быть не определена, и тогда ваша проверка обломается — вылетит эксепшен. Помните об этом — и пользуйтесь `this.isAdmin` для краткости, по возможности.

```javascript
    if (this.isAdmin) { ... }
```

## this.doLogin<br/>this.doLogout

Доступно «из коробки» в качестве следующих публичных HTTP API:

```javascript
    'api/login':  { post: [this.receiveJSON, this.doLogin] },
    'api/logout': { post:                    this.doLogout } }

```

Но можно вызывать и непосредственно:

```javascript
    this.doLogin ({ email: 'foo', password: '12345' })
        .then (who => ...)
        .catch (e => /* ошибка логина */)
```
```javascript
    this.doLogout ()
```

## this.asServerHerself

Выполняет запрос от имени сервера. Вряд ли в прикладном коде вам это когда-либо понадобится — разве что для каких-нибудь одноразовых миграций/fixtures. Константа `this.serverHerself` должна быть определена в прикладном коде.

```javascript
   'some/thing': [this.asServerHerself, who => ...] // делает $env.who = this.serverHerself
```

# Работа с коллекциями (бэкенд)

## this.config.db

```javascript
{     "name":     "pk",
      "host":     "localhost",
      "port":      27017,
   // "username": "admin", // опционально
   // "password": "123456"
},
```

Конфигурация подключения к MongoDB. Можно определять как через `config.json` (если у вас подключен трейт `useless/server/config`), так и через `$defaults: { config: { db: { ... } } }`.

## $global.Collections

```javascript
   $global.Collections = { ... }
```

Глобальная константа, содержащая схему коллекций, где описаны типы данных и их взаимосвязи, права доступа к различным частям данных, а также разнообразные метаданные, из которых генерируется поведение и внешний вид пользовательских интерфейсов. Вы должны определить её в прикладном коде.

По поводу формата напишу чуть позже, это отдельная объемная тема...

## _$collection_

Мета-тег, позволяющий локально в серверных traits определять кусочки глобального объекта `Collections`:

```javascript
//  server/counters.js trait

    counters: $collection ({

        names: ['счетчик', 'счетчика', 'счетчиков', 'счетчик'],
        nonPublic: true,
        supressRemoting: true,
        fields: {
            n: { name: 'значение', type: 'number' }
        }
    })
```

## this.collectionAPI

Генерирует CRUD API для заданной коллекции. Пример:

```javascript
    'api/news': this.collectionAPI ('news')
```

Сгенерирует следующие ендпойнты (по умолчанию доступные только для админов):

```javascript
    'api/news':              { get: /* read (all) */,   post: /* create */ },
    'api/news/:id':          { get: /* read */,         post: /* update */ },
    'api/news/:id/delete':   {                          post: /* delete */ },
    'api/news/query/@query': { get: /* custom query */, post: /* custom query */ }
```

В **create** и **update** обработчики должен приходить JSON вида `{ changes: { ... } }`. Параметр `changes` будет передан в соответствующие CRUD-методы ([`newEntity`](https://github.com/kroitor/pk/wiki/Enterprisey-Programming-Guide#thisnewentity) / [`updateEntity`](https://github.com/kroitor/pk/wiki/Enterprisey-Programming-Guide#thisupdateentity)), результат выполнения которых будет возвращён _as is_.

### Переопределение обработчиков:

```javascript
    'api/news': this.collectionAPI ('news', {
                   сreate: ...,
                   read: ...,
                   readAll: ...,
                   update: ...,
                   del: ...,
                   query: ...
                })
```

### Встраивание в цепочку обработчиков

```javascript
    'api/news': this.collectionAPI ('news', {
                   beforeCreate: ..., created: ...,
                   beforeUpdate: ..., updated: ...,
                   beforeDelete: ..., deleted: ...
                })
```

## this.allEntities

Возвращает все элементы коллекции:

```javascript
   this.allEntities ('news')
        .then (news => ...)
        .catch (e => ...)
```
```javascript
   'api/news': this.allEntities.$ ('news')
```

## this.findEntityById

Поиск элемента в коллекции по id:

```javascript
    this.findEntityById ('user', 'd41d8cd98f00b204e9800998ecf8427e')
        .then (user => ...)
        .catch (e => /* пользователь не найден */)
```

Если последний параметр `id` не указан, то он будет взят из `$env.id`, что делает возможным использование этого метода в качестве цепочечного обработчика, без явного протаскивания параметра. Это свойство справедливо также и для многих других описанных далее методов. Пример:

```javascript
    'api/news/:id':       this.findEntityById.$ ('news')
//  'api/news/:id': id => this.findEntityById   ('news', id /* или $env.id */)
```


## this.findEntity

Поиск элемента в коллекции по заданному критерию. Это либо Mongo-запрос (передаётся _as is_)...

```javascript
    this.findEntity ('news', { created: { $gt: Date.yesterday () } })
        .then (article => ...)
        .catch (e => /* новость не найдена */)
```

...либо строгий матчинг по значению некого параметра из `$env`, например:

```javascript
    'usersByEmail/:email': this.findEntity ('user', 'email')
```

## this.updateEntity

Редактирует существующий элемент в коллекции, выбрасывая исключение, если элемент с указанным `id` не существует:

```javascript
    this.updateEntity ('news', { title: 'Good news everyone!' }, 'd41d8cd98f00b204e9800998ecf8427e')
        .then (result => /* удача */)
        .catch (e => /* какая-то ошибка */)
```
```javascript
   'api/news/:id/edit': { post: [this.receiveJSON, this.updateEntity.$ ('news')] } // неявная передача id
```

Возвращает следующую структуру (она одинакова для всех CRUD-методов):

```javascript
    entity:    /* обновлённый элемент коллекции, со всеми полями */
    changes:   /* изменившиеся по факту поля */
    was:       /* предыдущие значения полей */

    created:   /* дата создания */
    modified:  /* дата последнего изменения */

    target:    /* id коллекции */
    who:       /* текущий пользователь */
    whoName:   /* имя текущего пользователя */
    what:      /* тип действия (add/update/delete) */
    which:     /* id элемента коллекции */
    whichName: /* текстовое описание элемента */
        
    supressHistoryWrite: /* флаг, подавляющий обновление истории на клиенте */
```

Важное замечание: `changes` здесь это **не то**, что было изначально передано в `modifyEntity`, а то, что получилось **после** разнообразных проверок и устранения избыточности. К примеру, если какого-то пользователя звали «Вася», а затем вы вызвали `modifyEntity` с параметром `{ name: 'Вася' }` — т.е. имя по факту не должно измениться — то в итоговый `changes` свойство `name` не попадёт. К тому же эта процедура может дописывать к Васе что-то ещё помимо того, что вы явно указали — например, установить дату последнего изменения. Всё это попадёт в итоговый `changes`.


## this.newEntity

Создаёт новый элемент в коллекции. Возвращает [то же, что и `updateEntity`](https://github.com/kroitor/pk/wiki/Enterprisey-Programming-Guide#thisupdateentity).

```javascript
    this.newEntity ('news', { title: 'Good news everyone!', date: Date.now () })
        .then (result => /* удача */)
        .catch (e => /* какая-то ошибка */)
```
```javascript
   'api/news/create': { post: [this.receiveJSON, this.newEntity.$ ('news')] } // неявная передача id
```

## this.deleteEntity

Удаляет элемент с заданным `id` из коллекции, выбрасывая исключение, если такой элемент найти не удалось.  Возвращает [то же, что и `updateEntity`](https://github.com/kroitor/pk/wiki/Enterprisey-Programming-Guide#thisupdateentity).

```javascript
    this.deleteEntity ('news', 'd41d8cd98f00b204e9800998ecf8427e')
        .then (result => /* удача */)
        .catch (e => /* какая-то ошибка */)
```
```javascript
   'api/news/:id/delete': { post: this.deleteEntity.$ ('news') } // неявная передача id
```

## Тонкая настройка журналирования

Модуль `server/history.js` добавляет некоторую специфику CRUD-методам, описанным выше. В частности, через `$env` можно передавать следующие булёвы параметры, конфигурирующие тонкую механику подсистемы журналирования:

```javascript
    $env = {
        supressHistoryWrite:   /* подавляет запись в историю */
        supressPeerNotify:     /* подавляет рассылку записи через WebSocket */
        supressMarkAsModified: /* подавляет обновление даты последнего изменения */
        when:                  /* для задания даты изменения «задним числом» */
    }

    this.updateEntity (...)
```

В случае HTTP-вызова, эти параметры можно передавать рядом с `changes` в JSON-структуре:

```javascript
    JSONAPI.post ('news/d41d8cd98f00b204e9800998ecf8427e', {
        what: {
            changes: {
                title: 'New title',
            },
            supressHistoryWrite: true,
            supressPeerNotify: true,
            when: Date.yesterday ()
        }
    })
```

Эта функциональность доступна только админам, и нужна в довольно редких и специфичных случаях — надеюсь, вам это никогда не понадобится.

# this.counters._&lt;counterName&gt;_

Удобный API для работы с системной коллекцией `counters` (см. `server/counters.js` за определением). Обращение к несуществующему счетчику создаёт его, установив значение в 0 — это работает благодаря новому **JavaScript Proxy API**, позволяющему перехватывать обращения к свойствам.

Инкремент:

```javascript
    this.counters.registrationsCount.increment ().then (value => ...)
```

Получение значения:

```javascript
    this.counters.registrationsCount.value ().then (value => ...)
```

Установка значения:

```javascript
    this.counters.registrationsCount.setValue (0).then (value => ...)
```

# this.db

Довольно часто нужно работать с базой напрямую, в обход журналируемого CRUD (описанного в предыдущем разделе). У нас MongoDB подключается через прослойку (`server/base/db.js`), которая занимается инициализацией коллекций из схемы, в полуавтоматическом режиме конвертируя махровый коллбечный API монги в промисы....

## Promises troubleshooting

...в полуавтоматическом — означает, что полностью автоматичеки оттранслировать API не удалось, для каких-то методов пришлось написать код вручную. Поэтому не ожидайте что все методы монги будут работать «из коробки». Гарантированно работает лишь то, что используется — поэтому перед тем как использовать какой-то API монги, проверяйте с помощью поиска по файлам, как именно его нужно вызывать в новой промисовой ипостаси. И если упоминаний в кодовой базе нет — есть вероятность что метод не заработает как надо, и вам придется посидеть с отладчиком, добавив соответствующую трансляцию в метод `this.db.initCollection` (в особенности это касается монговского объекта «курсор» — для него оттранслированы только методы `toArray`, `limit`, `skip` и `count`, а если вам нужно что-то ещё — нужно добавить соответствующую трансляцию в метод `this.db.promisifyCursor`).

## this.db._&lt;collectionName&gt;_

Примеры:

```javascript
    updateNewsArticleAndReturnUpdatedOne () {

        return this.db.news.findOneAndUpdate (
                          { _id: 'd41d8cd98f00b204e9800998ecf8427e' },
                          { title: 'New title!' },
                          { upsert: false, returnOriginal: false })

                       .then (result => result && result.value)
    }
```
```javascript
    numUsersWithEmail (email) {
        return this.db.users.find ({ email: email })
                            .count ()
                            .then (count => ...)
    }
```

## this.db.objectId (id)

Довольно часто бывает такое, что нужно передать в Mongo айди того или иного объекта в коллекции. Но вот беда — часто этот айди имеет строковое представление (типа `'d41d8cd98f00b204e9800998ecf8427e'`), но методы монги хотят чтобы это был именно инстанс `mongo.ObjectID`, хранящий айдишник в виде бинарного BSON. Поэтому потребовался такой враппер для коэрции айдишников. Принимает строку или `ObjectID`, возвращает `ObjectID`: 

```javascript
    _id: this.db.objectId (stringOrBSON) // coerces to mongo.ObjectID instance
```

Рекомендую запихивать также везде, где вы не знаете (и не хотите знать) — строку вам передают или что-то ещё. Чтобы не проводить потом бессонные ночи за отладчиком, пытаясь понять, хули этой монге не нравится — не ждите от неё человеко-понятных сообщений об ошибке. Будет что-то типа «объект не найден», и гадай потом — действительно он там не найден, или ему просто не нравится формат id.

## this.db.drop

Стирает всю базу (кроме коллекций, помеченных флагом `survivesDrop`), приводя её в первозданный вид:

```javascript
    this.db.drop ()
           .then (() => log.red ('ALL GONE'))
```

## _&lt;collection&gt;_.survivesDrop

Задаётся в схеме данных. Если такой флаг есть, то `this.db.drop` не трогает эту коллекцию.

## _&lt;collection&gt;_.mirrorProductionData

Если этот флаг есть, то содержимое коллекции удалённо копируется с продакшен сервера при инициализации. Таким образом можно на девелоперской машине получать актуальные боевые данные в автоматическом режиме. Чтобы это заработало, нужно добавить в локальный `config.json` следующие параметры:

```json
                   "developer":    true,
        "mirrorProductionData":    true, // можно поставить false, если mirroring больше не нужен
  "mirrorProductionServerName":   "pk.management",
       "mirrorProductionEmail":   "<email>",
    "mirrorProductionPassword":   "<password>"                                                      
```

Включайте это только при необходимости, чтобы не замедлять (и без того небыстрый) запуск локального сервера.