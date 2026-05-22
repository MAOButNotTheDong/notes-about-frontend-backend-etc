# Hibernate: маппинг и наследование (@Embeddable, стратегии, @MappedSuperclass, @Enumerated, @ElementCollection)

## Содержание

- [Какие стратегии наследования описаны в JPA?](#какие-стратегии-наследования-описаны-в-jpa)
- [@MappedSuperclass](#mappedsuperclass)
- [@Enumerated(EnumType.STRING, EnumType.ORDINA)](#enumeratedenumtypestring-enumtypeordina)
- [@ElementCollection](#elementcollection)

Класс `@Embeddable` в JPA (и Hibernate) — это способ **встроить один объект в другой**, не создавая отдельную таблицу в БД. Это отличная техника для **группировки связанных полей**, которую можно **переиспользовать** в разных сущностях.

- `@Embeddable` — аннотирует **класс**, поля которого будут "встроены" в таблицу родительской сущности.
- `@Embedded` — аннотирует **поле** в сущности, которое содержит `@Embeddable`.

Зачем использовать `@Embeddable`

- Повторное использование (например, `Address` может быть у `Customer`, `Order`, `Warehouse`)
- Упрощение модели (нет лишних таблиц и связей)
- Чистая структура кода

| Особенность | Есть в `@Embeddable` |
| --- | --- |
| Свои геттеры/сеттеры | ✅ Да |
| Нет собственного `@Id` | ✅ Да (не нужно) |
| Не может существовать без владельца | ✅ Да |
| Можно использовать в нескольких сущностях | ✅ Да |

### Какие стратегии наследования описаны в JPA?

@Inheritance(strategy = [InheritanceType.XXX](http://inheritancetype.xxx/))

| Стратегия | Описание |
| --- | --- |
| `SINGLE_TABLE` | Все классы в одной таблице |
| `JOINED` | Каждому классу — своя таблица, JOIN'ы |
| `TABLE_PER_CLASS` | Каждому классу — своя таблица, **без JOIN'ов** |
- Картинка
    
    ![inheritance-strategies](../assets/inheritance-strategies.png)
    
1. `SINGLE_TABLE`

🧱 В базе будет **одна таблица `animal`** со всеми полями всех сабклассов, плюс колонка `dtype`.

```sql
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "dtype")
public abstract class Animal { ... }
```

| id | name | dtype | breed | color |
| --- | --- | --- | --- | --- |
| 1 | Rex | DOG | Shepherd | NULL |
| 2 | Murka | CAT | NULL | Black |

✅ Плюсы:

- Простая схема
- Быстрая вставка и чтение
- Удобна для ограниченного количества подклассов

❌ Минусы:

- Много `NULL` в колонках (если у подклассов разные поля)
- Ограниченная нормализация
- Трудности с SQL-валидацией

Аннотация `@DiscriminatorColumn` (и связанная с ней `@DiscriminatorValue`) используется в JPA/Hibernate для **маппинга иерархии классов** в базу данных при использовании **наследования типа `SINGLE_TABLE`**.

Аннотация `@DiscriminatorFormula` — это **расширение Hibernate** (не стандарт JPA), которое позволяет **динамически вычислять discriminator** с помощью SQL-выражения вместо фиксированной колонки (`@DiscriminatorColumn`)

2. 🔷 `JOINED` — нормализованная схема с JOIN'ами

🧱 В базе будет:

- таблица `animal` — общие поля
- таблица `dog` — только поля `Dog`, с внешним ключом на `animal.id`

```sql
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class Animal { ... }
```

| id | name |
| --- | --- |
| 1 | Rex |
| 2 | Murka |

cat

| id | color |
| --- | --- |
| 2 | Black |

dog

| id | breed |
| --- | --- |
| 1 | Shepherd |

✅ Плюсы:

- Нормализованные таблицы
- Нет лишних `NULL` колонок
- Читабельные схемы

❌ Минусы:

- Чтение медленнее (JOIN-операции)
- Вставка требует нескольких SQL-запросов

3. 🟨 `TABLE_PER_CLASS` — у каждого класса своя полная таблица

🧱 В базе:

- `dog`, `cat`, и т.д. — свои таблицы с копией всех унаследованных полей

Hibernate **не создаёт таблицу для абстрактного класса!**

```java
@Entity
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
public abstract class Animal { ... }
```

cat

| id | name | color |
| --- | --- | --- |
| 2 | Murka | Black |

dog

| id | name | breed |
| --- | --- | --- |
| 1 | Rex | Shepherd |

```sql
SELECT id, name, NULL AS color, breed FROM dog
UNION ALL
SELECT id, name, color, NULL AS breed FROM cat
```

✅ Плюсы:

- Таблицы максимально независимы
- Быстрая вставка в конкретный подкласс

❌ Минусы:

- Полиморфные запросы требуют `UNION ALL`
- ID должен быть уникальным **по всем таблицам** → обычно `@GeneratedValue(strategy = TABLE)`

| Стратегия | Таблиц | JOIN | NULL-поля | Быстро на чтение | Использовать, если… |
| --- | --- | --- | --- | --- | --- |
| `SINGLE_TABLE` | 1 | ❌ | ✅ | ✅ | мало сабклассов, нужна производительность |
| `JOINED` | N | ✅ | ❌ | ⚠️ | нужна нормализация и расширяемость |
| `TABLE_PER_CLASS` | N | ❌ | ❌ | ❌ (если полиморфизм) | классы почти не связаны между собой |

### @MappedSuperclass

`@MappedSuperclass` в JPA (и Hibernate) — это аннотация, с помощью которой можно создать **базовый класс с общими полями и логикой**, который **не является Entity**, но **наследуемые от него классы — полноценные сущности**.

Что делает `@MappedSuperclass`

- Поля, методы и аннотации (например, `@Id`, `@Column`) **унаследуются** потомками.
- Hibernate **не создает отдельную таблицу** для `@MappedSuperclass`.
- Это **не стратегия наследования**, как `@Inheritance`.

```java
@MappedSuperclass
public abstract class BaseEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "created_at")
    private LocalDateTime createdAt;

    // геттеры/сеттеры
}

@Entity
public class User extends BaseEntity {
    
    private String name;

    // геттеры/сеттеры
}
```

| Свойство | `@MappedSuperclass` | `@Embeddable` |
| --- | --- | --- |
| Отношение | Наследование | Композиция (вложенность) |
| Может содержать `@Id` | ✅ | ❌ |
| Хранится в той же таблице | ✅ | ✅ |
| Аннотация `@Embedded` нужна | ❌ | ✅ |
| Участвует в JPQL как тип | ❌ | ✅ (через поля) |
| SQL-таблица создается | ❌ | ❌ |
| Повторное использование полей | ✅ | ✅ |
- **`@MappedSuperclass`** — для **наследования общих полей** (например, `id`, `createdAt`) в нескольких сущностях.
- **`@Embeddable`** — для **встраивания логически связанной группы полей** (например, `Address`, `Money`, `Coordinates`) в сущности.

### @Enumerated(EnumType.STRING, EnumType.ORDINA)

| Стратегия | Значение в БД | Безопасность | Читаемость | Поддержка изменений |
| --- | --- | --- | --- | --- |
| `ORDINAL` | `0`, `1`, `2` | ❌ низкая | ❌ плохая | ❌ опасно |
| `STRING` | `NEW`, `DONE` | ✅ высокая | ✅ отличная | ✅ безопасно |

### @ElementCollection

[Маппинг коллекций](https://javarush.com/quests/lectures/questhibernate.level13.lecture00)

| Характеристика | `@ElementCollection` | `@ManyToMany` |
| --- | --- | --- |
| Тип данных | Примитивы или `@Embeddable` | Сущности (`@Entity`) |
| Генерация вспомогательной таблицы | Да | Да |
| Таблица содержит внешние ключи | Нет | Да (на обе сущности) |
| Возможность `@Cascade` | ❌ (не поддерживается) | ✅ (можно каскадировать) |
| Поддержка `@Id` в коллекции | ❌ | ✅ |
| Объект может быть переиспользован | Нет (копия значения) | Да (сущности могут повторяться) |
| Поддержка изменения целевых объектов | Нет (всё удаляется и вставляется заново) | Да (обновляются по ID) |
