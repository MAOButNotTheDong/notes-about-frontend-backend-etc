# Литеральные типы и `as const`

## Содержание

- [`readonly`](#readonly)
- [`as const`](#as-const)

```tsx
Литеральный тип — это конкретное значение как тип.
let a: "GET" = "GET";
let b: 42 = 42;
let c: true = true;

Иерархия типов
"GET" ⊂ string
42 ⊂ number
true ⊂ boolean

✅ Узкий → широкий
const method = "GET"; // тип "GET"
let str: string = method; // ок

❌ Широкий → узкий
let str: string = "GET";
let method: "GET" = str; // ошибка
```

Type Widening (расширение типов)

```css
let a = "GET"; 
// тип: string (расширяется)

const a = "GET"; 
// тип: "GET" (не расширяется)

👉 const сохраняет литерал
👉 let расширяет до базового типа
```

## As const

`as const` делает объект:

1. 🔒 `readonly`
    1. `as const` делает `readonly` **глубоко (deep)**, а не только первого уровня.
2. 🎯 Сужает значения до литералов
3. 📦 Делает максимально конкретный тип

```tsx
const req = {
  url: "https://example.com",
  method: "GET"
} as const;

{
  readonly url: "https://example.com";
  readonly method: "GET";
}

const obj = {
  user: {
    name: "Alex",
    age: 25
  }
} as const;

{
  readonly user: {
    readonly name: "Alex";
    readonly age: 25;
  };
}
```

## `as const` делает type-level immutability, но не делает runtime-заморозку

> `as const` делает type-level immutability, но не делает runtime-заморозку

Это значит:

- 🔹 **TypeScript запрещает менять объект на этапе компиляции**
- 🔹 Но **в JavaScript объект остаётся обычным**
- 🔹 В рантайме его всё равно можно изменить

## Union типов. Discriminated Union

```tsx
type Method = "GET" | "POST";
let m: Method = "GET";   // ок
let m2: Method = "PUT";  // ошибка

//Использует литерал как "дискриминатор":
type Success = { status: "success"; data: string };
type Error = { status: "error"; message: string };

type Response = Success | Error;

//TypeScript автоматически сужает тип:
function handle(res: Response) {
  if (res.status === "success") {
    res.data; // доступно
  }
}
```

## `readonly` vs `as const`

### `readonly`

```tsx
type User = {
  readonly name: string;
}
```

Только запрещает изменение.

---

### `as const`

- Делает `readonly`
- Сужает тип до литерала

Это мощнее.

## Satisfies

Позволяет проверить соответствие типу, но **не расширяет литералы**.
Тип `method` остаётся `"GET"`, но объект проверяется на соответствие.

```tsx
const req = {
  url: "...",
  method: "GET"
} satisfies {
  url: string;
  method: "GET" | "POST";
};
```

Главное запомнить

- Литеральный тип ⊂ базовый тип
- Узкий → можно присвоить широкому
- Широкий → нельзя узкому
- `const` сохраняет литералы
- `as const` делает объект immutable + literal
- Литералы активно используются в union и discriminated union
