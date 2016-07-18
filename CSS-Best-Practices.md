# Анимированное скрытие/показ

Задача: гладкий транзишен элемента из `display: none` в видимое состояние, с какой-либо сопутствующей анимацией. Обычный механизм `transition` в CSS не позволяет менять `display`, а к яваскрипту прибегать для этого не хочется. Вот как можно сделать это на чистом CSS, с помощью `animation`:

```css
@keyframes dialog-appear {
    0% { opacity: 0; }
    100% { opacity: 1; }
}

@keyframes dialog-disappear {
    0% { opacity: 1; }
    100% { opacity: 0; display: none; }
}

#my-dialog[visible]       { animation: dialog-appear 0.25s ease-in-out; }
#my-dialog:not([visible]) { animation: dialog-disappear 0.25s ease-in-out; animation-fill-mode: forwards; }
```

Фишка в том, что `animation-fill-mode: forwards` позволяет сохранить нам состояние `display: none` после завершения анимации, не прибегая к JavaScript для этого.

Мы также использовали две разных анимации вместо одной (запущенной в `reverse` режиме в одном из случаев) — потому что если использовать одну анимацию, то она не будет проигрываться заново при переключении атрибута `[visible]`. Поэтому сократить здесь не выйдет.