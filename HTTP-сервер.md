# Read first

1. [Компилятор прототипов](https://github.com/xpl/useless/wiki/$prototype)
2. [Компонентная модель](https://github.com/xpl/useless/wiki/$component)
3. [Подключаемые traits](https://github.com/xpl/useless/wiki/$trait)

# Приложение

Самое простое приложение выглядит так:

```javascript
require ('useless')

$singleton (Component, {

    $depends: [
        require ('useless/server/http')
    ],

    api: function () {
            return {
                '/': () => "Hello world"
            }
    }
})
```

Конструкция `$singleton` здесь это макрос для `App = $extends (Component, { ... }); new App ()`. То есть, определяется прототип и сразу же создается единственный его экземпляр.

# Роутер URLов

Место, в котором определяется, каким урлам какие методы соответствуют, называется `api`. Причина, по которой это метод, а не просто поле, заключается в том, чтобы вы могли обращаться к свойствам `this` при создании схемы. Компоненты в Useless по умолчанию биндят свои методы на `this`, поэтому ссылки на них можно передавать таким образом без дополнительных телодвижений:

```javascript
    api: function () {
            return {
                '/': this.frontPage } },

    frontPage: function () {
        ...
    }
```

Указание `GET` и `POST` обработчиков:

```javascript
    '/api/foo/bar': {
        get:  this.getFooBar,           
        post: this.setFooBar
    },
```

Древовидность:

```javascript
    'api': {
        'foo': {
            'bar': { ... }, // api/foo/bar
            'baz': { ... }  // api/foo/baz
        },
    },
    'api/foo/qux': { ... } // api/foo/qux
```

Параметры:

```javascript
    'static/:file': this.file ('./static')
```

# Инициализация

Допустим, нам надо выполнить какой-то код при запуске. Для этого мы можем добавить метод `init` (это конструктор любого компонента):

```javascript
    init: function () {
        log.ok ('Hello cruel world')
    }
```

В случае асинхронной инициализации, вы можете вернуть `Promise`:

```javascript
    init: function () {
        return Database.init ().then (...).then (...) // возвращает Promise
    }
```

# Traits

Одно из самых мощных инструментов фреймворка — [подключаемые traits](https://github.com/xpl/useless/wiki/$trait), позволяющие с легкостью разносить логику приложения по отдельным модулям. Сам HTTP сервер выполнен как подобный trait:

```javascript
    $depends: [
        require ('useless/server/http')
    ],
```

Вы можете добавлять свои traits подобным образом. Пример определения trait (файл `example_trait.js`):

```javascript
module.exports = $trait ({
    
    api: function () {
            return {
                '/example': () => "Shut up and take my money" } },

    beforeInit: function () {
                    log.i ('This calls before init()') },

    afterInit:  function () {
                    log.i ('This calls after init ()') }
})
```

Как вы можете видеть, каждый trait может определять свой кусочек схемы URLов и встраиваться в процедуру инициализации с помощью `beforeInit` и `afterInit`. Эти методы поддерживают асинхронность — вы можете возвращать из них `Promise`. Вызываются эти методы согласно порядку подключения traits, указанному в `$depends`:

```javascript
$depends: [
    require ('useless/server/http'), // его метод beforeInit вызовется первым
    require ('example_trait.js')     // его метод beforeInit вызовется вторым
]
```

Каждый trait может определять свой список зависимостей `$depends`:

```javascript
module.exports = $trait ({
    
    $depends: [...]
```

При компиляции финального прототипа граф зависимостей линеаризуется специальным алгоритмом в плоский вид.

> TODO: рассказать, как посмотреть отрендеренный плоский список traits (полезно для отладки)