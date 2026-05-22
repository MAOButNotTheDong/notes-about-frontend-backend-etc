# Grid

## Содержание

- [Позиционирование элементов](#позиционирование-элементов)
- [Выравнивание](#выравнивание)

![grid-anatomy](../assets/grid-anatomy.png)

- **Grid container** — элемент с `display: grid`
- **Grid items** — его прямые дети
- **Линии (lines)** — границы строк и колонок
- **Треки (tracks)** — сами строки и колонки
- **Ячейка (cell)** — пересечение строки и колонки
- **Область (area)** — группа ячеек

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr 1fr;
  grid-template-rows: auto 300px;
  gap: 20px;
}

// grid-template-columns: repeat(3, 1fr);
// grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
```

## Позиционирование элементов

![grid-position](../assets/grid-position.png)

```css
.item {
  grid-column: 1 / 3;
  grid-row: 2 / 4;
}
grid-column: span 2;

.container {
  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
```

## Выравнивание

```css
// Для всего грида:
justify-content: center;
align-content: space-between;
place-content: space-between center;
place-content: align-content justify-content;
// Для элементов внутри ячеек:
justify-items: center;
align-items: start;
place-items: align-items justify-items;
// Для одного элемента:
justify-self: end;
align-self: center;
place-self: align-self justify-self;
```

![grid-align](../assets/grid-align.png)
