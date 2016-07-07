Маленький пример из жизни, иллюстрирующий «на пальцах» о чем эти три буквы MVC. Задача — реализовать контрол, представляющий из себя группу `button`. Каждая кнопка может быть в активном состоянии, при клике состояние «перещелкивается» вкл/выкл. Множество состояний проецируется в массив `value`. Параметр `multi` регулирует, можем ли мы выбрать только одно состояние, или сразу несколько.

Первый блин комом:

```javascript
SwitchFilter = $component ({

    $depends: [Filter],

    content: function () {
                return N ('btn-group', this.buttons = _.map (this.values, this.$ (function (v, k) {
                    return N ('button', k)
                                .attr ({ 'data': k })
                                .touched (this.buttonTouched) }))) },

    value: $observableProperty (),

    buttonTouched: function (e) {

        if (!this.multi) {
            this.buttons.each (function (btn) {
                if (btn !== e.target) {
                    btn.removeAttribute ('active') } }) }

        e.target.toggleAttribute ('active')

        this.value = _.filter2 (this.buttons, function (btn) {
                            return btn.hasAttribute ('active') &&
                                   btn.getAttribute ('data') }) },
})
```

Проблема с этим кодом в том, что мы храним состояние прямо в DOM, тогда как `value` лишь производное от него. Это не даёт нам возможности менять `value` извне, а также сильно усложняет «бизнес-логику» контрола — поскольку нам вместо простого массива значений и нативных операторов JavaScript приходится работать с методами DOM вроде `hasAttribute`, `getAttribute`, `removeAttribute` и `toggleAttribute`.

Давайте сделаем так, что первичное состояние будет храниться именно в `value` (доступном и на чтение и на запись), а состояние DOM будет лишь производным от него — то есть, вывернем наш первоначальный «блин» наизнанку.

Добавим дефолтный листенер к свойству `value`, который будет приводить состояние DOM в соответствие с ним:

```javascript
    value: $observableProperty (function (items) {
                var index = _.index (items || [])
                    this.buttons.each (function (btn) {
                        btn.toggleAttribute ('active', btn.getAttribute ('data') in index) }) }),
```

Перепишем обработчик `buttonTouched` так, чтобы он воздействовал на `value`, а не на DOM:

```javascript
    buttonTouched: function (e) {

        var item = e.target.getAttribute ('data')
        var items = this.value || []

        this.value = _.filter (
                        items.contains (item) ?
                            items.without (item) :
                            items.concat (item),
                        this.multi ?
                            _.constant (true) :
                            _.equals (item)) },
```

Как видите, кода стало не сильно больше — но теперь мы можем менять `value` извне, и нам для этого не надо трогать DOM, поскольку мы уже написали это преобразование один раз. К примеру, добавим метод `reset`, сбрасывающий состояние контрола:

```javascript
    reset: function () { this.value = [] }
```

В самом первом варианте, нам пришлось бы в этом методе не только сбрасывать `value`, но еще и сбрасывать DOM-атрибуты `active` у кнопок — все потому, что мы не отделили мух от котлет изначально, и наша модель (состояние `value`) не была отделена от представления (DOM).

Собственно, это и есть MVC, который есть просто частный случай общего принципа _separation of concerns_. Как видите, здесь нет никаких отдельных классов Model, View и Controller — в них нет необходимости — но сам принцип остается все тем же. Роль модели выполняет массив завернутый в `$observableProperty`, роль представления — DOM элементы, роль контроллера — два вышеописанных метода, синхронизирующие модель и представление. Чем выше уровень абстракции языка/библиотеки — тем меньше этот паттерн «виден» на прикладном уровне, сводясь к элементарным базовым операциям, вроде присваивания или вызова метода.
