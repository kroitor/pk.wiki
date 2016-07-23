# Прекурсор

Работая над переносом нашей кодовой базы с коллбеков на Promises, я заметил, что промисы интерфейсно очень похожи на [FRP](https://en.wikipedia.org/wiki/Functional_reactive_programming)-примитивы из [`stream.js`](https://github.com/xpl/useless/blob/master/base/dynamic/stream.js). К примеру, вот код, который у нас сейчас описывает предикат фильтров корзины, построенный с помощью примитива `_.observable`:

```javascript
this.predicate =
    _.observable.all (
        _.pluck (this.filters, 'predicate')).then (
            predicates => _.reduce (predicates, _.and)) // predicate1 && predicate2 && ...
```

Т.е. это функция-предикат, которая строится путем логического склеивания с помощью `_.and` всех предикатов из `this.filters`. Два важных замечания:

1. Функция `observable.all` здесь работает подобно [`Promise.all`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise/all) — принимает на вход массив observables, и выплевывает observable, в который приходит «разыменованный» массив значений.

2. Метод `.then` у observable также работает аналогично соответствующему методу [`then`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then) у Promise: принимает на вход [_transducer_](https://www.google.ru/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=transducer)-функцию, осуществляющую преобразование значения — и выплевывает observable, в который это преобразованное значение поступает.

Легко построить некоторую абстракцию, позволяющую делать `reduce`-операцию прямо над массивом observables:

```javascript
this.predicate = _.observable.reduce (
                     _.pluck (this.filters, 'predicate'), _.and)
```

Теперь этот код по виду совсем не отличается от классического императивно-функционального кода, но в отличие от него, вычисление здесь не «одноразовое» — этот код создает динамическую dataflow-цепочку, которая автоматически перевычисляется при изменениях. Измените любой исходный `predicate` из `this.filters` — и результат, сохраненный в `this.predicate`, будет перевычислен. Это значит, что нам больше не нужно думать о том, как оповещать зависимые части приложения об изменениях в зависимостях. Не нужно думать об обновлениях моделей, о перерисовывании интерфейса — вы просто описываете как и что у вас связано, получая «живые» модели данных и интерфейсы — обновляющиеся автоматически.

Когда я начал делать методы `_.observable.all` и `_.observable.reduce` то быстро заметил, что делаю что-то, что я уже делал. Библиотека [Promise+](https://github.com/xpl/useless/wiki/Promise) уже реализует именно такие алгоритмы и именно тем же образом. Различие лишь номинальное — в интерфейсе вызовов.

# Channel

Возникла идея обобщить концепцию Promise — реализовав некий примитив, обладающий обратно-совместимым с Promise интерфейсом и семантикой — но позволяющим динамически обновлять значение, проталкивая изменение по цепочке делегирования, образованной вызовами `.then`:

```javascript
a = new Channel ()
b = a.then (x => x + 1) // будет вычисляться при изменениях a

a.resolve (4); log (b.value) // выведет 5
a.resolve (7); log (b.value) // выведет 8
```

То есть, это не просто однократное «обещание», а непрерывный канал данных. При этом полностью поддерживается семантика обработки ошибок промисов (это то, чего не было в примитиве `_.observable`, упомянутом в начале): при выбросе исключений в transducer-функциях, они будут пробрасываться далее по цепочке, до `catch`.

Но самое главное, ради чего это затевается: поскольку Channel является надмножеством Promise в плане семантики и интерфейса, это позволяет реализовать универсальную стандартную библиотеку функциональных алгоритмов:

```javascript
this.predicate = __.reduce (_.pluck (this.filters, 'predicate'), _.and)
```

Алгоритм `__.reduce` здесь подобен `_.reduce` из андерскора, но оперирует не только обычными значениями, но и отложенными/динамическими (Promise/Channel).

# $channel

Подобно тому, как `_.observable` примитив был представлен на уровне компонентной модели как [`$observableProperty`](https://github.com/xpl/useless/wiki/%24component#observableproperty), **$channel** реализует подобное для каналов. Но несколько иначе.

## Прекурсор

Небольшой экскурс в то, как был реализован **$observableProperty**. Пример использования:

```javascript
PersonsList = $extends (Component, {
   numPersons: $observableProperty (666)
})
```

При этом конструкторе происходило условно следующее:

```javascript
this.numPersonsChange = _.observable (666)
_.defineProperty (this, 'numPersons', {
   get: () => this.numPersonsChange.value,
   set: x  => this.numPersonsChange.write (x) })
```

То есть, создавался экземпляр `_.observable` и дополнительное свойство-интерфейс к нему:

```javascript
m = new PersonsList ({ numPersons: 10 }) // инициализация из конструктора
m.numPersonsChange (x => ...)            // подписка на _.observable
m.numPersons = 8
```

Все это зарекомендовало себя далеко не с лучшей стороны...

Во-первых, из-за того, что инициализация `_.observable` происходила в конструкторе, пришлось ввести абстракцию [`Component`](https://github.com/xpl/useless/wiki/$component) — от которой уже наследовалось всё остальное. То есть, обычные прототипы не могли иметь **$observableProperty**.

Во-вторых, эта нотация, при которой экземпляр `_.observable` лежал в поле с названием numPersons**Change**, а numPersons представлял из себя интерфейс для доступа к непосредственному значению — на поверку оказалась неудобной. В силу инертности мышления, поначалу казалось, что к _numPersons_ на прикладном уровне будут обращаться чаще. Мозг все еще буксовал, будучи заперт в дуальности "свойство/change listener". Но на деле оказалось, что основной point-of-interest это именно _xxxChange_:

```javascript
this.predicateChange = _.observable.reduce (
                          _.pluck (this.filters, 'predicateChange'), _.and)
```

В FRP-мире, при наличии абстрактных FRP-алгоритмов, нас не столько интересует само unboxed-значение (_predicate_ в этой нотации), сколько его FRP-враппер (_predicateChange_ здесь). Это стало очевидно далеко не сразу — поскольку справедливо это лишь в том случае, если вся наша прикладная логика строится на подобных абстрактных алгоритмах — которые я стал реализовывать и внедрять лишь недавно. Теперь же лексическая избыточность наличия сразу двух свойств стала очевидна.

## Работа над ошибками

Новый механизм **$channel** учитывает эти ошибки. Он реализован с помощью относительно недавней фабрики макросов, позволяющей устанавливать кастомную обработку тегов в прототипах (чем-то похоже на декораторы из ES6):

```javascript
$prototype.macroTag ('channel', (def, value, name) => {

    var memberName = '_' + name
    var initialValue = $untag (value)

    def[name] = Tags.modify (value, () => $property ({

        get: function () {
                return this[memberName] ||
                      (this[memberName] = new Channel (initialValue)) },

        set: function (x) {
                this[name].resolve (x) }
    }))
})
```

Пример использования:

```javascript
Model = $prototype ({
            numPersons: $channel (666)
        })

View = $prototype ({
           label: $channel ()
       })
```

```javascript
var model = new Model ({ numPersons: 10 }),
    view  = new View ()

model.numPersons.value // 10
view.label.state       // 'pending'
```

Операция присваивания создает связь между каналами:

```javascript
view.label = model.numPersons.then (x => x + ' persons')

view.label.value // '10 persons'
```

Присваивание к константе обновляет значение, проталкивая его по цепочке зависимостей:

```javascript
model.numPersons = 11
    
view.label.value // '11 persons'
```

# Roadmap

В настоящий момент все это реализовано как proof-of-concept, исходный код и тесты можно посмотреть в [`Channel.js`](https://github.com/xpl/useless/blob/master/base/Channel.js).

В будущем это полностью заменит примитивы `_.observable` / `_.barrier` / `_.trigger`. В идеале хотелось бы полностью отказаться от абстракции Component, реализовав его функциональность с помощью макросов и $traits. Но чтобы это произошло, нужно решить ряд очень важных проблем:

1. Мало решить проблему динамического связывания кода, нужно решить проблему _развязывания_. То есть, предоставить механизмы unbinding. Это довольно нетривиальная задача, которая частично довольно неплохо была [решена](https://github.com/xpl/useless/wiki/$component#auto-unbinding-from-bound-streams) в Component — в частности, при уничтожении компонента его методы и свойства автоматически отвязывались от зависимостей и от зависимых. Это очень важная задача, если речь идет о построении динамичных пользовательских интерфейсов, с разного рода диалоговыми окнами и выпадающими меню. В случае абстракции Channel, это пока никак не решено.

2. Traits в компонентах сейчас позволяют [декларативно биндиться на потоки событий/данных](https://github.com/xpl/useless/wiki/$trait#pluggable-methods-with-component-traits). Необходимо реализовать подобное для **$channel** — при этом, если мы хотим отказаться от Component, не совсем ясно, как это можно сделать. Но работы в этом направлении ведутся :)

## Node++

В ближайшем будущем в библиотеке [Node+](https://github.com/kroitor/pk/wiki/%D0%A4%D1%80%D0%BE%D0%BD%D1%82%D0%B5%D0%BD%D0%B4) появится Channel-based API. Можно будет делать примерно следующие вещи:

```javascript
N.one ('h1 > count').$content = personsList.count.then (x => x + ' persons')
```

Или вот так:

```javascript
document.body.$toggleAttribute ('filtered', filters.predicate.then (x => x ? true : false))
```

Вместо этого:

```javascript
// filters.predicateChange (function (fn) {
//     document.body.toggleAttribute ('filtered', fn ? true : false) })
```

Смысл в том, чтобы сделать методы вроде `toggleAttribute` абстрактными от того, отложенное/динамическое значение мы в них передаем, или же обычное. Это позволит сделать прикладной код намного более естественным и близким к тому, как мы пишем его обычно, нивелируя разницу между «миром FRP» и «классическим миром».