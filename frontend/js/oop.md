# ООП

## Содержание

- [Поведение `this` в JavaScript](#поведение-this-в-javascript)
- [Отличие создания прототипов через class от функции-конструктора](#отличие-создания-прототипов-через-class-от-функции-конструктора)
- [Вычисляемое имя свойства (Computed property name)](#вычисляемое-имя-свойства-computed-property-name)
- [Symbol](#symbol)
- [Массивы в JS](#массивы-в-js)
- [Что такое дескрипторы свойства](#что-такое-дескрипторы-свойства)
- [Приватность свойств в функциях-конструкторах](#приватность-свойств-в-функциях-конструкторах)
- [Отличие `for...in`, `for...of`, `forEach()`](#отличие-forin-forof-foreach)

## Поведение `this` в JavaScript

**1. Обычные функции**

```jsx
function showThis(a, b) {
    console.log(this);
}
showThis(4, 5);
```

- **Не в strict mode** → `this = window`
- **В strict mode** → `this = undefined`

**2. Методы объекта**

```jsx
const obj = {
    a: 20,
    sum: function() {
        console.log(this);
    }
};
obj.sum(); // this = obj
```

- `this` внутри метода = объект, которому принадлежит метод

**3. Конструкторы и классы**

```jsx
function User(name) {
    this.name = name;
    this.hello = function() { console.log(this.name); }
}
const user = new User('John'); // this = новый объект
```

**4. Ручная привязка `this`**

- `call` — вызывает функцию сразу, передавая `this` и аргументы
- `apply` — аналогично `call`, но аргументы передаются массивом
- `bind` — создаёт новую функцию с привязанным `this`

---

2️⃣ Примеры из кода

Функция `sayName`

```jsx
function sayName(surname) {
    console.log(this);
    console.log(this.name + surname);
}

const user = { name: 'John' };

sayName.call(user, 'Smith');    // JohnSmith
sayName.apply(user, ['Smith']); // JohnSmith
```

- `call` и `apply` задают `this` явно
- Разница: `call` — аргументы через запятую, `apply` — массив

---

Функция `count` + bind

```jsx
function count(num) {
    return this * num;
}

const double = count.bind(2); // this = 2
console.log(double(3));  // 6
console.log(double(13)); // 26
```

- `bind` возвращает новую функцию с фиксированным `this`

---

**5. Вложенные функции и `this`**

Проблема

В JavaScript **`this` определяется при вызове функции**, а не при создании.

Если внутри метода объекта объявить **обычную функцию**, то она **не наследует `this` от метода**

- Внешняя функция (`show`) → `this = obj`
- Вложенная (`inner`) → `this = window` или `undefined`
- **Причина:** это обычный вызов функции, а не метод объекта

```jsx
const obj = {
    a: 10,
    show: function() {
        console.log(this); // obj

        function inner() {
            console.log(this); // window / undefined (strict mode)
        }

        inner();
    }
};

obj.show();
```

**Решение 1: `bind`**

`bind` создаёт новую функцию с привязанным `this`:

```jsx
const obj = {
    a: 10,
    show: function() {
        function inner() {
            console.log(this.a);
        }

        const boundInner = inner.bind(this);
        boundInner(); // 10
    }
};

obj.show();
```

**Решение 2: Стрелочная функция**

Стрелочные функции **не имеют собственного `this`**, они берут `this` из внешнего окружения:

```jsx
const obj = {
    a: 10,
    show: function() {
        const inner = () => {
            console.log(this.a);
        };

        inner(); // 10
    }
};

obj.show();
```

**Решение 3: Переменная `self` / `that` (старый подход)**

```jsx
const obj = {
    a: 10,
    show: function() {
        const self = this; // сохраняем ссылку на объект

        function inner() {
            console.log(self.a);
        }

        inner(); // 10
    }
};

obj.show();
```

3️⃣ Важные моменты

1. **Обычная функция** — `this = window` или `undefined` (strict)
2. **Метод объекта** — `this = объект`
3. **Конструктор / класс** — `this = новый объект`
4. **Ручная привязка** — `call`, `apply`, `bind`
5. **Вложенные функции** — `this` не наследуется автоматически, нужен `bind` или стрелочная функция

## Отличие создания прототипов через class от функции-конструктора

Отличие №1 — hoisting

- `class` **не всплывает**
- функции-конструкторы всплывают

```jsx
new User(); // ❌ ошибка

class User {}

new User(); // ✔ работает

function User() {}
```

Отличие №2 — строгий режим

- Код в классе **всегда strict**
- Даже без `'use strict'`

```jsx
class A {
  foo() {
    console.log(this);
  }
}
```

Отличие №3 — методы неперечисляемые (enumerable: false)

Методы класса:

- `enumerable: false`
- не лезут в `for...in`
- меньше багов при сериализации

```jsx
class A {
  foo() {}
}
Object.keys(A.prototype); // []

function A() {}
A.prototype.foo = function() {};
Object.keys(A.prototype); // ['foo']
```

Отличие №4 — вызов без `new`

```jsx
class A {}
A(); // ❌ TypeError

function A() {}
A(); // ✔ (но сломает this)
```

Отличие №5 — наследование

Что делает `extends` автоматически:

- связывает `B.prototype → A.prototype`
- связывает `B → A` (для static)
- запрещает `this` до `super()`

```jsx
function B() {
  A.call(this);
}
B.prototype = Object.create(A.prototype);
B.prototype.constructor = B;

class B extends A {
  constructor() {
    super();
  }
}
```

| Критерий | `class` | Прототипы (function / Object.create) |
| --- | --- | --- |
| Модель ООП | Синтаксический сахар | Фундамент JS |
| Строгий режим | Всегда `strict` | Зависит от контекста |
| Hoisting | ❌ Нет (TDZ) | ✔ Есть |
| Вызов без `new` | ❌ Ошибка | ✔ Возможен (опасно) |
| Методы | `enumerable: false` | `enumerable: true` (по умолчанию) |
| Расположение методов | `prototype` | `prototype` |
| Наследование | `extends` (автоматическое) | Ручное (`Object.create`) |
| `super` | ✔ Лексически связан | ❌ Нет |
| Static inheritance | ✔ Автоматически | ❌ Ручное |
| Private поля (`#`) | ✔ Настоящая инкапсуляция | ❌ Невозможно |
| Поля экземпляра | Прямо в классе | Только в конструкторе |
| `this` до инициализации | ❌ запрещён до `super()` | ✔ доступен |
| Изменение prototype | ❌ Ограничено | ✔ Полный контроль |
| Метапрограммирование | ❌ Ограничено | ✔ Максимальная гибкость |
| Производительность | ≈ одинаковая | ≈ одинаковая |
| Читаемость | ✔ Высокая | ❌ Ниже |
| Подходит для | Бизнес-логики, UI | Низкоуровневых задач |

## Вычисляемое имя свойства (Computed property name)

```jsx
const user = {
    name: 'Alex',
    surname: 'Smith',
    [Symbol('birthday')]: '20/04/21'
}
```

- `[]` в объекте → **вычисляемое имя свойства**
- Внутри может быть:
    - переменная
    - выражение
    - `Symbol`
- Без `[]` ключ всегда строка

Внутри скобок — **любое JavaScript-выражение**, которое возвращает значение:

```jsx
const key = 'age';

const obj = {
  [key]: 30,
  ['a' + 'b']: 1,
  [1 + 2]: 'three',
  [Symbol('id')]: 123
};
```

Результат выражения автоматически приводится к:

- **строке** или
- **Symbol**

Главные ограничения ❗

```jsx
// Нельзя использовать вне объекта
const obj = {};
obj.[key] = 10; // ❌ синтаксическая ошибка

// Значение ключа — только string или Symbol
const obj = {
  [{}]: 'value'
};
// '[object Object]': 'value'

// Выражение выполняется один раз при создании объекта
let i = 0;
const obj = {
  [i++]: 'a',
  [i++]: 'b'
};
console.log(obj);
// { '0': 'a', '1': 'b' }

// Одинаковые ключи перезаписываются
const obj = {
  ['a']: 1,
  ['a']: 2
};
console.log(obj.a); // 2
```

## Symbol

🔸 Symbol-ключи:

- не сериализуются в JSON
- не видны в `Object.keys`
- не копируются через `Object.assign` без специальных методов

## Массивы в JS

![js-arrays](../assets/js-arrays.png)

## Что такое дескрипторы свойства

https://learn.javascript.ru/property-descriptors

https://learn.javascript.ru/property-accessors

Каждое свойство объекта в JavaScript имеет набор скрытых характеристик — **дескрипторов**, которые определяют его поведение.

1. Дескрипторы данных (data properties)

| Флаг | Значение |
| --- | --- |
| **value** | Значение свойства |
| **writable** | Можно ли менять `value` |
| **enumerable** | Участвует ли в переборе (for…in, Object.keys) |
| **configurable** | Можно ли удалять свойство или менять дескрипторы |

2. Дескрипторы доступа (accessor properties)

| Флаг | Значение |
| --- | --- |
| **get** | Функция–геттер |
| **set** | Функция–сеттер |
| **enumerable** | Участвует ли в переборе |
| **configurable** | Можно ли менять дескриптор |

```jsx
// Как посмотреть дескриптор свойства
const obj = { a: 1 };

console.log(Object.getOwnPropertyDescriptor(obj, "a"));

// Результат:
{
  value: 1,
  writable: true,
  enumerable: true,
  configurable: true
}

// Как задать свойство с нужными флагами
const user = {};

Object.defineProperty(user, "name", {
  value: "Alex",
  writable: false,
  enumerable: true,
  configurable: false
});
```

| Действие | configurable: true | configurable: false |
| --- | --- | --- |
| Удалить свойство | ✔ | ❌ |
| Изменить enumerable | ✔ | ❌ |
| Изменить configurable | ✔ | ❌ |
| Превратить value ↔ accessor | ✔ | ❌ |
| Изменить writable: true → false | ✔ | ✔ |
| Изменить writable: false → true | ✔ | ❌ |
| Менять value | ✔ | ✔*, если writable: true |

## Приватность свойств в функциях-конструкторах

```jsx
function User(name) {
  let _name = name; // 🔒 приватная переменная

  this.getName = function () {
    return _name;
  };

  this.setName = function (value) {
    if (value.length < 2) return;
    _name = value;
  };
}

const user = new User('Alex');

user._name        // ❌ undefined
user.getName()    // ✅ "Alex"
user.setName('Bo')
user.getName()    // ✅ "Bo"
```

Как это работает концептуально

- локальная переменная функции **недоступна снаружи**
- методы замыкаются на неё
- объект получает **только методы**, но не сами данные

## Отличие `for...in`, `for...of`, `forEach()`

Основное отличие одним предложением:

- **`for...in`** — для перебора **ключей/индексов/свойств** (enumerable properties)
- **`for...of`** — для перебора **значений** (iterable values)

| Аспект | `for...in` | `for...of` |
| --- | --- | --- |
| **Что перебирает** | Ключи/индексы | Значения |
| **Работает с** | Любыми объектами | Только итерируемыми |
| **Включает унаследованные свойства** | Да (если enumerable) | Нет |
| **Порядок обхода** | Не гарантирован (но обычно порядок добавления) | Гарантирован (порядок итератора) |
| **Производительность** | Медленнее (проверки свойств) | Быстрее |
| **Использование с break/continue** | Да | Да |
| **Доступ к индексу/ключу** | Прямо в переменной | Через entries() или вручную |
| **Добавлено в ES** | ES1 (всегда был) | ES6 (2015) |

| Характеристика | for...in | for...of | forEach |
| --- | --- | --- | --- |
| Перебор | ключи | значения | значения |
| Работает с объектами | ✅ | ❌ | ❌ |
| Работает с массивами | ⚠️ | ✅ | ✅ |
| Учитывает порядок | ❌ | ✅ | ✅ |
| Поддерживает break | ✅ | ✅ | ❌ |
| Поддерживает async/await | ⚠️ | ✅ | ❌ |
| Учитывает Symbol | ❌ | ✅ | ❌ |

**Какие объекты итерируемые:**

```jsx
// 1. Массивы ✅
for (const value of [1, 2, 3]) { /* ... */ }

// 2. Строки ✅ (символы/юникод графемы)
for (const char of 'Привет') { /* ... */ }

// 3. Map, Set ✅
for (const [key, value] of new Map([['a', 1]])) { /* ... */ }

// 4. NodeList, arguments, TypedArray ✅
for (const node of document.querySelectorAll('div')) { /* ... */ }

// 5. Генераторы ✅
function* gen() { yield 1; yield 2; }
for (const value of gen()) { /* ... */ }

// 6. Обычные объекты ❌
const obj = { a: 1, b: 2 };
for (const value of obj) { /* ... */ }  // TypeError: obj is not iterable

// Но можно использовать Object.values(), Object.entries():
for (const value of Object.values(obj)) { /* ... */ }  // ✅
```
