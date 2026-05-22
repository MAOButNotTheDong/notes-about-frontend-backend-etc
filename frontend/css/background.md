# Background

## Содержание

- [Основные свойства](#основные-свойства)
- [Сокращение background](#сокращение-background)
- [background-origin и background-clip](#background-origin-и-background-clip)

## Основные свойства

| Свойство | Что делает | Возможные значения | Значение по умолчанию | Влияет на |
| --- | --- | --- | --- | --- |
| **`background-color`** | Цвет фона элемента | `<color>` (имя, HEX, RGB, HSL, `transparent`) | `transparent` | Заполняет фон |
| **`background-image`** | Устанавливает одно или несколько фоновых изображений | `url(...)`, `none`, несколько через запятую | `none` | Добавляет фоновое изображение |
| **`background-repeat`** | Определяет, как повторяется фон | `repeat` \| `repeat-x` \| `repeat-y` \| `no-repeat` \| `space` \| `round` | `repeat` | Поведение тайлинга |
| **`background-position`** | Позиция фона внутри области позиционирования | `<x> <y>` (в пикселях, процентах, ключевые слова: `top`, `left`, `center`, `bottom`, `right`) | `0% 0%` (`left top`) | Смещение фона |
| **`background-size`** | Размер фонового изображения | `<width> <height>` \| `cover` \| `contain` \| `auto` \| `%` | `auto auto` | Масштаб фона |
| **`background-attachment`** | Управляет прокруткой фона относительно содержимого | `scroll` \| `fixed` \| `local` | `scroll` | Прокрутка фона |
| **`background-origin`** | Определяет, откуда начинается система координат для фона | `border-box` \| `padding-box` \| `content-box` | `padding-box` | Влияет на расчёт `position` и `size` |
| **`background-clip`** | Определяет, до какой границы рисуется фон | `border-box` \| `padding-box` \| `content-box` \| `text` | `border-box` | Обрезка области фона |
| **`background-blend-mode`** | Как смешиваются несколько фонов (цвет/изображения) | `multiply`, `screen`, `overlay`, `darken`, `lighten`, ... | `normal` | Режим смешивания |
| **`background` (сокращение)** | Короткая запись для всех `background-*` свойств | `color image repeat position / size origin clip attachment` | — | Всё сразу |

## Сокращение background

```css
background: url('img.jpg') no-repeat center/cover padding-box border-box fixed #222;
```

## background-origin и background-clip

- `background-origin` задаёт **точку отсчёта** для `background-position` (`0 0`).
- `background-position` определяет **смещение** картинки внутри этой области.
- `background-clip` только **обрезает готовый результат**.

Определяет начальую точку отсчёта положение изображения:

- `background-origin: content-box` - от начала содержимого (content);
- `background-origin: padding-box` - от начала внутреннего смещения (padding);
- `background-origin: border-box`  - от начала границы (border).

 Также при расчете изображения при указании в процентных величинах от размера:

- `content-box` (размер content);
- `padding-box` (размер content + padding);
- `border-box` (размер content + padding + border).
