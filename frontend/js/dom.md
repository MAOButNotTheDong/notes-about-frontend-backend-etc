# Основные операции с DOM

## Содержание

- [Основные узлы документа](#основные-узлы-документа)
- [Получение дочерних, родительских, соседних узлов](#получение-дочерних-родительских-соседних-узлов)
- [Фильтрация текстовых узлов](#фильтрация-текстовых-узлов)
- [Получение элементов](#получение-элементов)
- [Изменение стилей](#изменение-стилей)
- [Создание новых элементов](#создание-новых-элементов)
- [Вставка элементов](#вставка-элементов)
- [Удаление элементов](#удаление-элементов)
- [Замена элементов](#замена-элементов)
- [Работа с содержимым элементов](#работа-с-содержимым-элементов)

## Основные узлы документа

Получение важных частей документа:

```jsx
document.head              // <head>
document.documentElement   // <html>
document.body              // <body>
```

## Получение дочерних, родительских, соседних узлов

Разница между `childNodes` и `children`

- **childNodes** → *все* виды узлов (текст, комментарии, элементы)
- **children** → *только элементы*

`document.body.childNodes`

---

Разница: firstChild vs firstElementChild

- **firstChild**

    Возвращает *первый узел*: может быть текст, перенос строки, комментарий.

- **firstElementChild**

    Возвращает *только первый элемент* (тег).

    ```jsx
    document.body.firstChild
    document.body.firstElementChild
    ```

То же самое с `lastChild` / `lastElementChild`.

---

parentNode

Возвращает *любой* родительский узел.

parentElement

Возвращает *только элемент-родитель* (пропускает узлы, которые не элементы).

```jsx
document.querySelector('#current').parentNode // parentNode Возвращает *любой* родительский узел.
document.querySelector('#current').parentNode.parentNode
document.querySelector('#current').parentElement //Возвращает *только элемент-родитель* (пропускает узлы, которые не элементы).
```

---

Навигация по соседним узлам

```jsx
document.querySelector('[data-current="3"]').nextElementSibling // Возвращает *следующий элемент*.
document.querySelector('[data-current="3"]').nextSibling // Возвращает *любого* следующего соседа (включая текстовые узлы).
```

## Фильтрация текстовых узлов

Иногда в childNodes много `#text` (переносы строк).

Чтобы пропустить их:

```jsx
for (let node of document.body.childNodes) {
    if (node.nodeName === '#text') continue;
    console.log(node);
}
```

**node.nodeName** — имя узла

Примеры: `DIV`, `SPAN`, `#text`, `#comment`.

## Получение элементов

Старые методы:

```jsx
document.getElementById('box');           // один элемент по id
document.getElementsByTagName('button');  // HTMLCollection
document.getElementsByClassName('circle'); // HTMLCollection
```

Современные методы:

```jsx
document.querySelector('.wrapper');        // первый найденный элемент
wrapper.querySelectorAll('.heart');        // NodeList внутри wrapper
document.querySelectorAll('.heart');       // все элементы .heart
document.querySelector('.heart');          // один элемент
```

## Изменение стилей

Через отдельные свойства:

```jsx
box.style.backgroundColor = 'blue';
box.style.width = '500px';
btns[1].style.borderRadius = '100%';
```

Через cssText:

```jsx
box.style.cssText = 'background-color: blue; width: 500px';
```

Изменение стиля коллекции:

```jsx
for (let i = 0; i < hearts.length; i++) {
    hearts[i].style.backgroundColor = 'purple';
}

hearts.forEach(item => {
    item.style.backgroundColor = 'blue';
});
```

## Создание новых элементов

```jsx
const div = document.createElement('div');   // создаём элемент
const text = document.createTextNode('Node'); // текстовый узел
div.classList.add('black');                  // добавление класса
```

## Вставка элементов

Современные методы:

```jsx
wrapper.append(div);      // в конец
wrapper.prepend(div);     // в начало
hearts[0].before(div);    // перед элементом
hearts[0].after(div);     // после элемента
```

Старые методы:

```jsx
wrapper.appendChild(div);
wrapper.insertBefore(div, hearts[0]);
```

## Удаление элементов

```jsx
Современные:
circles[0].remove();

Старые:
wrapper.removeChild(hearts[1]);
```

## Замена элементов

```jsx
Современные:
hearts[0].replaceWith(circles[0]);

Старые:
wrapper.replaceChild(circles[0], hearts[0]);
```

## Работа с содержимым элементов

```jsx
Вставка HTML:
div.innerHTML = "<h1>Hello World</h1>";

Вставка только текста:
div.textContent = 'Hello';

Точечная вставка HTML:
div.insertAdjacentHTML('afterEnd', '<h2>Hello</h2>');

Позиции:
beforebegin
[новый элемент]
<target></target>

afterbegin
<target>
    [новый элемент]
    (остальной контент)
</target>

beforeend
<target>
    (существующий контент)
    [новый элемент]
</target>

afterend
<target></target>
[новый элемент]
```
