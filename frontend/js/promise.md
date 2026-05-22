# Promise

## Содержание

- [Promise combinators](#promise-combinators)
- [Отличие `Promise.race` и `Promise.any`](#отличие-promiserace-и-promiseany)

**Promise** — это объект, который представляет **результат асинхронной операции**,

который будет доступен **позже**.

У promise **ровно 3 состояния**:

1. **pending** — ожидание
2. **fulfilled** — выполнен успешно
3. **rejected** — выполнен с ошибкой

Создание Promise

```jsx
const promise = new Promise((resolve, reject) => {
  // асинхронная операция
  if (success) {
    resolve(result);
  } else {
    reject(error);
  }
});

//resolve(value) → fulfilled
//reject(error) → rejected
```

Использование: `then`, `catch`, `finally`

```jsx
promise
  .then(result => {
    console.log(result);
    return result * 2;
  })
  .then(next => {
    console.log(next);
  })
  .catch(err => {
    console.error(err);
  })
  .finally(() => {
    console.log('Всегда выполнится');
  });
```

- `.then()` **всегда возвращает новый Promise**
- `.catch()` = `.then(null, onError)`

`async / await` — синтаксический сахар над Promise

```jsx
async function load() {
  try {
    const res = await fetch('/api');
    const data = await res.json();
    return data;
  } catch (e) {
    console.error(e);
  }
}
```

## Promise combinators

```jsx
Promise.all([p1, p2, p3])
  .then(results => {})
  .catch(err => {});
- ❌ если один упал → всё упало
- ✔ параллельно 
 
Promise.allSettled([p1, p2]);
- возвращает все результаты
- даже если были ошибки

Promise.race([p1, p2]);
победит первый завершившийся (ошибка или упешный результат)

Promise.any([p1, p2])
первый успешный
ошибки игнорируются, пока есть успех
```

## Отличие `Promise.race` и `Promise.any`

**`race`** — выигрывает **первый завершившийся** (успех ИЛИ ошибка)
**`any`** — выигрывает **первый успешный**, ошибки игнорируются

| Критерий | `Promise.race` | `Promise.any` |
| --- | --- | --- |
| Кто побеждает | Первый **settled** | Первый **fulfilled** |
| Ошибка первого | ❌ Сразу reject | ✔ Игнорируется |
| Все reject | ❌ Первый reject | ❌ `AggregateError` |
| Основной кейс | Таймауты | Резервные источники |
| Реакция на быстрый fail | Ломает | Продолжает ждать |
