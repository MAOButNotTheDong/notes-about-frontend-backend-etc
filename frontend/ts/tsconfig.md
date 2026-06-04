# tsconfig.json — настройки компилятора

## Содержание

- [`target`](#target)
- [`lib`](#lib)
- [Emit-настройки (declaration, sourceMap)](#emit-настройки)
- [Модули (module, moduleResolution, esModuleInterop)](#модули)
- [Структура файлов (rootDir, outDir, include/exclude)](#структура-файлов)
- [Строгость (strict и его флаги)](#строгость)
- [Проверки кода (noUnusedLocals, noImplicitReturns и др.)](#дополнительные-проверки-кода)
- [Пути и алиасы (baseUrl, paths)](#пути-и-алиасы)
- [Прочее (skipLibCheck, allowJs, resolveJsonModule, jsx)](#прочие-частые-настройки)

## `target`

Указывает, **в какую версию JavaScript** компилировать TypeScript-код. Современные конструкции будут "понижены" (down-level) до выбранного стандарта.

```jsonc
"target": "es2016" // итоговый JS совместим с ECMAScript 2016 (ES7)
```

Например, `async/await` может быть преобразован в более старый код, если `target` этого требует.

### Как выбрать target

| Target        | Когда использовать                     |
| ------------- | -------------------------------------- |
| `es5`         | Поддержка старых браузеров (IE11)       |
| `es2016–es2019` | Умеренно современные браузеры         |
| `es2022+`     | Современные браузеры / Node.js          |
| `esnext`      | Последний стандарт, без понижения       |

### Что будет при `target: "es5"`

Компиляция в очень старый JS (совместим даже с IE9+):

```ts
// Стрелочные функции → обычные функции
const add = (a: number) => a + 1;
// →
var add = function (a) { return a + 1; };

// const/let → var
const x = 5;
let y = 10;
// →
var x = 5;
var y = 10;

// class → функции-конструкторы
class Dog { bark() { return "woof"; } }
// →
var Dog = /** @class */ (function () {
  function Dog() {}
  Dog.prototype.bark = function () { return "woof"; };
  return Dog;
})();

// async/await → цепочки .then() (+ нужен полифил для Promise)
```

> ⚠️ Некоторые современные API (`Promise`, `Map`, `Set`, `Array.includes`) TypeScript **не конвертирует сам** — нужны полифилы. Без них код упадёт в старом браузере, даже если скомпилировался без ошибок.

**Когда реально нужен es5?** Почти никогда в 2024+, только если есть жёсткое требование поддерживать IE. Минимум — `es2017` (нативный `async/await`), лучше `es2020+`.

### Deprecated target'ы

| Target | Статус                                |
| ------ | ------------------------------------- |
| `es3`  | ❌ Deprecated (TS 5.5+)                |
| `es5`  | ⚠️ Не deprecated, но не рекомендуется |

Остальные (`es2015`/`es6`, `es2016`…`es2023`, `esnext`) — актуальны.

> `es3` выпилили, потому что браузеры, которым он нужен (IE6-8), мертвы — поддержка в компиляторе была лишней нагрузкой.

### Что рекомендуется

- **Node.js проект** → смотри [node.green](https://node.green) под свою версию Node (`es2022` для Node 18+)
- **Браузерный проект** → `es2017–es2020` (покрывает 95%+ живых браузеров)
- **Библиотека** → консервативнее, `es2016–es2018`

## `lib`

Список встроенных типов, которые TypeScript "знает" — типы для DOM, `Promise`, `Array` и т.д.

```jsonc
// "lib": [] (закомментировано)
```

Когда закомментировано — TypeScript **автоматически** подбирает `lib` на основе `target`. Раскомментировать нужно только если хочешь вручную контролировать доступные API (например, убрать DOM-типы в Node.js проекте).

## Emit-настройки

Управляют тем, **какие файлы генерируются** при компиляции.

### `declaration`

```jsonc
"declaration": true
```

Генерирует `.d.ts` файлы — описания типов.

```
src/math.ts  →  dist/math.js
             +  dist/math.d.ts  ← описание типов
```

Нужен, когда **публикуешь библиотеку** — другие TS-проекты увидят типы твоих функций без исходников.

### `declarationMap`

```jsonc
"declarationMap": true
```

Создаёт карту `.d.ts → .ts`.

```
dist/math.d.ts.map  ←  связывает с src/math.ts
```

Чтобы в IDE при **"Go to definition"** прыгать сразу в оригинальный `.ts`, а не в сгенерированный `.d.ts`.

### `emitDeclarationOnly`

```jsonc
// "emitDeclarationOnly": true (закомментировано)
```

Если раскомментировать — выдаст **только** `.d.ts`, без `.js`. Используется, когда JS собирает другой инструмент (Vite/esbuild), а TypeScript нужен только для типов.

### `sourceMap`

```jsonc
"sourceMap": true
```

Генерирует `.map` файлы — карту `JS → TS`.

```
dist/math.js
dist/math.js.map  ← связь с src/math.ts
```

Нужно для **дебаггинга** — в браузере/Node увидишь ошибки с указанием строки в `.ts`, а не в скомпилированном `.js`.

## Коротко — когда что нужно

| Настройка             | Нужна если...                          |
| --------------------- | -------------------------------------- |
| `declaration`         | Пишешь библиотеку                      |
| `declarationMap`      | Пишешь библиотеку + хочешь удобный DX   |
| `emitDeclarationOnly` | JS собирает Vite/esbuild/etc            |
| `sourceMap`           | Хочешь нормально дебажить               |

## Модули

Управляют тем, **в какую модульную систему** компилировать `import`/`export` и **как** искать модули.

### `module`

```jsonc
"module": "esnext" // или "commonjs", "nodenext", "es2015"...
```

Формат модулей в итоговом JS:

```ts
import { a } from "./a";
// "commonjs" → const a = require("./a");
// "esnext"   → import { a } from "./a"; (оставляет как есть)
```

| Значение            | Когда                                            |
| ------------------- | ------------------------------------------------ |
| `commonjs`          | Классический Node.js (`require`)                 |
| `nodenext` / `node16` | Современный Node с поддержкой ESM (`.mjs`/`.cjs`) |
| `esnext` / `es2015` | Бандлеры (Vite, webpack, esbuild)                |

### `moduleResolution`

Как компилятор **ищет** файлы модулей.

```jsonc
"moduleResolution": "bundler" // или "node", "nodenext"
```

- `bundler` — для Vite/webpack (рекомендуется в новых проектах)
- `nodenext` — точные правила Node ESM (нужны расширения в импортах)
- `node` — устаревший классический алгоритм

### `esModuleInterop`

```jsonc
"esModuleInterop": true
```

Позволяет импортировать CommonJS-модули как ES-модули:

```ts
// ❌ без esModuleInterop
import * as React from "react";
// ✅ с esModuleInterop
import React from "react";
```

> Почти всегда стоит ставить `true`. Автоматически включает `allowSyntheticDefaultImports`.

## Структура файлов

### `rootDir` и `outDir`

```jsonc
"rootDir": "./src",   // где лежат исходники
"outDir": "./dist"    // куда класть скомпилированный JS
```

```
src/math.ts  →  dist/math.js
```

`rootDir` сохраняет структуру папок при компиляции.

### `include` / `exclude` / `files`

Это поля **верхнего уровня** (не внутри `compilerOptions`):

```jsonc
{
  "compilerOptions": { ... },
  "include": ["src/**/*"],          // какие файлы компилировать
  "exclude": ["node_modules", "dist"] // что игнорировать
}
```

> `exclude` по умолчанию уже содержит `node_modules`. `files` — явный список конкретных файлов (используется редко).

## Строгость

### `strict`

```jsonc
"strict": true
```

**Главный флаг.** Включает сразу набор строгих проверок:

| Флаг внутри `strict`          | Что делает                                          |
| ----------------------------- | --------------------------------------------------- |
| `noImplicitAny`               | Запрещает неявный `any`                             |
| `strictNullChecks`            | `null`/`undefined` нельзя присвоить куда попало      |
| `strictFunctionTypes`         | Строгая проверка типов функций                       |
| `strictBindCallApply`         | Проверка `bind`/`call`/`apply`                       |
| `strictPropertyInitialization`| Поля класса должны быть инициализированы             |
| `noImplicitThis`              | Запрещает неявный `any` у `this`                     |
| `useUnknownInCatchVariables`  | Ошибка в `catch (e)` имеет тип `unknown`, а не `any` |
| `alwaysStrict`                | Добавляет `"use strict"` в каждый файл               |

```ts
// strictNullChecks: true
function len(s: string) { return s.length; }
len(null); // ❌ ошибка — а без флага молча упало бы в рантайме
```

> Рекомендуется **всегда** держать `strict: true`. Отдельные флаги можно потом точечно отключить, если очень нужно.

## Дополнительные проверки кода

Не входят в `strict`, включаются отдельно:

```jsonc
"noUnusedLocals": true,            // ошибка на неиспользуемые переменные
"noUnusedParameters": true,        // ошибка на неиспользуемые параметры
"noImplicitReturns": true,         // все ветки функции должны возвращать значение
"noFallthroughCasesInSwitch": true,// запрещает "проваливание" в switch без break
"noUncheckedIndexedAccess": true,  // obj[key] получает тип T | undefined
"exactOptionalPropertyTypes": true // различает "нет поля" и "поле = undefined"
```

```ts
// noUncheckedIndexedAccess: true
const arr = [1, 2, 3];
const x = arr[10]; // тип number | undefined (а не просто number)
```

## Пути и алиасы

Позволяют делать короткие импорты вместо `../../../`.

```jsonc
"baseUrl": ".",
"paths": {
  "@/*": ["src/*"],
  "@components/*": ["src/components/*"]
}
```

```ts
// ❌ было
import { Button } from "../../../components/Button";
// ✅ стало
import { Button } from "@components/Button";
```

> ⚠️ Сам TypeScript только **проверяет типы** по этим путям, но **не переписывает** их в итоговом JS. Нужна поддержка со стороны бандлера (Vite/webpack) или рантайма (`tsconfig-paths`).

## Прочие частые настройки

```jsonc
"skipLibCheck": true,                 // не проверять типы в .d.ts (ускоряет сборку)
"forceConsistentCasingInFileNames": true, // запрет на разный регистр в путях (важно для Linux/Mac)
"resolveJsonModule": true,            // разрешает import data from "./data.json"
"allowJs": true,                      // компилировать и .js файлы тоже
"checkJs": true,                      // проверять типы и в .js (вместе с allowJs)
"jsx": "react-jsx",                   // как обрабатывать JSX (react-jsx для React 17+)
"isolatedModules": true,              // каждый файл компилируется независимо (для esbuild/SWC)
"noEmit": true,                       // не генерировать файлы (только проверка типов)
"incremental": true                   // кеш для ускорения повторной компиляции
```

| Настройка                          | Зачем                                          |
| ---------------------------------- | ---------------------------------------------- |
| `skipLibCheck`                     | Ускорить сборку, не проверяя чужие `.d.ts`      |
| `forceConsistentCasingInFileNames` | Избежать багов между Windows и Linux            |
| `resolveJsonModule`                | Импортировать JSON напрямую                     |
| `allowJs` / `checkJs`              | Постепенная миграция JS-проекта на TS           |
| `jsx`                              | React/JSX-проекты                               |
| `isolatedModules`                  | Совместимость с быстрыми сборщиками (esbuild)   |
| `noEmit`                           | TS только проверяет, JS собирает бандлер         |
| `incremental`                      | Кеш для быстрой пересборки                       |
