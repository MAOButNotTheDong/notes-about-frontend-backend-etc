# Hibernate: жизненный цикл сущности (статусы, persist/save, cascade, get/load)

## Содержание

- [Detached состояние. Modifying detached objects](#detached-состояние-modifying-detached-objects)
- [Различия методов persist() и save()](#различия-методов-persist-и-save)
- [Каскадные изменения](#каскадные-изменения)
- [get() и load()](#get-и-load)

[Hibernate Entity Lifecycle](https://www.baeldung.com/hibernate-entity-lifecycle)

- Другая картинка
    
    ![entity-phases](../assets/entity-phases.png)
    

![entity-lifecycle-methods](../assets/entity-lifecycle-methods.png)

### **Detached состояние. Modifying detached objects**

[10.6. Modifying detached objects](https://docs.jboss.org/hibernate/stable/core.old/reference/en/html/objectstate-detached.html)     ****

### Различия методов persist() и save()

| Sr. No. | Key | save() | persist() |
| --- | --- | --- | --- |
| 1 | Basic | It stores object in database | It also stores object in database |
| 2 | Return Type | It return generated id and return type is serializable | It does not return anything. Its void return type. |
| 3 | Transaction Boundaries | It can save object within boundaries and outside boundaries | It can only save object within the transaction boundaries |
| 4. | Detached Object | It will create a new row in the table for detached object | It will throw persistence exception for detached object |
| 5. | Supported by | It is only supported by Hibernate | It is also supported by JPA |

### Каскадные изменения

[https://javarush.com/quests/lectures/questhibernate.level13.lecture05](https://javarush.com/quests/lectures/questhibernate.level13.lecture05)

В JPA спецификации есть такие значения этого параметра:

| Каскад | Что делает |
| --- | --- |
| `PERSIST` | сохраняет дочерние объекты при сохранении родителя |
| `MERGE` | обновляет дочерние при `merge()` родителя |
| `REMOVE` | удаляет дочерние при удалении родителя |
| `REFRESH` | обновляет дочерние при `refresh()` |
| `DETACH` | отделяет дочерние от контекста при `detach()` |
| `ALL` | включает все вышеперечисленные |

Однако Hibernate расширяет эту спецификацию еще на три варианта:

- **LOCK**
- **REPLICATE LOCK** `@Deprecated`
- **SAVE_UPDATE** `@Deprecated`
- DELETE `@Deprecated`

orphanRemoval

`orphanRemoval = true` — это специальный флаг в JPA/Hibernate, который означает:

> Если дочерний объект больше не привязан к родителю — удалить его из базы.
> 

### get() и load()

| Критерий | `get()` | `load()` |
| --- | --- | --- |
| 📦 Тип возврата | Сразу возвращает объект **или null** | Возвращает **прокси (ленивый объект)** |
| 🧠 Ленивая загрузка | ❌ Нет (выполняет SQL сразу) | ✅ Да (отложенная загрузка) |
| ❌ Если объекта нет | Возвращает `null` | Бросает `ObjectNotFoundException` при обращении к полям |
| ✅ Проверка существования | Да — можно проверить `if (user != null)` | Нет — нельзя узнать, существует ли объект, не "распаковав" его |
| 📍 Когда полезен | Когда нужно сразу получить **реальные данные** | Когда нужна **ссылка**, а не сами данные |

1. **Когда Hibernate возвращает ПРОКСИ:**

- `session.load()`;

User user = session.load(User.class, 1L); // ← возвращает прокси

- Ассоциации с `FetchType.LAZY` (по умолчанию для `@ManyToOne`, `@OneToOne(optional = true)` и `@OneToMany`)

 2. **Когда Hibernate возвращает НАСТОЯЩИЙ объект:**

- `session.get()` — всегда делает `SELECT` сразу;
- Связь с `FetchType.EAGER`
