# JS — основы

## Содержание

- [`npm` и `npx`](#npm-и-npx)
- [Различия let и var](#различия-let-и-var)
- [ТМЗ — Темпоральная мёртвая зона (Temporal Dead Zone)](#тмз--темпоральная-мёртвая-зона-temporal-dead-zone)
- [Strict mode](#strict-mode)
- [Правила и стилистика кода](#правила-и-стилистика-кода)
- [Типы данных JS](#типы-данных-js)
- [Особенности работы логических операторов в JS](#особенности-работы-логических-операторов-в-js)
- [document vs window](#document-vs-window)
- [Touch Events в JavaScript](#touch-events-в-javascript)
- [Nullish coalescing (??) и optional chaining (?.)](#nullish-coalescing--и-optional-chaining-)
- [Живые коллекции в JavaScript (Live Collections)](#живые-коллекции-в-javascript-live-collections)
- [Tagged template literals](#tagged-template-literals)
- [Виды импортов в JS](#виды-импортов-в-js)

## `npm` и `npx`

1. `npm` (Node Package Manager)

Это менеджер пакетов.

- Устанавливает зависимости.
- Удаляет пакеты
- Запускает скрипты из `package.json`

**`npm` скачивает и управляет библиотеками в проекте.**

2. `npx` (Node Package eXecute)

Это инструмент для **запуска пакетов без установки.**

Что делает:

- Запускает пакет один раз
- Не требует глобальной установки

| `npm` | `npx` |
| --- | --- |
| Устанавливает пакеты | Запускает пакеты |
| Сохраняет в `node_modules` | Не обязательно сохраняет |
| Используется постоянно | Удобен для одноразовых команд |

![metric-all](../assets/metric-all.png)

## Различия let и var

**var**

- Имеет **функциональную** область видимости.
- Видима внутри всей функции, даже если объявлена внутри блока `{}`.

```jsx
### Нет блочной области видимости
`var` **игнорирует `{}`**, кроме функций.
if (true) {
var a =5;
}
console.log(a);// 5 😬

//Всплытие (hoisting)
console.log(x);// undefined, не ошибка
var x =10;

//Можно объявить одну и ту же переменную несколько раз
var y =1;
var y =2;// без ошибки 🤨

//
var x = 1;
if (x === 1) {
  var x = 2;
  console.log(x);
  // Expected output: 2
}
console.log(x);
// Expected output: 2
```

**let**

- Имеет **блочную** область видимости.
- Доступна только внутри ближайшего блока `{}`, цикла, условия и т.д.

| Характеристика | var | let |
| --- | --- | --- |
| Область видимости | Функция | Блок |
| Повторное объявление | Разрешено | Ошибка |
| Hoisting | Да, инициализируется `undefined` | Да, но в ТМЗ |
| Глобальный объект | Добавляется | Нет |

## ТМЗ — Темпоральная мёртвая зона (Temporal Dead Zone)

Это период времени **от начала области видимости переменной до её фактического объявления** в коде.

Что это означает?

Когда ты используешь `let` или `const`, переменная *существует* в блоке с самого начала, но **доступ к ней запрещён** до строки объявления.

Если попытаться обратиться раньше — будет ошибка.

## Strict mode

| Поведение | Нестрогий JS | Strict mode |
| --- | --- | --- |
| Типичные ошибки | Игнорируются | Вызывают исключения |
| Необъявленные переменные | Создаются глобально | Ошибка |
| Дубли параметров | Разрешено | Ошибка |
| this в функции | window | undefined |
| Устаревший синтаксис | Разрешён | Запрещён |
| Парадигма | fail-safe | fail-fast |

```jsx
// 1. Запрещает использовать необъявленные переменные
"use strict";
x = 10; // ❌ ReferenceError

// 2. Запрещает дублировать имена параметров функции
"use strict";
function f(a, a) {} // ❌ ошибка

// 3. Запрещает удалять переменные/функции
"use strict";
let a = 3;
delete a; // ❌ ошибка

// 4. Запрещает "тихие" ошибки
// Например, присвоение в read-only свойство:
"use strict";
const obj = {};
Object.freeze(obj);

obj.x = 10; // ❌ ошибка!

// 5. Меняет поведение this
function f() { console.log(this); }
f(); // window

// 6. Запрещает некоторые устаревшие функции
"use strict";
with (obj) {} // ❌ ошибка
```

## Правила и стилистика кода

![code-style](../assets/code-style.png)

## Типы данных JS

![js-types](../assets/js-types.png)

| Тип данных | Пример | Описание | Особенности |
| --- | --- | --- | --- |
| **Number** | `42`, `3.14`, `NaN`, `Infinity` | Числа (целые и дробные) | Один тип для всех чисел, `NaN` означает «не число» |
| **String** | `"hello"` | Строки текста | Неизменяемые (immutable) |
| **Boolean** | `true`, `false` | Логические значения | Используются в условиях |
| **Null** | `null` | Намеренное отсутствие значения | Тип: object (историческая ошибка JS) |
| **Undefined** | `undefined` | Значение у необъявленной или неинициализированной переменной | Автоматически присваивается |
| **Symbol** | `Symbol("id")` | Уникальный идентификатор | Всегда уникален, даже с одинаковым описанием |
| **BigInt** | `123n` | Большие целые числа | Поддерживает числа > 2⁵³ |

## Особенности работы логических операторов в JS

```jsx
console.log(0 && 5);         // 0    (0 — falsy)
console.log(null && "ok");   // null
console.log("" && 123);      // ""   (пустая строка — falsy)
console.log(false && 10);    // false

console.log(1 && 5);         // 5    (оба truthy → возвращает последний)
console.log("hi" && 10);     // 10
console.log(7 && "wow");     // "wow"

console.log(0 || 5);         // 5    (0 — falsy → ищем truthy)
console.log(null || "ok");   // "ok"
console.log("" || "text");   // "text"
console.log(false || 10);    // 10

console.log(1 || 5);         // 1    (нашёл truthy — прекращает)
console.log("hi" || 10);     // "hi"
console.log("wow" || 0);     // "wow"

console.log(NaN || 2 || undefined); // 2
console.log(NaN && 2 && undefined); //NaN;
console.log(1 && 2 && 3); // 3
console.log(!1 && 2 || !3); // false
console.log(25 || null && !3); // 25
console.log(NaN || null || !3 || undefined || 5); //5
console.log(NaN || null && !3 && undefined || 5); //5
console.log(5 === 5 && 3 > 1 || 5); // true 
```

## document vs window

`window`

- **Глобальный объект браузера**.
- Представляет **сам браузерное окно** (или вкладку).
- Всё, что глобально объявлено в JS (`var`, функции, `let`/`const` с нюансами), находится **внутри `window`** (или доступно через него в старых стандартах).

```jsx
console.log(window.innerWidth);  // ширина окна
console.log(window.location.href); // URL текущей страницы
window.alert("Hi!"); // открывает alert
```

`document`

- **Объект DOM**, который представляет **структуру HTML-документа**, загруженного в окно браузера.
- Через него JS может обращаться к элементам, изменять их, слушать события и т.п.

```jsx
console.log(document.title); // заголовок страницы
const btn = document.querySelector('button'); // получение элемента
document.body.style.background = "red"; // меняем фон
```

| Свойство | Что представляет | Примеры использования |
| --- | --- | --- |
| `window` | Окно/вкладку браузера, глобальный объект | alert, setTimeout, innerWidth, location |
| `document` | HTML-документ внутри окна | querySelector, createElement, body, title |

## Touch Events в JavaScript

Основные события

| Событие | Когда срабатывает |
| --- | --- |
| **touchstart** | Пользователь коснулся экрана (начало касания) |
| **touchmove** | Палец двигается по экрану |
| **touchend** | Палец отпущен (касание завершено) |
| **touchenter** | Палец вошёл в границы элемента |
| **touchleave** | Палец покинул границы элемента |
| **touchcancel** | Система прервала касание (например, вход звонка, уведомление) |

Основные свойства объекта события

| Свойство | Описание |
| --- | --- |
| **touches** | Все текущие касания на экране |
| **targetTouches** | Все касания внутри текущего целевого элемента |
| **changedTouches** | Касания, которые изменились с момента последнего события |

**Примечание:** Каждое касание — объект **Touch** со свойствами:

- `clientX`, `clientY` — координаты касания относительно окна
- `pageX`, `pageY` — координаты касания относительно страницы
- `screenX`, `screenY` — координаты касания относительно экрана
- `identifier` — уникальный идентификатор касания
- `target` — элемент, по которому произошло касание

```jsx
const box = document.querySelector('.box');

box.addEventListener('touchstart', (event) => {
    console.log('touchstart', event.touches);
});

box.addEventListener('touchmove', (event) => {
    console.log('touchmove', event.touches[0].clientX, event.touches[0].clientY);
    event.preventDefault(); // предотвращаем скролл страницы
});

box.addEventListener('touchend', (event) => {
    console.log('touchend', event.changedTouches);
});
```

## Nullish coalescing (??) и optional chaining (?.)

1. **Nullish Coalescing (`??`)**

`const result = value ?? defaultValue;`

🔹 Что делает

Возвращает `value`, **если оно не `null` и не `undefined`**.

Если `value` — `null` или `undefined`, возвращается `defaultValue`.

🔹 Отличие от `||`

`||` возвращает правый операнд для **любого falsy значения** (`0`, `''`, `false`).

`??` — только для `null` или `undefined`.

```jsx
const a = null ?? 10;       // 10
const b = undefined ?? 20;  // 20
const c = 0 ?? 30;          // 0
const d = '' ?? 'default';  // ''
```

2. Optional Chaining (`?.`)

`const value = obj?.property;`

Позволяет безопасно обращаться к **свойствам вложенных объектов**, не вызывая ошибку, если объект или промежуточное свойство `null`/`undefined`.

```jsx
const user = { name: 'Alice', address: { city: 'NY' } };

console.log(user?.name);           // Alice
console.log(user?.address?.city);  // NY
console.log(user?.contact?.phone); // undefined (без ошибки)
```

## Живые коллекции в JavaScript (Live Collections)

**Живая коллекция** — это объект, который **автоматически обновляется**, если DOM меняется.

То есть:

Добавил элемент → он тут же появился в коллекции.

Удалил элемент → он исчез из коллекции.

| Метод | Тип | Живой? |
| --- | --- | --- |
| getElementsByTagName | HTMLCollection | ✔ Да |
| getElementsByClassName | HTMLCollection | ✔ Да |
| getElementsByName | NodeList/HTMLCollection | ✔ Да |
| children | HTMLCollection | ✔ Да |
| childNodes | NodeList | ⚠ Частично (зависит от DOM) |
| querySelectorAll | NodeList | ❌ Нет |
| querySelector | Element | ❌ Нет |

## Tagged template literals

```jsx
// Базовый синтаксис
tag`Hello ${name}, you are ${age}`

// Эквивалентно:
tag(
  ["Hello ", ", you are ", ""],
  name,
  age
);
```

Краткое резюме

- Tagged templates = функция + шаблонная строка
- Позволяют перехватывать интерполяцию
- Основа styled-components, sql-tag, i18n
- Работают на этапе runtime

## Виды импортов в JS

1. ES Modules (ESM) — современный стандарт

Используется в браузерах и Node.js (начиная с v12+).

```jsx
📌 Именованный импорт
import { foo, bar }from'./module.js';

📌 Импорт с псевдонимом
import { fooas myFoo }from'./module.js';

📌 Импорт по умолчанию (default)
import myFuncfrom'./module.js';

📌 Default + именованные
import myFunc, { foo, bar }from'./module.js';

📌 Импорт всего модуля
import *as utilsfrom'./module.js';

utils.foo();
utils.bar();
```

📌 Импорт только ради побочного эффекта

(например, полифиллы, стили)

```jsx
import'./setup.js';
```

📌 Динамический импорт

(возвращает Promise)

```jsx
constmodule =awaitimport('./module.js');
или
import('./module.js').then(m => m.foo());
```

---

2. CommonJS (CJS) — Node.js (старый формат)

```jsx
📌 Импорт всего модуля
constmodule =require('./module');

📌 Деструктуризация
const { foo, bar } =require('./module');

📌 Импорт конкретного свойства
const foo =require('./module').foo;
```
