# Хуки, hooks

## Содержание

- [Отличие useMemo(), useEffect(), useCallback()](#отличие-usememo-useeffect-usecallback)
- [Что такое `useDeferredValue`](#что-такое-usedeferredvalue)
- [🔹 Пример](#-пример)
  - [🔹 Что здесь происходит:](#-что-здесь-происходит)

## Отличие useMemo(), useEffect(), useCallback()

![react-hooks-comparison](../assets/react-hooks-comparison.png)

## Что такое `useDeferredValue`

`useDeferredValue` позволяет React пометить значение как *"отложенное"*, чтобы оно обновлялось позже, когда основной интерфейс уже отрисован.

Идея: если у тебя есть **быстро меняющееся значение** (например, ввод пользователя), ты можешь использовать отложенную версию этого значения для рендеринга тяжёлых компонентов, чтобы UI не «тормозил».

`const deferredValue = useDeferredValue(value);`

- **`value`** — исходное значение, которое может часто меняться.
- **`deferredValue`** — отложенное значение, которое React обновляет с задержкой, когда это безопасно для производительности.

---

## 🔹 Пример

```jsx
import { useState, useDeferredValue } from 'react';

function SearchList({ items }) {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);

  const filteredItems = items.filter(item =>
    item.toLowerCase().includes(deferredQuery.toLowerCase())
  );

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={e => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <ul>
        {filteredItems.map(item => <li key={item}>{item}</li>)}
      </ul>
    </div>
  );
}
```

### 🔹 Что здесь происходит:

1. Пользователь вводит текст в `<input>`.
2. `query` обновляется мгновенно.
3. `deferredQuery` обновляется с *задержкой*.
4. Фильтрация списка использует `deferredQuery`, что позволяет избежать лагов, если `items` очень большой.
