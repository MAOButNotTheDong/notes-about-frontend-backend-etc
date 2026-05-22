# Enum vs const object (`as const`)

## Содержание

- [1️⃣ `enum`](#1-enum)
- [2️⃣ `const enum`](#2-const-enum)
- [3️⃣ `as const` объект (современный подход)](#3-as-const-объект-современный-подход)

## 1️⃣ `enum`

```tsx
enum Direction {
  Up,
  Down,
  Left,
  Right,
}
```

📌 Особенности

- Создаёт объект в runtime
- Поддерживает reverse mapping
- Генерирует дополнительный JS-код

JS output:

```jsx
var Direction;
(function (Direction) {
  Direction[Direction["Up"] = 0] = "Up";
})(Direction || (Direction = {}));
```

❌ Минусы

- Больше кода в bundle
- Меньше tree-shaking
- Редко используется в современном frontend

---

## 2️⃣ `const enum`

```tsx
const enum Direction {
  Up,
  Down,
  Left,
  Right,
}
```

📌 Особенности

- Инлайнится при компиляции
- В runtime не существует

JS output:

```jsx
walk(2);
```

✅ Плюсы

- Нет лишнего кода
- Максимальная производительность

❌ Минусы

- Плохо работает с Babel / SWC
- Проблемы с `isolatedModules`
- Нельзя использовать в некоторых библиотеках
- Нет объекта в runtime

---

## 3️⃣ `as const` объект (современный подход)

```tsx
export const Direction = {
  Up: 0,
  Down: 1,
  Left: 2,
  Right: 3,
} as const;

export type Direction =
  typeof Direction[keyof typeof Direction];
```

---

🔎 Как работает тип

```tsx
type Direction = typeof Direction[keyof typeof Direction];
```

Расшифровка:

1. `typeof Direction` → тип объекта
2. `keyof typeof Direction` → `"Up" | "Down" | ...`
3. Индексация → `0 | 1 | 2 | 3`

---

✅ Плюсы

- Работает везде (Next, Vite, Babel, SWC)
- Есть объект в runtime
- Можно итерировать
- Предсказуемый JS
- Хороший tree-shaking
- Нет магии компилятора

❌ Минусы

- Нужно писать type вручную
- Создаётся объект в JS
