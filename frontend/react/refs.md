# Рефы и DOM

## Содержание

- [1) React 19+: передавать `ref` как обычный проп](#1-react-19-передавать-ref-как-обычный-проп)
- [2) Универсально (для React 18 и ниже): свой проп вместо `ref`](#2-универсально-для-react-18-и-ниже-свой-проп-вместо-ref)

Зачем нужны `ref` в React

## 1. 📌 Управление фокусом

```jsx
const inputRef = useRef(null);

useEffect(() => {
  inputRef.current.focus();
}, []);

return <input ref={inputRef} />;
```

Используется для:

- автофокуса
- перевода фокуса при ошибке
- доступности (a11y)

## 2. 📏 Измерение DOM-элементов

Например:

- вычисление размеров
- позиционирование tooltip / dropdown
- анимации

```jsx
const divRef = useRef(null);

const handleClick = () => {
  console.log(divRef.current.offsetHeight);
};

return <div ref={divRef}>Контент</div>;
```

## 3. 🎮 Управление медиа или canvas

```jsx
const videoRef = useRef(null);

const play = () => {
  videoRef.current.play();
};

return <video ref={videoRef} src="video.mp4" />;
```

## 4. 🚫 Избежать лишних перерендеров

`useRef` хранит значение, **которое не вызывает перерендер**:

```jsx
const renderCount = useRef(0);
renderCount.current += 1;
```

Используется для:

- таймеров
- предыдущих значений
- счётчиков
- флагов

## 5. 🔌 Интеграция со сторонними библиотеками

Например:

- D3
- Three.js
- Chart.js
- jQuery (в старых проектах)

```jsx
useEffect(() => {
  externalLib.init(ref.current);
}, []);
```

## Когда НЕ стоит использовать `ref`

❌ Для управления логикой UI, которую можно выразить через `state`

❌ Для передачи данных между компонентами

❌ Как замену `props` или `state`

> Если задачу можно решить через state — почти всегда это лучше, чем ref.

## Рефы и DOM в React: что важно понять

**`ref`** — это "ссылка" на:

- **DOM-узел** (например, `input`, `div`), или
- **императивный API компонента** (если компонент его специально "экспортирует").

В функциональных компонентах чаще всего используется `useRef()`.

Как ref попадает на DOM-элемент

Когда вы пишете так:

```jsx
const inputRef = useRef(null);

return <input ref={inputRef} />;
```

После рендера React положит DOM-элемент в `inputRef.current`. То есть:

- `inputRef.current` → реальный DOM `<input>`
- пока элемент не смонтирован: `inputRef.current === null`
- после размонтирования снова станет `null`

## Что обычно делают с DOM через refs

Refs нужны, когда нужно **напрямую** трогать DOM (это исключение, а не основной стиль React):

- **Фокус / выделение**

    ```jsx
    inputRef.current?.focus();
    inputRef.current?.select();
    ```

- **Измерения**

    ```jsx
    const rect = inputRef.current?.getBoundingClientRect();
    ```

- **Прокрутка**

    ```jsx
    divRef.current?.scrollIntoView({ behavior: "smooth" });
    ```

## Важное правило

Не читайте и не меняйте DOM "в процессе рендера". Делайте это в эффектах:

```jsx
useEffect(() => {
  inputRef.current?.focus();
}, []);
```

## Почему ref "не проходит" через компонент

`ref` — **специальный атрибут** React. Если вы пишете `<MyInput ref={...} />`, то внутри `MyInput` (как обычной функции) этот `ref` не окажется в `props`. Поэтому и появилось "перенаправление ref" (через `forwardRef` или в React 19 — как обычный проп `ref`).

---

# Перенаправление рефов

**Перенаправление рефов (ref forwarding)** в React — это приём, который позволяет компоненту *принять `ref` от родителя* и *передать его дальше* на конкретный дочерний DOM-элемент (или другой компонент), чтобы родитель мог, например, поставить фокус, измерить размеры, проскроллить и т.д. [[1]](https://ru.legacy.reactjs.org/docs/forwarding-refs.html)

## Зачем это нужно

Обычный функциональный компонент **не принимает `ref` как проп** (он не попадёт в `props`). Поэтому если вы пишете обёртку вроде `MyInput`, то без перенаправления родитель не сможет получить доступ к настоящему `<input />` внутри.

## Классический пример с `forwardRef`

```jsx
import { forwardRef } from "react";

const MyInput = forwardRef(function MyInput(props, ref) {
  return <input ref={ref} {...props} />;
});

// Использование:
function Form() {
  const inputRef = useRef(null);

  return (
    <>
      <MyInput ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>
        Focus
      </button>
    </>
  );
}
```

Суть: `ref`, который передали в `<MyInput ref={...} />`, будет указывать **на DOM-узел input**, потому что вы "пробросили" его внутрь. [[1]](https://ru.legacy.reactjs.org/docs/forwarding-refs.html) [[2]](https://react.dev/reference/react/forwardRef)

## Важное про современный React

В новых доках React отмечено, что **в React 19 `forwardRef` становится не обязателен**: можно "передавать `ref` как обычный проп". Также сказано, что `forwardRef` будет признан устаревающим в будущем. [[2]](https://react.dev/reference/react/forwardRef)

## Без forwardRef

### 1) React 19+: передавать `ref` как обычный проп

В React 19 `forwardRef` больше не обязателен: компонент может принять `ref` как проп и передать его дальше на DOM-элемент. [[1]](https://react.dev/reference/react/forwardRef)

```jsx
function MyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}

// Использование:
const inputRef = useRef(null);
<MyInput ref={inputRef} />
```

### 2) Универсально (для React 18 и ниже): свой проп вместо `ref`

Если вы не хотите `forwardRef`, делайте явный проп, например `inputRef` (или callback `onInputRef`):

```jsx
function MyInput({ inputRef, ...props }) {
  return <input ref={inputRef} {...props} />;
}

// Использование:
const inputRef = useRef(null);
<MyInput inputRef={inputRef} />
```

Важно: во втором варианте **`ref` именно к компоненту** (`<MyInput ref={...} />`) всё равно не заработает, потому что React "специально" обрабатывает `ref`. Но задача "дать родителю доступ к DOM-узлу внутри" решается.
