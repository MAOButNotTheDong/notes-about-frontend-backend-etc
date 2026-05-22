# HTML

## Содержание

- [Отличие window.pageYOffset от window.scrollY](#отличие-windowpageyoffset-от-windowscrolly)
- [`window.pageYOffset`](#windowpageyoffset)
- [`window.scrollY`](#windowscrolly)
- [Как вычислить что пользователь долистал до конца](#как-вычислить-что-пользователь-долистал-до-конца)

## WEB API

### Отличие window.pageYOffset от window.scrollY

Коротко: **сейчас — никакого практического отличия** 🙂

### `window.pageYOffset`

- Появился **раньше** (исторически).
- Возвращает количество пикселей, на которое документ прокручен **по вертикали**.
- Был стандартным способом до появления `scrollY`.

### `window.scrollY`

- Более **новое и логичное** имя.
- Делает **то же самое** — возвращает вертикальный скролл в пикселях.
- Является частью современного стандарта.

Важно

Во всех современных браузерах:

```jsx
window.scrollY === window.pageYOffset// true
```

Они **полностью эквивалентны**.

Что использовать сегодня?

👉 **`window.scrollY`**

Потому что:

- короче
- читаемее
- соответствует `scrollX`
- считается актуальным API

Когда может иметь значение?

- Только при поддержке **очень старых браузеров** (например, IE ≤ 8).

В таких случаях раньше писали:

```jsx
const scrollTop =window.scrollY ||window.pageYOffset;
```

Но в 2026 году это уже не нужно.

**Итог:**

`scrollY` — современное имя

`pageYOffset` — устаревшее, но всё ещё работает

Функциональной разницы нет

### Как вычислить что пользователь долистал до конца

Классическая формула

```jsx
if (window.scrollY + window.innerHeight >= document.documentElement.scrollHeight /*-- 1-2px */) {
  console.log('Долистал до конца');
}

// Из-за округлений и zoom лучше делать небольшой допуск в 1-2px
  const scrollTop = window.scrollY;
  const windowHeight = window.innerHeight;
  const documentHeight = document.documentElement.scrollHeight;

  if (scrollTop + windowHeight >= documentHeight - 2) { // <= -2 px 
    console.log('Пользователь долистал до конца');
  }
```
